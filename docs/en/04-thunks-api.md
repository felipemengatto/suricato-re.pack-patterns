# 4. Thunks and API calls

## Rule

Every API call lives in a `createAsyncThunk` inside the duck of the **feature owner**. A component never calls `fetch`.

## HTTP client via `extraArgument`

The host injects the client once; thunks receive it ready, and tests swap it for a mock.

`sdk/src/api/createApi.ts`:

```ts
export const createApi = (baseUrl: string) => {
  return {
    get: async <T>(path: string): Promise<T> => {
      const response = await fetch(`${baseUrl}${path}`)

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`)
      }

      return response.json() as Promise<T>
    }
  }
}

export type Api = ReturnType<typeof createApi>
```

`sdk/src/store/createAppStore.ts`:

```ts
export const createAppStore = ({ api }: { api: Api }) => {
  return configureStore({
    middleware: getDefault => getDefault({ thunk: { extraArgument: { api } } }),
    reducer: rootReducer
  })
}
```

`sdk/src/store/createAppThunk.ts`:

```ts
import { createAsyncThunk } from '@reduxjs/toolkit'

export const createAppThunk = createAsyncThunk.withTypes<{
  dispatch: AppDispatch
  extra: { api: Api }
  state: RootState
}>()
```

## SDK API and mini app API

Two different things are often called "API": the **HTTP client** and the **endpoints**.

**The client always comes from the SDK.** `createApi` lives in the SDK, the host creates one instance with the base URL and it goes into the store as `extra.api`. Every thunk, whether from the SDK, the host or a mini app, receives that same ready-made client. Nobody else calls `fetch` or builds a base URL.

**The endpoint lives with the owner of the data.** Where the thunk goes is decided by the question "who uses this data?":

| Data | Example | Thunk and slice live in | Who dispatches | Who reads |
|---|---|---|---|---|
| Global, used by everyone | User profile, session | `sdk/src/ducks/<feature>` | The host (on login, when the app opens) | The host and any mini app, through the SDK selector |
| Only one mini app | News feed | `mini-app-x/src/ducks/<feature>` | The mini app screen | Only that mini app |
| Only the host | Onboarding | `host/src/ducks/<feature>` | The host | Only the host |

### SDK API

- The thunk and the slice belong to the SDK and are exported from `@my-org/sdk`.
- **The host loads** it, once, at the right moment (login, app start). The mini apps only **read** through the selector. If every mini app dispatched its own `loadProfile`, the same endpoint would be called several times.
- A mini app can dispatch an SDK thunk when it needs to **refresh** global data. Example: after editing the name, the profile mini app calls `loadProfile()` so everyone sees the new name.
- Changed an SDK thunk or selector? That is an SDK API change: bump the `runtimeVersion` ([chapter 5](05-versions.md)).

### Mini app API

- The thunk and the slice live in the mini app duck and use the same `extra.api`. The slice is injected when the mini app loads ([chapter 3](03-store-rtk-duck.md#the-mini-app-injects-its-own-slice)).
- No other package imports that thunk. If another mini app also needs the data, it is global: move the duck to the SDK.
- Changed only the mini app endpoint? No need to bump the `runtimeVersion`. Just publish the mini app again.

### Mini app that talks to another backend

If the mini app uses a service with another base URL, it creates its own client with the same SDK `createApi`:

`mini-app-news/src/api/newsClient.ts`:

```ts
import { createApi } from '@my-org/sdk'

export const newsClient = createApi('https://news.example.com')
```

The thunk uses `newsClient.get(...)` instead of `extra.api.get(...)`. The cost is that the client no longer comes from the store, so in tests you swap the module with `jest.mock('../../api/newsClient')`. Use this only when the base URL really is different.

## Business rules stay in the duck

Sorting, grouping, picking the highlight: pure functions in the duck, applied in the reducer or in the memoized selector. The component only presents.

## Complete examples: screen + duck + API

Both examples follow the same path:

```
screen mounts → dispatch(thunk) → pending: status 'loading' → spinner
              → extra.api.get(...) → fulfilled: data in the slice → screen shows it
                                   → rejected: error in the slice → error screen
```

The screen only does two things: it dispatches the thunk and reads through selectors. The thunk is what knows how to talk to the API, and the slice is what keeps the result.

### In the mini app: news feed

The data belongs only to the `news` mini app, so everything lives in its duck.

`mini-app-news/src/ducks/news/news.types.ts`:

```ts
export type NewsItem = {
  id: string
  language: string
  read: boolean
  title: string
}

export type NewsState = {
  error: string | null
  items: NewsItem[]
  loadedAt: number | null
  status: 'error' | 'idle' | 'loading' | 'success'
}
```

`mini-app-news/src/ducks/news/news.thunks.ts`:

```ts
import { createAppThunk } from '@my-org/sdk'

import type { NewsItem } from './news.types'

export const loadFeed = createAppThunk('news/feed/load', async (_: void, { extra }) => {
  return extra.api.get<NewsItem[]>('/news/feed')
})
```

`mini-app-news/src/ducks/news/news.slice.ts`: it is the slice from [chapter 3](03-store-rtk-duck.md#the-mini-app-injects-its-own-slice), with one more selector for the error:

```ts
  selectors: {
    selectError: state => state.error,
    selectItems: state => state.items,
    selectStatus: state => state.status
  }
```

```ts
export const { selectError, selectItems, selectStatus } = newsSlice.selectors
```

`mini-app-news/src/ducks/news/index.ts` (the duck's only entry point):

```ts
export { loadFeed } from './news.thunks'
export { reset, selectError, selectItems, selectStatus } from './news.slice'
export type { NewsItem } from './news.types'
```

`mini-app-news/src/screens/NewsScreen.tsx`:

```tsx
import { useEffect } from 'react'
import { ActivityIndicator, Button, FlatList, Text, View } from 'react-native'

import { useAppDispatch, useAppSelector } from '@my-org/sdk'

import { loadFeed, selectError, selectItems, selectStatus } from '../ducks/news'

export const NewsScreen = () => {
  const dispatch = useAppDispatch()
  const items = useAppSelector(selectItems)
  const status = useAppSelector(selectStatus)
  const error = useAppSelector(selectError)

  useEffect(() => {
    dispatch(loadFeed())
  }, [dispatch])

  if (status === 'idle' || status === 'loading') {
    return <ActivityIndicator />
  }

  if (status === 'error') {
    return (
      <View>
        <Text>{error}</Text>
        <Button onPress={() => dispatch(loadFeed())} title="Try again" />
      </View>
    )
  }

  return (
    <FlatList
      data={items}
      keyExtractor={item => item.id}
      renderItem={({ item }) => <Text>{item.title}</Text>}
    />
  )
}
```

What happens, step by step:

1. The host opens the news tab and loads the mini app.
2. `NewsScreen` imports from the duck, the slice module is evaluated and the `news` slice is injected into the store.
3. The screen mounts and dispatches `loadFeed()`.
4. `loadFeed.pending` → `status: 'loading'` → spinner.
5. The thunk calls `extra.api.get('/news/feed')` with the client the host created.
6. It worked: `fulfilled` → `items` filled, `status: 'success'` → list. It failed: `rejected` → `error` filled → error screen with "Try again".

### In the host: greeting with the user profile

The profile is used by the host and by the mini apps, so the duck lives in the **SDK**. The host loads it; everyone reads it.

`sdk/src/ducks/session/session.types.ts`:

```ts
export type Profile = {
  id: string
  name: string
}

export type SessionState = {
  profile: Profile | null
  status: 'error' | 'idle' | 'loading' | 'success'
}
```

`sdk/src/ducks/session/session.thunks.ts`:

```ts
import { createAppThunk } from '../../store/createAppThunk'
import type { Profile } from './session.types'

export const loadProfile = createAppThunk('session/profile/load', async (_: void, { extra }) => {
  return extra.api.get<Profile>('/me')
})
```

`sdk/src/ducks/session/session.slice.ts`:

```ts
import { createSlice } from '@reduxjs/toolkit'

import { loadProfile } from './session.thunks'
import type { SessionState } from './session.types'

const initialState: SessionState = { profile: null, status: 'idle' }

export const sessionSlice = createSlice({
  extraReducers: builder => {
    builder
      .addCase(loadProfile.pending, state => { state.status = 'loading' })
      .addCase(loadProfile.fulfilled, (state, action) => {
        state.profile = action.payload
        state.status = 'success'
      })
      .addCase(loadProfile.rejected, state => { state.status = 'error' })
  },
  initialState,
  name: 'session',
  reducers: {},
  selectors: {
    selectProfile: state => state.profile,
    selectSessionStatus: state => state.status
  }
})

export const { selectProfile, selectSessionStatus } = sessionSlice.selectors
```

Unlike the mini app slice, this one does **not** use `injectInto`: it is already part of the `rootReducer`'s `combineSlices` ([chapter 3](03-store-rtk-duck.md#the-store-lives-in-the-sdk-and-accepts-injected-slices)), because it exists from the moment the app opens.

`sdk/src/index.ts` (what the SDK exposes):

```ts
export { loadProfile, selectProfile, selectSessionStatus } from './ducks/session'
```

`host/src/screens/HomeScreen.tsx`:

```tsx
import { useEffect } from 'react'
import { ActivityIndicator, Text } from 'react-native'

import { loadProfile, selectProfile, selectSessionStatus, useAppDispatch, useAppSelector } from '@my-org/sdk'

export const HomeScreen = () => {
  const dispatch = useAppDispatch()
  const profile = useAppSelector(selectProfile)
  const status = useAppSelector(selectSessionStatus)

  useEffect(() => {
    dispatch(loadProfile())
  }, [dispatch])

  if (status === 'idle' || status === 'loading') {
    return <ActivityIndicator />
  }

  if (status === 'error' || profile === null) {
    return <Text>Could not load your profile.</Text>
  }

  return <Text>Hi, {profile.name}!</Text>
}
```

And the mini app, to show the user's name, **only reads**. It does not dispatch `loadProfile`, because the host already loaded it:

```tsx
import { selectProfile, useAppSelector } from '@my-org/sdk'

const profile = useAppSelector(selectProfile)
```

### Summary of the two examples

| | Mini app (`news`) | Host (profile) |
|---|---|---|
| Where the duck lives | `mini-app-news/src/ducks/news` | `sdk/src/ducks/session` |
| How the slice gets into the store | `injectInto` when the mini app loads | `combineSlices` from the start |
| Who dispatches the thunk | `NewsScreen` | The host's `HomeScreen` |
| Who reads | Only the mini app | The host and every mini app |
| Changed the thunk, bump `runtimeVersion`? | No | Yes (it is SDK API) |
## Testing the thunk

```ts
const api = { get: jest.fn().mockResolvedValue([{ id: '1' }]) }
const store = createAppStore({ api })

await store.dispatch(loadFeed())

expect(selectItems(store.getState())).toEqual([{ id: '1' }])
```

Since the store comes from a factory, each test starts with a fresh store, with no manual `reset`.

## RTK Query?

It works with the same setup: RTK Query's `createApi` also has `injectEndpoints`, so each mini app injects its own endpoints into a `baseApi` from the SDK. Use thunks when there is business logic between the response and the state; use RTK Query for pure remote data cache.
