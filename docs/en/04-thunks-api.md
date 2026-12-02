# 4. Thunks and API calls

## Rule

Every API call lives in a `createAsyncThunk` inside the duck of the **feature owner**. A component never calls `fetch`.

- API of a mini app → thunk in the mini app duck.
- API of global state (session, remote preferences) → thunk in the SDK duck.

## HTTP client via `extraArgument`

The host injects the client once; thunks receive it ready, and tests swap it for a mock.

`sdk/src/api/createApi.ts`:

```ts
export const createApi = (baseUrl: string) => ({
  get: async <T>(path: string): Promise<T> => {
    const response = await fetch(`${baseUrl}${path}`)

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`)
    }

    return response.json() as Promise<T>
  }
})

export type Api = ReturnType<typeof createApi>
```

`sdk/src/store/createAppStore.ts`:

```ts
export const createAppStore = ({ api }: { api: Api }) =>
  configureStore({
    middleware: getDefault => getDefault({ thunk: { extraArgument: { api } } }),
    reducer: rootReducer
  })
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

## Thunk with cache and cancellation

`mini-app-news/src/ducks/news/news.thunks.ts`:

```ts
import { createAppThunk } from '@my-org/sdk'

import type { NewsItem } from './news.types'

const CACHE_MS = 10 * 60 * 1000

export const loadFeed = createAppThunk(
  'news/feed/load',
  async (_: void, { extra, signal }) => extra.api.get<NewsItem[]>('/feed.json'),
  {
    // Does not fetch again if it loaded recently or is already loading.
    condition: (_, { getState }) => {
      const { loadedAt, status } = getState().news

      if (status === 'loading') {
        return false
      }

      return !loadedAt || Date.now() - loadedAt > CACHE_MS
    }
  }
)
```

In the component:

```tsx
const dispatch = useAppDispatch()
const items = useAppSelector(selectItems)

useEffect(() => {
  const promise = dispatch(loadFeed())

  return () => promise.abort() // cancels if the screen unmounts
}, [dispatch])
```

## Business rules stay in the duck

Sorting, grouping, picking the highlight, deciding the cache: pure functions in the duck, applied in the reducer or in the memoized selector. The component only presents.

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
