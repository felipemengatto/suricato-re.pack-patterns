# 4. Thunks e chamadas de API

## Regra

Toda chamada de API fica em um `createAsyncThunk` dentro do duck do **dono da feature**. Componente nunca chama `fetch`.

- API de um mini app → thunk no duck do mini app.
- API de estado global (sessão, preferências remotas) → thunk no duck do SDK.

## Cliente HTTP via `extraArgument`

O host injeta o cliente uma vez; thunks recebem pronto e testes trocam por um mock.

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

## Thunk com cache e cancelamento

`mini-app-news/src/ducks/news/news.thunks.ts`:

```ts
import { createAppThunk } from '@my-org/sdk'

import type { NewsItem } from './news.types'

const CACHE_MS = 10 * 60 * 1000

export const loadFeed = createAppThunk(
  'news/feed/load',
  async (_: void, { extra, signal }) => extra.api.get<NewsItem[]>('/feed.json'),
  {
    // Não busca de novo se já carregou há pouco ou se já está carregando.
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

No componente:

```tsx
const dispatch = useAppDispatch()
const items = useAppSelector(selectItems)

useEffect(() => {
  const promise = dispatch(loadFeed())

  return () => promise.abort() // cancela se a tela desmontar
}, [dispatch])
```

## Regra de negócio fica no duck

Ordenar, agrupar, escolher destaque, decidir cache: funções puras no duck, aplicadas no reducer ou no seletor memoizado. Componente só apresenta.

## Teste do thunk

```ts
const api = { get: jest.fn().mockResolvedValue([{ id: '1' }]) }
const store = createAppStore({ api })

await store.dispatch(loadFeed())

expect(selectItems(store.getState())).toEqual([{ id: '1' }])
```

Como a store vem de uma fábrica, cada teste começa com uma store nova, sem `reset` manual.

## RTK Query?

Funciona com o mesmo esquema: `createApi` do RTK Query também tem `injectEndpoints`, então cada mini app injeta os próprios endpoints em uma `baseApi` do SDK. Use thunks quando houver regra de negócio entre a resposta e o estado; RTK Query quando for cache de dados remoto puro.
