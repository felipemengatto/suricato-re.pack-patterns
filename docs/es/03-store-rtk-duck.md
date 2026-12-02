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

Un selector es solo una función que recibe el state y devuelve una parte de él:

```ts
const selectItems = (state: RootState) => state.news.items
```

### Cómo decide `useAppSelector` volver a renderizar

Cada vez que se despacha **cualquier** action, en cualquier slice, desde cualquier mini app, `useAppSelector`:

1. vuelve a ejecutar tu selector;
2. compara el resultado nuevo con el anterior usando `===`;
3. si son iguales, no hace nada. Si son distintos, vuelve a renderizar el componente.

El detalle que atrapa a todos: `===` compara **referencia**, no contenido. Dos arrays con los mismos elementos son distintos si son arrays nuevos:

```ts
[1, 2] === [1, 2] // false: son dos arrays distintos
const a = [1, 2]
a === a           // true: es el mismo array
```

¿Y por qué funciona `state.news.items`? Porque Redux Toolkit (vía Immer) solo crea objetos nuevos para lo que cambió. Si una action cambia el `status`, `items` sigue siendo **el mismo array** de antes, y el `===` da `true`.

### Regla 1: lee por selector, y la parte más pequeña posible

```tsx
// ❌ La store entera: se vuelve a renderizar con cada action de toda la app
const state = useAppSelector(state => state)
const items = state.news.items

// ❌ El slice entero: se vuelve a renderizar cuando cambia status, error o loadedAt,
// aunque la pantalla solo muestre los items
const news = useAppSelector(state => state.news)

// ✅ Solo lo que usa la pantalla, por el selector del duck
const items = useAppSelector(selectItems)
```

| El componente lee | Se vuelve a renderizar cuando |
|---|---|
| `state => state` | Cualquier action, de cualquier mini app |
| `state => state.news` | Cambia cualquier campo del slice `news` |
| `selectItems` | Solo cuando cambia la lista de items |

Usar el selector del duck, en vez de escribir `state => state.news.items` en el componente, trae dos ventajas más:

- **La forma del state queda oculta.** Si el slice cambia de forma, ajustas el selector y ningún componente cambia.
- **Funciona antes de que el slice exista.** El slice de una mini app se inyecta en runtime. Antes de la inyección, `state.news` es `undefined` y `state.news.items` se rompe. Los selectores que devuelve `injectInto` retornan el `initialState` en ese caso (TypeScript también avisa, porque los slices inyectados son opcionales en `RootState`).

### Regla 2: ¿derivaste algo? Usa `createSelector`

"Derivar" es calcular algo nuevo a partir del state: `filter`, `map`, `sort`, `{ ...spread }`, armar un objeto. Todo eso crea un array u objeto **nuevo** en cada llamada.

```tsx
// ❌ filter crea un array nuevo cada vez que corre el selector
const visible = useAppSelector(state =>
  state.news.items.filter(item => item.read === false)
)
```

Qué pasa: `useAppSelector` ejecuta el selector con cada action, recibe un array nuevo, el `===` da `false`, y el componente se vuelve a renderizar. Una action de la mini app `profile` hace que la pantalla de noticias se vuelva a renderizar sin motivo.

Y empeora con `useEffect`:

```tsx
// ❌ Loop infinito
const visible = useAppSelector(state => state.news.items.filter(item => !item.read))

useEffect(() => {
  dispatch(trackVisible(visible.length))
}, [dispatch, visible])
```

El efecto despacha una action → el selector corre y devuelve un array nuevo → `visible` "cambió" → el efecto corre de nuevo → despacha de nuevo → y así para siempre.

**La corrección:** `createSelector` recuerda el resultado. Solo recalcula cuando cambian las **entradas**. Si no cambiaron, devuelve exactamente el mismo array de antes, y el `===` da `true`.

```ts
// news.selectors.ts
import { createSelector } from '@reduxjs/toolkit'

export const selectVisibleItems = createSelector(
  [selectItems, selectLanguages], // entradas
  (items, languages) => items.filter(item => languages.includes(item.language)) // cálculo
)
```

Leyendo el ejemplo: mientras `items` y `languages` sean los mismos, el `filter` no corre y el componente recibe el mismo array. Cuando uno de los dos cambia, recalcula una vez y devuelve un array nuevo, y ahí el render es el correcto.

### Cuándo hace falta `createSelector`

| Selector | ¿Hace falta? | Por qué |
|---|---|---|
| `state => state.news.items` | No | Devuelve la misma referencia mientras no cambia |
| `state => state.news.items.length` | No | Un número se compara por valor |
| `state => state.news.status === 'loading'` | No | Un boolean se compara por valor |
| `items.filter(...)`, `.map(...)`, `[...items].sort(...)` | **Sí** | Crea un array nuevo |
| `state => ({ items, status })` | **Sí**, o mira abajo | Crea un objeto nuevo |
| `createSelector([selectItems], items => items)` | No tiene sentido | No deriva nada; Redux Toolkit avisa en dev |

Regla práctica: si el selector devuelve un **número, string o boolean**, o una parte que **ya existe** en el state, no hace falta. Si devuelve un array u objeto **creado en el momento**, sí.

### Leer varios campos a la vez

Devolver un objeto armado en el momento cae en el mismo problema:

```tsx
// ❌ Objeto nuevo con cada action
const { items, status } = useAppSelector(state => ({
  items: selectItems(state),
  status: selectStatus(state)
}))
```

Dos salidas simples:

```tsx
// ✅ Un useAppSelector por campo (lo más simple)
const items = useAppSelector(selectItems)
const status = useAppSelector(selectStatus)

// ✅ O compara campo por campo con shallowEqual
import { shallowEqual } from 'react-redux'

const { items, status } = useAppSelector(
  state => ({ items: selectItems(state), status: selectStatus(state) }),
  shallowEqual
)
```

### Cómo detectar el problema

En dev, la primera vez que se llama a un selector, `react-redux` lo ejecuta una vez más con el mismo state. Si los resultados son distintos, avisa en la consola que el selector devolvió un resultado distinto para los mismos parámetros. Ese aviso casi siempre significa: "aquí falta un `createSelector`".
