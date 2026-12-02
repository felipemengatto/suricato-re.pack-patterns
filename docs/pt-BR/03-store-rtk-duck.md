# 3. Uma store: Redux Toolkit + duck pattern

## Estrutura de um duck

```
ducks/news/
  __tests__/news.test.ts
  index.ts            # API pública do duck
  news.slice.ts       # createSlice: estado e reducers
  news.thunks.ts      # createAsyncThunk: chamadas de API
  news.selectors.ts   # seletores (createSelector quando derivar)
  news.types.ts       # tipos do estado
```

Regra: componente nunca importa arquivo interno do duck, só o `index.ts`.

## A store mora no SDK e aceita slices injetados

Redux Toolkit 2 tem `combineSlices`, que cria um reducer raiz onde slices podem ser **injetados depois**. É exatamente o que mini apps carregados em runtime precisam.

`sdk/src/store/rootReducer.ts`:

```ts
import { combineSlices } from '@reduxjs/toolkit'

import { preferencesSlice } from '../ducks/preferences'
import { sessionSlice } from '../ducks/session'

// Slices globais entram já; os de mini apps são injetados depois.
export const rootReducer = combineSlices(preferencesSlice, sessionSlice)
  .withLazyLoadedSlices<LazyLoadedSlices>()

// Cada mini app amplia esta interface (declaration merging).
export interface LazyLoadedSlices {}

export type RootState = ReturnType<typeof rootReducer>
```

`sdk/src/store/createAppStore.ts`:

```ts
import { configureStore } from '@reduxjs/toolkit'

import type { Api } from '../api/createApi'
import { rootReducer } from './rootReducer'

// O cliente HTTP (capítulo 4) entra como argumento extra dos thunks.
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

> O SDK exporta a **fábrica** (`createAppStore`), não uma store pronta. Quem chama é o host, uma vez. Isso evita uma segunda store se o SDK for avaliado duas vezes por engano e deixa os testes criarem stores limpas.

## O host cria a store e o Provider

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

Mini app **não** cria store nem `<Provider>`. Ele é renderizado dentro da árvore do host e herda o contexto (que é o mesmo porque `react-redux` é singleton).

## O mini app injeta o próprio slice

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

// Injeta no reducer raiz do SDK quando o módulo do mini app carrega.
export const newsSlice = slice.injectInto(rootReducer)

export const { reset } = newsSlice.actions
export const { selectItems, selectStatus } = newsSlice.selectors

declare module '@my-org/sdk' {
  interface LazyLoadedSlices extends WithSlice<typeof slice> {}
}
```

O `injectInto` também devolve seletores que funcionam antes mesmo do primeiro dispatch (retornam o `initialState`).

## Nomes de slice

O `name` é a chave na store global. Prefixe pelo mini app para não colidir: `news/feed`, `profile/settings`. Dois mini apps injetando o mesmo nome se sobrescrevem em silêncio.

## Seletores

- Leia sempre por seletor, nunca a store inteira.
- Seletor que **deriva** (filter/map) usa `createSelector`, senão cria referência nova a cada render e o componente re-renderiza em loop.

```ts
export const selectVisibleItems = createSelector(
  [selectItems, selectLanguages],
  (items, languages) => items.filter(item => languages.includes(item.language))
)
```
