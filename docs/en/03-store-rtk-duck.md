# 3. One store: Redux Toolkit + duck pattern

## Structure of a duck

```
ducks/cards/
  __tests__/cards.test.ts
  index.ts            # public API of the duck
  cards.slice.ts      # createSlice: state and reducers
  cards.thunks.ts     # createAsyncThunk: API calls
  cards.selectors.ts  # selectors (createSelector when deriving)
  cards.types.ts      # state types
```

Rule: a component never imports an internal file of the duck, only `index.ts`.

## The store lives in the SDK and accepts injected slices

Redux Toolkit 2 has `combineSlices`, which creates a root reducer where slices can be **injected later**. This is exactly what mini apps loaded at runtime need.

`sdk/src/store/rootReducer.ts`:

```ts
import { combineSlices } from '@reduxjs/toolkit'

import { preferencesSlice } from '../ducks/preferences'
import { sessionSlice } from '../ducks/session'

// Global slices are added right away; mini app slices are injected later.
export const rootReducer = combineSlices(preferencesSlice, sessionSlice)
  .withLazyLoadedSlices<LazyLoadedSlices>()

// Each mini app extends this interface (declaration merging).
export interface LazyLoadedSlices {}

export type RootState = ReturnType<typeof rootReducer>
```

`sdk/src/store/createAppStore.ts`:

```ts
import { configureStore } from '@reduxjs/toolkit'

import type { Api } from '../api/createApi'
import { rootReducer } from './rootReducer'

// The HTTP client (chapter 4) enters as an extra argument of the thunks.
export const createAppStore = ({ api }: { api: Api }) => {
  return configureStore({
    middleware: getDefault => getDefault({ thunk: { extraArgument: { api } } }),
    reducer: rootReducer
  })
}

export type AppStore = ReturnType<typeof createAppStore>
export type AppDispatch = AppStore['dispatch']
```

`sdk/src/store/hooks.ts`:

```ts
import { useDispatch, useSelector } from 'react-redux'

import type { AppDispatch, RootState } from './createAppStore'

export const useAppDispatch = useDispatch.withTypes<AppDispatch>()
export const useAppSelector = useSelector.withTypes<RootState>()
```

> The SDK exports the **factory** (`createAppStore`), not a ready-made store. The caller is the host, once. This avoids a second store if the SDK is evaluated twice by mistake, and lets tests create clean stores.

## The host creates the store and the Provider

`host/src/App.tsx`:

```tsx
import { Provider } from 'react-redux'

import { createApi, createAppStore } from '@my-org/sdk'

const store = createAppStore({ api: createApi('https://api.example.com') })

export const App = () => (
  <Provider store={store}>
    <RootNavigator />
  </Provider>
)
```

A mini app does **not** create a store or a `<Provider>`. It is rendered inside the host tree and inherits the context (which is the same one because `react-redux` is a singleton).

## The mini app injects its own slice

`mini-app-cards/src/ducks/cards/cards.slice.ts`:

```ts
import { createSlice, type WithSlice } from '@reduxjs/toolkit'

import { rootReducer } from '@my-org/sdk'

import { loadCards } from './cards.thunks'
import type { CardsState } from './cards.types'

const initialState: CardsState = { error: null, items: [], loadedAt: null, status: 'idle' }

const slice = createSlice({
  extraReducers: builder => {
    builder
      .addCase(loadCards.pending, state => { state.status = 'loading' })
      .addCase(loadCards.fulfilled, (state, action) => {
        state.items = action.payload
        state.loadedAt = Date.now()
        state.status = 'success'
      })
      .addCase(loadCards.rejected, (state, action) => {
        state.error = action.error.message ?? 'unknown'
        state.status = 'error'
      })
  },
  initialState,
  name: 'cards',
  reducers: { reset: () => initialState },
  selectors: {
    selectCards: state => state.items,
    selectStatus: state => state.status
  }
})

// Injects into the SDK root reducer when the mini app module loads.
export const cardsSlice = slice.injectInto(rootReducer)

export const { reset } = cardsSlice.actions
export const { selectCards, selectStatus } = cardsSlice.selectors

declare module '@my-org/sdk' {
  interface LazyLoadedSlices extends WithSlice<typeof slice> {}
}
```

`injectInto` also returns selectors that work even before the first dispatch (they return the `initialState`).

## Slice names

The `name` is the key in the global store. Prefix it with the mini app name to avoid collisions: `cards/list`, `investments/portfolio`. Two mini apps injecting the same name silently overwrite each other.

## Selectors

A selector is just a function that receives the state and returns a piece of it:

```ts
const selectCards = (state: RootState) => state.cards.items
```

### How `useAppSelector` decides to re-render

Every time **any** action is dispatched, in any slice, from any mini app, `useAppSelector`:

1. runs your selector again;
2. compares the new result with the previous one using `===`;
3. if they are equal, does nothing. If they are different, re-renders the component.

The detail that catches everyone: `===` compares **reference**, not content. Two arrays with the same items are different if they are new arrays:

```ts
[1, 2] === [1, 2] // false: two different arrays
const a = [1, 2]
a === a           // true: the same array
```

So why does `state.cards.items` work? Because Redux Toolkit (through Immer) only creates new objects for what changed. If an action changes `status`, `items` is still **the same array** as before, and `===` returns `true`.

### Rule 1: read through a selector, and the smallest piece possible

```tsx
// ❌ The whole store: re-renders on every action in the whole app
const state = useAppSelector(state => state)
const items = state.cards.items

// ❌ The whole slice: re-renders when status, error or loadedAt change,
// even if the screen only shows the cards
const cardsState = useAppSelector(state => state.cards)

// ✅ Only what the screen uses, through the duck's selector
const cards = useAppSelector(selectCards)
```

| The component reads | Re-renders when |
|---|---|
| `state => state` | Any action, from any mini app |
| `state => state.cards` | Any field of the `cards` slice changes |
| `selectCards` | Only when the list of cards changes |

Using the duck's selector, instead of writing `state => state.cards.items` in the component, brings two more benefits:

- **The state shape stays hidden.** If the slice changes shape, you fix the selector and no component changes.
- **It works before the slice exists.** A mini app slice is injected at runtime. Before injection, `state.cards` is `undefined` and `state.cards.items` crashes. The selectors returned by `injectInto` return the `initialState` in that case (TypeScript warns too, because injected slices are optional in `RootState`).

### Rule 2: derived something? Use `createSelector`

"Deriving" means computing something new from the state: `filter`, `map`, `sort`, `{ ...spread }`, building an object. All of these create a **new** array or object on every call.

```tsx
// ❌ filter creates a new array every time the selector runs
const activeCards = useAppSelector(state =>
  state.cards.items.filter(card => card.status === 'active')
)
```

What happens: `useAppSelector` runs the selector on every action, gets a new array, `===` returns `false`, and the component re-renders. An action from the `investments` mini app makes the cards screen re-render for no reason.

And it gets worse with `useEffect`:

```tsx
// ❌ Infinite loop
const activeCards = useAppSelector(state => state.cards.items.filter(card => card.status === 'active'))

useEffect(() => {
  dispatch(trackActiveCards(activeCards.length))
}, [dispatch, activeCards])
```

The effect dispatches an action → the selector runs and returns a new array → `activeCards` "changed" → the effect runs again → dispatches again → and so on forever.

**The fix:** `createSelector` remembers the result. It only recomputes when the **inputs** change. If they did not change, it returns exactly the same array as before, and `===` returns `true`.

```ts
// cards.selectors.ts
import { createSelector } from '@reduxjs/toolkit'

export const selectVisibleCards = createSelector(
  [selectCards, selectShowBlockedCards], // inputs
  (cards, showBlocked) => (showBlocked ? cards : cards.filter(card => card.status === 'active')) // computation
)
```

Reading the example: as long as `cards` and `showBlocked` (the global preference to show blocked cards) are the same, the `filter` does not run and the component gets the same array. When one of them changes, it recomputes once and returns a new array, and then the re-render is the right one.

### When you need `createSelector`

| Selector | Needed? | Why |
|---|---|---|
| `state => state.cards.items` | No | Returns the same reference while it does not change |
| `state => state.cards.items.length` | No | Numbers compare by value |
| `state => state.cards.status === 'loading'` | No | Booleans compare by value |
| `cards.filter(...)`, `.map(...)`, `[...cards].sort(...)` | **Yes** | Creates a new array |
| `state => ({ cards, status })` | **Yes**, or see below | Creates a new object |
| `createSelector([selectCards], cards => cards)` | Makes no sense | Derives nothing; Redux Toolkit warns in dev |

Rule of thumb: if the selector returns a **number, string or boolean**, or a piece that **already exists** in the state, you do not need it. If it returns an array or object **created on the spot**, you do.

### Reading several fields at once

Returning an object built on the spot falls into the same problem:

```tsx
// ❌ New object on every action
const { cards, status } = useAppSelector(state => ({
  cards: selectCards(state),
  status: selectStatus(state)
}))
```

Two simple ways out:

```tsx
// ✅ One useAppSelector per field (the simplest)
const cards = useAppSelector(selectCards)
const status = useAppSelector(selectStatus)

// ✅ Or compare field by field with shallowEqual
import { shallowEqual } from 'react-redux'

const { cards, status } = useAppSelector(
  state => ({ cards: selectCards(state), status: selectStatus(state) }),
  shallowEqual
)
```

### How to spot the problem

In dev, the first time a selector is called, `react-redux` runs it one extra time with the same state. If the results differ, it warns in the console that the selector returned a different result for the same parameters. That warning almost always means: "a `createSelector` is missing here".
