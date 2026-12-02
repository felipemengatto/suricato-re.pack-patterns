# 4. Thunks e chamadas de API

## Regra

Toda chamada de API fica em um `createAsyncThunk` dentro do duck do **dono da feature**. Componente nunca chama `fetch`.

## Cliente HTTP via `extraArgument`

O host injeta o cliente uma vez; thunks recebem pronto e testes trocam por um mock.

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

## API do SDK e API do mini app

Duas coisas diferentes costumam ser chamadas de "API": o **cliente HTTP** e os **endpoints**.

**O cliente vem sempre do SDK.** O `createApi` mora no SDK, o host cria uma instância com a URL base e ela entra na store como `extra.api`. Todo thunk, seja do SDK, do host ou de um mini app, recebe esse mesmo cliente pronto. Ninguém mais chama `fetch` nem monta URL base.

**O endpoint mora com o dono do dado.** Quem decide onde fica o thunk é a pergunta "quem usa esse dado?":

| Dado | Exemplo | Thunk e slice ficam em | Quem dispara | Quem lê |
|---|---|---|---|---|
| Global, usado por todos | Perfil do usuário, sessão | `sdk/src/ducks/<feature>` | O host (no login, ao abrir o app) | Host e qualquer mini app, pelo seletor do SDK |
| De um mini app só | Feed de notícias | `mini-app-x/src/ducks/<feature>` | A tela do mini app | Só aquele mini app |
| Só do host | Onboarding | `host/src/ducks/<feature>` | O host | Só o host |

### API do SDK

- O thunk e o slice são do SDK e saem pelo `@my-org/sdk`.
- **O host carrega**, uma vez, no momento certo (login, abertura do app). Os mini apps só **leem** pelo seletor. Se cada mini app disparasse o próprio `loadProfile`, o mesmo endpoint seria chamado várias vezes.
- Um mini app pode disparar um thunk do SDK quando precisa **atualizar** um dado global. Exemplo: depois de editar o nome, o mini app de perfil chama `loadProfile()` para todo mundo ver o nome novo.
- Mudou um thunk ou um seletor do SDK? É mudança de API do SDK: suba o `runtimeVersion` ([capítulo 5](05-versoes.md)).

### API do mini app

- O thunk e o slice moram no duck do mini app e usam o mesmo `extra.api`. O slice é injetado quando o mini app carrega ([capítulo 3](03-store-rtk-duck.md#o-mini-app-injeta-o-próprio-slice)).
- Nenhum outro pacote importa esse thunk. Se outro mini app também precisar do dado, ele é global: mova o duck para o SDK.
- Mudou só o endpoint do mini app? Não precisa subir o `runtimeVersion`. Basta publicar o mini app de novo.

### Mini app que fala com outro backend

Se o mini app usa um serviço com outra URL base, ele cria o próprio cliente com o mesmo `createApi` do SDK:

`mini-app-news/src/api/newsClient.ts`:

```ts
import { createApi } from '@my-org/sdk'

export const newsClient = createApi('https://news.example.com')
```

O thunk usa `newsClient.get(...)` no lugar de `extra.api.get(...)`. O custo é que o cliente não vem mais da store, então no teste você troca o módulo com `jest.mock('../../api/newsClient')`. Use isso só quando a URL base for mesmo outra.

## Regra de negócio fica no duck

Ordenar, agrupar, escolher destaque: funções puras no duck, aplicadas no reducer ou no seletor memoizado. Componente só apresenta.

## Exemplos completos: tela + duck + API

Os dois exemplos seguem o mesmo caminho:

```
tela monta → dispatch(thunk) → pending: status 'loading' → spinner
           → extra.api.get(...) → fulfilled: dados no slice → tela mostra
                                → rejected: erro no slice → tela de erro
```

A tela só faz duas coisas: dispara o thunk e lê por seletor. Quem sabe falar com a API é o thunk, e quem guarda o resultado é o slice.

### No mini app: feed de notícias

O dado é só do mini app `news`, então tudo mora no duck dele.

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

`mini-app-news/src/ducks/news/news.slice.ts`: é o slice do [capítulo 3](03-store-rtk-duck.md#o-mini-app-injeta-o-próprio-slice), com um seletor a mais para o erro:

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

`mini-app-news/src/ducks/news/index.ts` (a única porta de entrada do duck):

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
        <Button onPress={() => dispatch(loadFeed())} title="Tentar de novo" />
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

O que acontece, passo a passo:

1. O host abre a aba de notícias e carrega o mini app.
2. A `NewsScreen` importa do duck, o módulo do slice é avaliado e o slice `news` é injetado na store.
3. A tela monta e despacha `loadFeed()`.
4. `loadFeed.pending` → `status: 'loading'` → spinner.
5. O thunk chama `extra.api.get('/news/feed')` com o cliente que o host criou.
6. Deu certo: `fulfilled` → `items` preenchido, `status: 'success'` → lista. Deu errado: `rejected` → `error` preenchido → tela de erro com "Tentar de novo".

### No host: saudação com o perfil do usuário

O perfil é usado pelo host e pelos mini apps, então o duck mora no **SDK**. O host é quem carrega; todo mundo lê.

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

Diferente do slice do mini app, este **não** usa `injectInto`: ele já entra no `combineSlices` do `rootReducer` ([capítulo 3](03-store-rtk-duck.md#a-store-mora-no-sdk-e-aceita-slices-injetados)), porque existe desde a abertura do app.

`sdk/src/index.ts` (o que o SDK expõe):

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
    return <Text>Não foi possível carregar seu perfil.</Text>
  }

  return <Text>Olá, {profile.name}!</Text>
}
```

E o mini app, para mostrar o nome do usuário, **só lê**. Ele não dispara `loadProfile`, porque o host já carregou:

```tsx
import { selectProfile, useAppSelector } from '@my-org/sdk'

const profile = useAppSelector(selectProfile)
```

### Resumo dos dois exemplos

| | Mini app (`news`) | Host (perfil) |
|---|---|---|
| Onde mora o duck | `mini-app-news/src/ducks/news` | `sdk/src/ducks/session` |
| Como o slice entra na store | `injectInto` quando o mini app carrega | `combineSlices` desde o início |
| Quem dispara o thunk | A `NewsScreen` | A `HomeScreen` do host |
| Quem lê | Só o mini app | Host e todos os mini apps |
| Mudou o thunk, precisa subir `runtimeVersion`? | Não | Sim (é API do SDK) |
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
