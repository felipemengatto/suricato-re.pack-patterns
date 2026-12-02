# 4. Thunks y llamadas a la API

## Regla

Toda llamada a la API vive en un `createAsyncThunk` dentro del duck del **dueño de la feature**. Un componente nunca llama a `fetch`.

- API de una mini app → thunk en el duck de la mini app.
- API de estado global (sesión, preferencias remotas) → thunk en el duck del SDK.

## Cliente HTTP vía `extraArgument`

El host inyecta el cliente una sola vez; los thunks lo reciben listo y las pruebas lo cambian por un mock.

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

## Thunk con caché y cancelación

`mini-app-news/src/ducks/news/news.thunks.ts`:

```ts
import { createAppThunk } from '@my-org/sdk'

import type { NewsItem } from './news.types'

const CACHE_MS = 10 * 60 * 1000

export const loadFeed = createAppThunk(
  'news/feed/load',
  async (_: void, { extra, signal }) => extra.api.get<NewsItem[]>('/feed.json'),
  {
    // No vuelve a buscar si ya cargó hace poco o si ya está cargando.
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

En el componente:

```tsx
const dispatch = useAppDispatch()
const items = useAppSelector(selectItems)

useEffect(() => {
  const promise = dispatch(loadFeed())

  return () => promise.abort() // cancela si la pantalla se desmonta
}, [dispatch])
```

## La regla de negocio vive en el duck

Ordenar, agrupar, elegir el destacado, decidir la caché: funciones puras en el duck, aplicadas en el reducer o en el selector memoizado. El componente solo presenta.

## Prueba del thunk

```ts
const api = { get: jest.fn().mockResolvedValue([{ id: '1' }]) }
const store = createAppStore({ api })

await store.dispatch(loadFeed())

expect(selectItems(store.getState())).toEqual([{ id: '1' }])
```

Como la store viene de una fábrica, cada prueba empieza con una store nueva, sin `reset` manual.

## ¿RTK Query?

Funciona con el mismo esquema: `createApi` de RTK Query también tiene `injectEndpoints`, así que cada mini app inyecta sus propios endpoints en una `baseApi` del SDK. Usa thunks cuando haya regla de negocio entre la respuesta y el estado; RTK Query cuando sea solo caché de datos remotos.
