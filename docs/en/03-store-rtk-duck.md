# 3. One store: Redux Toolkit + duck pattern

## Structure of a duck

```
ducks/news/
  __tests__/news.test.ts
  index.ts            # public API of the duck
  news.slice.ts       # createSlice: state and reducers
  news.thunks.ts      # createAsyncThunk: API calls
  news.selectors.ts   # selectors (createSelector when deriving)
  news.types.ts       # state types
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
export const createAppStore = ({ api }: { api: Api }) =>
  configureStore({
    middleware: getDefault => getDefault({ thunk: { extraArgument: { api } } }),
    reducer: rootReducer
  })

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

`mini-app-news/src/ducks/news/news.slice.ts`:

```ts
import { createSlice, type WithSlice } from '@reduxjs/toolkit'

import { rootReducer } from '@my-org/sdk'

import { loadFeed } from './news.thunks'
import type { NewsState } from './news.types'

const initialState: NewsState = { error: null, items: [], loadedAt: null, status: 'idle' }

const slice = createSlice({
  extraReducers: builder => {
    builder
      .addCase(loadFeed.pending, state => { state.status = 'loading' })
      .addCase(loadFeed.fulfilled, (state, action) => {
        state.items = action.payload
        state.loadedAt = Date.now()
        state.status = 'success'
      })
      .addCase(loadFeed.rejected, (state, action) => {
        state.error = action.error.message ?? 'unknown'
        state.status = 'error'
      })
  },
  initialState,
  name: 'news',
  reducers: { reset: () => initialState },
  selectors: {
    selectItems: state => state.items,
    selectStatus: state => state.status
  }
})

// Injects into the SDK root reducer when the mini app module loads.
export const newsSlice = slice.injectInto(rootReducer)

export const { reset } = newsSlice.actions
export const { selectItems, selectStatus } = newsSlice.selectors

declare module '@my-org/sdk' {
  interface LazyLoadedSlices extends WithSlice<typeof slice> {}
}
```

`injectInto` also returns selectors that work even before the first dispatch (they return the `initialState`).

## Slice names

The `name` is the key in the global store. Prefix it with the mini app name to avoid collisions: `news/feed`, `profile/settings`. Two mini apps injecting the same name silently overwrite each other.

## Selectors

- Always read through a selector, never the whole store.
- A selector that **derives** (filter/map) uses `createSelector`, otherwise it creates a new reference on every render and the component re-renders in a loop.

```ts
export const selectVisibleItems = createSelector(
  [selectItems, selectLanguages],
  (items, languages) => items.filter(item => languages.includes(item.language))
)
```
