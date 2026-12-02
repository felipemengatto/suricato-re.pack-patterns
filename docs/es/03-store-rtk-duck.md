# 3. Una store: Redux Toolkit + duck pattern

## Estructura de un duck

```
ducks/news/
  __tests__/news.test.ts
  index.ts            # API pública del duck
  news.slice.ts       # createSlice: estado y reducers
  news.thunks.ts      # createAsyncThunk: llamadas a la API
  news.selectors.ts   # selectores (createSelector cuando se derive)
  news.types.ts       # tipos del estado
```

Regla: un componente nunca importa un archivo interno del duck, solo el `index.ts`.

## La store vive en el SDK y acepta slices inyectados

Redux Toolkit 2 tiene `combineSlices`, que crea un reducer raíz donde los slices pueden **inyectarse después**. Es exactamente lo que necesitan las mini apps cargadas en runtime.

`sdk/src/store/rootReducer.ts`:

```ts
import { combineSlices } from '@reduxjs/toolkit'

import { preferencesSlice } from '../ducks/preferences'
import { sessionSlice } from '../ducks/session'

// Los slices globales entran desde el inicio; los de las mini apps se inyectan después.
export const rootReducer = combineSlices(preferencesSlice, sessionSlice)
  .withLazyLoadedSlices<LazyLoadedSlices>()

// Cada mini app amplía esta interfaz (declaration merging).
export interface LazyLoadedSlices {}

export type RootState = ReturnType<typeof rootReducer>
```

`sdk/src/store/createAppStore.ts`:

```ts
import { configureStore } from '@reduxjs/toolkit'

import type { Api } from '../api/createApi'
import { rootReducer } from './rootReducer'

// El cliente HTTP (capítulo 4) entra como argumento extra de los thunks.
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

> El SDK exporta la **fábrica** (`createAppStore`), no una store ya creada. Quien la llama es el host, una sola vez. Esto evita una segunda store si el SDK se evalúa dos veces por error y permite que las pruebas creen stores limpias.

## El host crea la store y el Provider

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

La mini app **no** crea store ni `<Provider>`. Se renderiza dentro del árbol del host y hereda el contexto (que es el mismo porque `react-redux` es singleton).

## La mini app inyecta su propio slice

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

// Se inyecta en el reducer raíz del SDK cuando carga el módulo de la mini app.
export const newsSlice = slice.injectInto(rootReducer)

export const { reset } = newsSlice.actions
export const { selectItems, selectStatus } = newsSlice.selectors

declare module '@my-org/sdk' {
  interface LazyLoadedSlices extends WithSlice<typeof slice> {}
}
```

`injectInto` también devuelve selectores que funcionan incluso antes del primer dispatch (retornan el `initialState`).

## Nombres de slice

El `name` es la clave en la store global. Ponle un prefijo con el nombre de la mini app para no chocar: `news/feed`, `profile/settings`. Dos mini apps que inyectan el mismo nombre se sobrescriben en silencio.

## Selectores

- Lee siempre por selector, nunca la store completa.
- Un selector que **deriva** (filter/map) usa `createSelector`; si no, crea una referencia nueva en cada render y el componente se vuelve a renderizar en bucle.

```ts
export const selectVisibleItems = createSelector(
  [selectItems, selectLanguages],
  (items, languages) => items.filter(item => languages.includes(item.language))
)
```
