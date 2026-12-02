# 3. Uma store: Redux Toolkit + duck pattern

## Estrutura de um duck

```
ducks/cards/
  __tests__/cards.test.ts
  index.ts            # API pública do duck
  cards.slice.ts      # createSlice: estado e reducers
  cards.thunks.ts     # createAsyncThunk: chamadas de API
  cards.selectors.ts  # seletores (createSelector quando derivar)
  cards.types.ts      # tipos do estado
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

// Injeta no reducer raiz do SDK quando o módulo do mini app carrega.
export const cardsSlice = slice.injectInto(rootReducer)

export const { reset } = cardsSlice.actions
export const { selectCards, selectStatus } = cardsSlice.selectors

declare module '@my-org/sdk' {
  interface LazyLoadedSlices extends WithSlice<typeof slice> {}
}
```

O `injectInto` também devolve seletores que funcionam antes mesmo do primeiro dispatch (retornam o `initialState`).

## Nomes de slice

O `name` é a chave na store global. Prefixe pelo mini app para não colidir: `cards/list`, `investments/portfolio`. Dois mini apps injetando o mesmo nome se sobrescrevem em silêncio.

## Seletores

Um seletor é só uma função que recebe o state e devolve um pedaço dele:

```ts
const selectCards = (state: RootState) => state.cards.items
```

### Como o `useAppSelector` decide re-renderizar

Toda vez que **qualquer** action é despachada, em qualquer slice, de qualquer mini app, o `useAppSelector`:

1. roda o seu seletor de novo;
2. compara o resultado novo com o anterior usando `===`;
3. se for igual, não faz nada. Se for diferente, re-renderiza o componente.

O detalhe que pega todo mundo: `===` compara **referência**, não conteúdo. Dois arrays com os mesmos itens são diferentes se forem arrays novos:

```ts
[1, 2] === [1, 2] // false: são dois arrays diferentes
const a = [1, 2]
a === a           // true: é o mesmo array
```

E por que `state.cards.items` funciona? Porque o Redux Toolkit (via Immer) só cria objeto novo para o que mudou. Se uma action muda o `status`, o `items` continua sendo **o mesmo array** de antes, e o `===` dá `true`.

### Regra 1: leia por seletor, e o menor pedaço possível

```tsx
// ❌ A store inteira: re-renderiza a cada action do app inteiro
const state = useAppSelector(state => state)
const items = state.cards.items

// ❌ O slice inteiro: re-renderiza quando muda status, error ou loadedAt,
// mesmo que a tela só mostre os cartões
const cardsState = useAppSelector(state => state.cards)

// ✅ Só o que a tela usa, pelo seletor do duck
const cards = useAppSelector(selectCards)
```

| O componente lê | Re-renderiza quando |
|---|---|
| `state => state` | Qualquer action, de qualquer mini app |
| `state => state.cards` | Qualquer campo do slice `cards` muda |
| `selectCards` | Só quando a lista de cartões muda |

Usar o seletor do duck, em vez de escrever `state => state.cards.items` no componente, ainda traz mais duas vantagens:

- **O formato do state fica escondido.** Se o slice mudar de formato, você ajusta o seletor e nenhum componente muda.
- **Funciona antes de o slice existir.** Slice de mini app é injetado em runtime. Antes da injeção, `state.cards` é `undefined` e `state.cards.items` quebra. Os seletores que o `injectInto` devolve retornam o `initialState` nesse caso (o TypeScript também avisa, porque slices injetados são opcionais no `RootState`).

### Regra 2: derivou? Use `createSelector`

"Derivar" é calcular algo novo a partir do state: `filter`, `map`, `sort`, `{ ...spread }`, montar um objeto. Tudo isso cria um array ou objeto **novo** a cada chamada.

```tsx
// ❌ filter cria um array novo toda vez que o seletor roda
const activeCards = useAppSelector(state =>
  state.cards.items.filter(card => card.status === 'active')
)
```

O que acontece: o `useAppSelector` roda o seletor a cada action, recebe um array novo, o `===` dá `false`, e o componente re-renderiza. Uma action do mini app `investments` faz a tela de cartões re-renderizar sem motivo.

E fica pior com `useEffect`:

```tsx
// ❌ Loop infinito
const activeCards = useAppSelector(state => state.cards.items.filter(card => card.status === 'active'))

useEffect(() => {
  dispatch(trackActiveCards(activeCards.length))
}, [dispatch, activeCards])
```

O efeito despacha uma action → o seletor roda e devolve um array novo → `activeCards` "mudou" → o efeito roda de novo → despacha de novo → e assim para sempre.

**A correção:** `createSelector` lembra do resultado. Ele só recalcula quando as **entradas** mudam. Se não mudaram, devolve exatamente o mesmo array de antes, e o `===` dá `true`.

```ts
// cards.selectors.ts
import { createSelector } from '@reduxjs/toolkit'

export const selectVisibleCards = createSelector(
  [selectCards, selectShowBlockedCards], // entradas
  (cards, showBlocked) => (showBlocked ? cards : cards.filter(card => card.status === 'active')) // cálculo
)
```

Lendo o exemplo: enquanto `cards` e `showBlocked` (a preferência global de mostrar cartões bloqueados) forem os mesmos, o `filter` não roda e o componente recebe o mesmo array. Quando um dos dois muda, ele recalcula uma vez e devolve um array novo, e aí o re-render é o certo.

### Quando precisa de `createSelector`

| Seletor | Precisa? | Por quê |
|---|---|---|
| `state => state.cards.items` | Não | Devolve a mesma referência enquanto não muda |
| `state => state.cards.items.length` | Não | Número compara por valor |
| `state => state.cards.status === 'loading'` | Não | Boolean compara por valor |
| `cards.filter(...)`, `.map(...)`, `[...cards].sort(...)` | **Sim** | Cria array novo |
| `state => ({ cards, status })` | **Sim**, ou veja abaixo | Cria objeto novo |
| `createSelector([selectCards], cards => cards)` | Não faz sentido | Não deriva nada; o Redux Toolkit avisa em dev |

Regra de bolso: se o seletor devolve um **número, string ou boolean**, ou um pedaço que **já existe** no state, não precisa. Se devolve um array ou objeto **criado na hora**, precisa.

### Ler vários campos de uma vez

Devolver um objeto montado na hora cai no mesmo problema:

```tsx
// ❌ Objeto novo a cada action
const { cards, status } = useAppSelector(state => ({
  cards: selectCards(state),
  status: selectStatus(state)
}))
```

Duas saídas simples:

```tsx
// ✅ Um useAppSelector por campo (o mais simples)
const cards = useAppSelector(selectCards)
const status = useAppSelector(selectStatus)

// ✅ Ou compare campo a campo com shallowEqual
import { shallowEqual } from 'react-redux'

const { cards, status } = useAppSelector(
  state => ({ cards: selectCards(state), status: selectStatus(state) }),
  shallowEqual
)
```

### Como descobrir o problema

Em dev, na primeira vez que um seletor é chamado, o `react-redux` roda ele uma vez a mais com o mesmo state. Se os resultados forem diferentes, ele avisa no console que o seletor devolveu um resultado diferente para os mesmos parâmetros. Esse aviso quase sempre significa: "falta um `createSelector` aqui".
