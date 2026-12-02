# 4. Thunks y llamadas a la API

## Regla

Toda llamada a la API vive en un `createAsyncThunk` dentro del duck del **dueño de la feature**. Un componente nunca llama a `fetch`.

## Cliente HTTP vía `extraArgument`

El host inyecta el cliente una sola vez; los thunks lo reciben listo y las pruebas lo cambian por un mock.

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

## API del SDK y API de la mini app

Dos cosas distintas suelen llamarse "API": el **cliente HTTP** y los **endpoints**.

**El cliente siempre viene del SDK.** `createApi` vive en el SDK, el host crea una instancia con la URL base y entra en la store como `extra.api`. Todo thunk, sea del SDK, del host o de una mini app, recibe ese mismo cliente listo. Nadie más llama a `fetch` ni arma la URL base.

**El endpoint vive con el dueño del dato.** Dónde va el thunk lo decide la pregunta "¿quién usa este dato?":

| Dato | Ejemplo | Thunk y slice viven en | Quién despacha | Quién lee |
|---|---|---|---|---|
| Global, lo usan todos | Perfil del usuario, sesión | `sdk/src/ducks/<feature>` | El host (en el login, al abrir la app) | El host y cualquier mini app, por el selector del SDK |
| De una sola mini app | Lista de tarjetas | `mini-app-x/src/ducks/<feature>` | La pantalla de la mini app | Solo esa mini app |
| Solo del host | Onboarding | `host/src/ducks/<feature>` | El host | Solo el host |

### API del SDK

- El thunk y el slice son del SDK y se exportan desde `@my-org/sdk`.
- **El host lo carga**, una vez, en el momento correcto (login, apertura de la app). Las mini apps solo **leen** por el selector. Si cada mini app despachara su propio `loadProfile`, el mismo endpoint se llamaría varias veces.
- Una mini app puede despachar un thunk del SDK cuando necesita **actualizar** un dato global. Ejemplo: después de que el cliente actualiza sus datos personales en la mini app de seguros, esta llama a `loadProfile()` para que el host y las otras mini apps vean el nombre nuevo.
- ¿Cambió un thunk o un selector del SDK? Es un cambio de API del SDK: sube el `runtimeVersion` ([capítulo 5](05-versiones.md)).

### API de la mini app

- El thunk y el slice viven en el duck de la mini app y usan el mismo `extra.api`. El slice se inyecta cuando la mini app carga ([capítulo 3](03-store-rtk-duck.md#la-mini-app-inyecta-su-propio-slice)).
- Ningún otro paquete importa ese thunk. Si otra mini app también necesita el dato, es global: mueve el duck al SDK.
- ¿Cambió solo el endpoint de la mini app? No hace falta subir el `runtimeVersion`. Basta con publicar la mini app de nuevo.

### Mini app que habla con otro backend

Si la mini app usa un servicio con otra URL base (ej.: la mini app de inversiones hablando con la API de la corredora), crea su propio cliente con el mismo `createApi` del SDK:

`mini-app-investments/src/api/brokerClient.ts`:

```ts
import { createApi } from '@my-org/sdk'

export const brokerClient = createApi('https://broker.example.com')
```

El thunk usa `brokerClient.get(...)` en lugar de `extra.api.get(...)`. El costo es que el cliente ya no viene de la store, así que en las pruebas cambias el módulo con `jest.mock('../../api/brokerClient')`. Úsalo solo cuando la URL base sea realmente otra.

## La regla de negocio vive en el duck

Ordenar, agrupar, elegir el destacado: funciones puras en el duck, aplicadas en el reducer o en el selector memoizado. El componente solo presenta.

## Ejemplos completos: pantalla + duck + API

Los dos ejemplos siguen el mismo camino:

```
pantalla monta → dispatch(thunk) → pending: status 'loading' → spinner
               → extra.api.get(...) → fulfilled: datos en el slice → la pantalla los muestra
                                    → rejected: error en el slice → pantalla de error
```

La pantalla solo hace dos cosas: despacha el thunk y lee por selector. El que sabe hablar con la API es el thunk, y el que guarda el resultado es el slice.

### En la mini app: lista de tarjetas

El dato es solo de la mini app `cards`, así que todo vive en su duck.

`mini-app-cards/src/ducks/cards/cards.types.ts`:

```ts
export type Card = {
  id: string
  lastDigits: string
  nickname: string
  status: 'active' | 'blocked'
}

export type CardsState = {
  error: string | null
  items: Card[]
  loadedAt: number | null
  status: 'error' | 'idle' | 'loading' | 'success'
}
```

`mini-app-cards/src/ducks/cards/cards.thunks.ts`:

```ts
import { createAppThunk } from '@my-org/sdk'

import type { Card } from './cards.types'

export const loadCards = createAppThunk('cards/list/load', async (_: void, { extra }) => {
  return extra.api.get<Card[]>('/cards')
})
```

`mini-app-cards/src/ducks/cards/cards.slice.ts`: es el slice del [capítulo 3](03-store-rtk-duck.md#la-mini-app-inyecta-su-propio-slice), con un selector más para el error:

```ts
  selectors: {
    selectCards: state => state.items,
    selectError: state => state.error,
    selectStatus: state => state.status
  }
```

```ts
export const { selectCards, selectError, selectStatus } = cardsSlice.selectors
```

`mini-app-cards/src/ducks/cards/index.ts` (la única puerta de entrada del duck):

```ts
export { loadCards } from './cards.thunks'
export { reset, selectCards, selectError, selectStatus } from './cards.slice'
export type { Card } from './cards.types'
```

`mini-app-cards/src/screens/CardsScreen.tsx`:

```tsx
import { useEffect } from 'react'
import { ActivityIndicator, Button, FlatList, Text, View } from 'react-native'

import { useAppDispatch, useAppSelector } from '@my-org/sdk'

import { loadCards, selectCards, selectError, selectStatus } from '../ducks/cards'

export const CardsScreen = () => {
  const dispatch = useAppDispatch()
  const cards = useAppSelector(selectCards)
  const status = useAppSelector(selectStatus)
  const error = useAppSelector(selectError)

  useEffect(() => {
    dispatch(loadCards())
  }, [dispatch])

  if (status === 'idle' || status === 'loading') {
    return <ActivityIndicator />
  }

  if (status === 'error') {
    return (
      <View>
        <Text>{error}</Text>
        <Button onPress={() => dispatch(loadCards())} title="Reintentar" />
      </View>
    )
  }

  return (
    <FlatList
      data={cards}
      keyExtractor={card => card.id}
      renderItem={({ item: card }) => <Text>{card.nickname} •••• {card.lastDigits}</Text>}
    />
  )
}
```

Qué pasa, paso a paso:

1. El host abre la pestaña de tarjetas y carga la mini app.
2. `CardsScreen` importa del duck, el módulo del slice se evalúa y el slice `cards` se inyecta en la store.
3. La pantalla monta y despacha `loadCards()`.
4. `loadCards.pending` → `status: 'loading'` → spinner.
5. El thunk llama a `extra.api.get('/cards')` con el cliente que creó el host.
6. Salió bien: `fulfilled` → `items` lleno, `status: 'success'` → lista. Salió mal: `rejected` → `error` lleno → pantalla de error con "Reintentar".

### En el host: saludo con el perfil del usuario

El perfil lo usan el host y las mini apps, así que el duck vive en el **SDK**. El host lo carga; todos lo leen.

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

A diferencia del slice de la mini app, este **no** usa `injectInto`: ya entra en el `combineSlices` del `rootReducer` ([capítulo 3](03-store-rtk-duck.md#la-store-vive-en-el-sdk-y-acepta-slices-inyectados)), porque existe desde que se abre la app.

`sdk/src/index.ts` (lo que expone el SDK):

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
    return <Text>No se pudo cargar tu perfil.</Text>
  }

  return <Text>Hola, {profile.name}!</Text>
}
```

Y la mini app, para mostrar el nombre del usuario, **solo lee**. No despacha `loadProfile`, porque el host ya lo cargó:

```tsx
import { selectProfile, useAppSelector } from '@my-org/sdk'

const profile = useAppSelector(selectProfile)
```

### Resumen de los dos ejemplos

| | Mini app (`cards`) | Host (perfil) |
|---|---|---|
| Dónde vive el duck | `mini-app-cards/src/ducks/cards` | `sdk/src/ducks/session` |
| Cómo entra el slice en la store | `injectInto` cuando carga la mini app | `combineSlices` desde el inicio |
| Quién despacha el thunk | `CardsScreen` | La `HomeScreen` del host |
| Quién lee | Solo la mini app | El host y todas las mini apps |
| ¿Cambió el thunk, hay que subir el `runtimeVersion`? | No | Sí (es API del SDK) |
## Prueba del thunk

```ts
const api = { get: jest.fn().mockResolvedValue([{ id: '1' }]) }
const store = createAppStore({ api })

await store.dispatch(loadCards())

expect(selectCards(store.getState())).toEqual([{ id: '1' }])
```

Como la store viene de una fábrica, cada prueba empieza con una store nueva, sin `reset` manual.

## ¿RTK Query?

Funciona con el mismo esquema: `createApi` de RTK Query también tiene `injectEndpoints`, así que cada mini app inyecta sus propios endpoints en una `baseApi` del SDK. Usa thunks cuando haya regla de negocio entre la respuesta y el estado; RTK Query cuando sea solo caché de datos remotos.
