# 1. Arquitectura: host, mini apps y SDK

## Los tres roles

| Paquete | Qué es | Puede importar de |
|---|---|---|
| `host` | La app nativa instalada desde la tienda. Dueña de todos los módulos nativos, de la navegación raíz, de la store y del `<Provider>`. | `sdk` |
| `mini-app-*` | Bundle JS remoto descargado en runtime (contenedor MF). Una feature/pestaña. | `sdk` |
| `sdk` | Paquete del monorepo, **no** es un remote. Código compartido: store, tipos, tema, componentes, helpers puros. | libs externas |

```
monorepo/
  packages/
    host/                 # app nativa (android/, ios/), rspack.config.mjs
    sdk/                  # store, ducks globales, tipos, tema, componentes
      shared-deps.json
    mini-app-cards/       # contenedor MF "cards"
    mini-app-investments/ # contenedor MF "investments"
    mini-app-insurance/   # contenedor MF "insurance"
```

¿Prefieres cada mini app en su propio repositorio git? Se puede, y el [capítulo 6](06-repos-separados.md) muestra qué cambia.

## La regla de importación

```
mini-app ──► sdk ◄── host
    ✖ mini-app ──► host
    ✖ mini-app ──► otra mini-app
```

**¿Por qué la mini app no importa del host?** Para importar del host, este tendría que exponerse como remote de sus propias mini apps. Eso crea una dependencia circular de Module Federation y la mini app deja de compilar y correr aislada en dev.

**¿Por qué la mini app no importa de otra mini app?** Porque cada una tiene su propio deploy. Si la mini app A depende de la B, publicar la B puede romper la A sin que nadie lo note.

## Dónde vive el estado

| Alcance del estado | Dónde está el código | Ejemplo |
|---|---|---|
| Toda la app (todos leen) | `sdk/src/ducks/<feature>` | sesión, preferencias, idioma |
| Solo de una mini app | `mini-app-x/src/ducks/<feature>` | lista de tarjetas, cartera de inversiones |
| Solo del host | `host/src/ducks/<feature>` | onboarding, estado del shell |

> El **código** de los ducks globales vive en el SDK, pero la **instancia** de la store se crea una sola vez en el host. Como el SDK es singleton, todas las mini apps reciben esa misma instancia.

## El host carga la mini app

Aquí es donde se juntan las piezas: la mini app expone una pantalla, y el host carga esa pantalla como si fuera un componente cualquiera.

### La mini app expone una pantalla

En el `rspack.config.mjs` de la mini app, `exposes` dice qué puede importar el host (el config completo está en el [capítulo 2](02-singletons.md)):

```js
exposes: { './App': './src/App' }
```

El `name` del container, en el config de la mini app, tiene que ser un identificador JavaScript válido: `cards` funciona, `mini-app-cards` da error.

`mini-app-cards/src/App.tsx`: la puerta de entrada de la mini app.

```tsx
import { CardsScreen } from './screens/CardsScreen'

const App = () => <CardsScreen />

export default App
```

### El host la carga con `import()`

`host/src/remotes/CardsTab.tsx`:

```tsx
import { lazy, Suspense } from 'react'
import { ActivityIndicator, Text } from 'react-native'
import { ErrorBoundary } from 'react-error-boundary'

const CardsApp = lazy(() => import('cards/App'))

export const CardsTab = () => {
  return (
    <ErrorBoundary fallback={<Text>Tarjetas no disponibles ahora.</Text>}>
      <Suspense fallback={<ActivityIndicator />}>
        <CardsApp />
      </Suspense>
    </ErrorBoundary>
  )
}
```

`host/src/remotes/remotes.d.ts`:

```ts
declare module 'cards/App' {
  import type { ComponentType } from 'react'

  const App: ComponentType
  export default App
}
```

Cada pieza tiene un papel:

- **`import('cards/App')`**: un import dinámico común. Module Federation lo intercepta, descarga la mini app y devuelve el módulo expuesto. El nombre es `<remote>/<clave de exposes sin el ./>`, y la URL de donde descarga viene de `getRemotes` (mira [Cómo llega el host a la carpeta correcta](#cómo-llega-el-host-a-la-carpeta-correcta)).
- **`lazy`**: solo hace el import cuando la pestaña se renderiza por primera vez. Quien nunca abre la pestaña nunca descarga la mini app.
- **`Suspense`**: muestra el spinner mientras se descarga.
- **`ErrorBoundary`** (del paquete `react-error-boundary`): si no hay internet o falla el CDN, muestra el mensaje, y el resto de la app sigue funcionando.
- **`remotes.d.ts`**: TypeScript no conoce `cards/App`, porque ese módulo solo existe en runtime. La declaración dice qué exporta.

### Entra en la navegación como cualquier pantalla

`host/src/navigation/RootNavigator.tsx`:

```tsx
import { NavigationContainer } from '@react-navigation/native'
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs'

import { CardsTab } from '../remotes/CardsTab'
import { InsuranceTab } from '../remotes/InsuranceTab'
import { InvestmentsTab } from '../remotes/InvestmentsTab'
import { HomeScreen } from '../screens/HomeScreen'

const Tab = createBottomTabNavigator()

export const RootNavigator = () => {
  return (
    <NavigationContainer>
      <Tab.Navigator>
        <Tab.Screen component={HomeScreen} name="Home" />
        <Tab.Screen component={CardsTab} name="Cards" />
        <Tab.Screen component={InvestmentsTab} name="Investments" />
        <Tab.Screen component={InsuranceTab} name="Insurance" />
      </Tab.Navigator>
    </NavigationContainer>
  )
}
```

Para React Navigation, `CardsTab` es solo un componente más. `InvestmentsTab` e `InsuranceTab` siguen el mismo modelo que `CardsTab`.

Si la mini app tiene varias pantallas, su `App` puede renderizar su propio navigator, anidado en la pestaña. Funciona porque `@react-navigation/native` es singleton. Si usa otro paquete de navegación (ej.: `@react-navigation/native-stack`), agrega ese paquete también a la lista de singletons.

## Versionado de runtime

### El problema

El host es un APK/IPA: se compila una vez, pasa por la tienda y se queda meses en el celular del usuario. Las mini apps son bundles JS descargados en runtime y pueden cambiar todos los días. Si una mini app compilada contra un SDK nuevo se sirve a un APK antiguo, busca una acción, un componente o un módulo nativo que ahí no existe, y la app se rompe en las manos del usuario.

### Dónde va el deploy

La mini app **no** va a la tienda ni dentro del APK. El build de Re.Pack genera, por plataforma, el contenedor (`mf-manifest.json` + bundles y chunks). Esa carpeta se sube a un almacenamiento de archivos estáticos servido por un CDN (por ejemplo, S3 + CloudFront):

```
https://cdn.example.com/
  live/
    1/
      cards/
        android/   # mf-manifest.json, *.bundle
        ios/
      investments/
        android/
        ios/
    2/
      cards/
      investments/
```

### Por qué esta estructura

| Nivel | Qué es | Por qué existe |
|---|---|---|
| `live/` | El canal: lo que descargan los usuarios reales. | Permite tener otros canales al lado (por ejemplo, `staging/`) para probar una mini app sin tocar producción. Promover es copiar de un canal al otro. |
| `<runtimeVersion>/` | El contrato entre el APK y los bundles. | Cada APK solo pide la carpeta de la versión con la que se compiló. Publicar la versión 2 nunca sobrescribe lo que leen los APK de la versión 1. |
| `<mini-app>/` | Un contenedor MF. | Cada mini app tiene deploy independiente: publicar `cards` no toca `investments`. |

### Cómo llega el host a la carpeta correcta

El `runtimeVersion` vive en el `package.json` del SDK (`"runtimeVersion": 2`). El host lee ese número **en el build**, así que queda grabado en el APK:

`packages/host/rspack/getRemotes.mjs`:

```js
import sdkPackage from '@my-org/sdk/package.json' with { type: 'json' }

const CDN_URL = 'https://cdn.example.com'
const CHANNEL = 'live'
const MINI_APPS = ['cards', 'investments', 'insurance']

export const getRemotes = ({ platform }) => {
  return Object.fromEntries(
    MINI_APPS.map(name => {
      const url = `${CDN_URL}/${CHANNEL}/${sdkPackage.runtimeVersion}/${name}/${platform}/mf-manifest.json`

      return [name, `${name}@${url}`]
    })
  )
}
```

En el CI de la mini app, el destino del upload usa el mismo número: `live/2/cards/android/`.

### Cuándo subir el número

Sube el `runtimeVersion` siempre que cambie:

- la API pública del SDK (tipos, acciones, componentes);
- una dependencia nativa o compartida;
- la forma de la store raíz.

Después de subirlo, publica las mini apps en la carpeta nueva **antes** de liberar el APK nuevo en la tienda. Los APK antiguos siguen leyendo `live/<versión anterior>` y no se rompen. Un cambio que no toca el contrato (bug fix, pantalla nueva dentro de la mini app) va a la carpeta actual, sin subir el número.

Para entender cómo trabajan juntos el `runtimeVersion` y el `requiredVersion`, cuándo subir el número y qué se rompe, mira el [capítulo 5](05-versiones.md).

## Ejecutar en dev

Con Metro hay un solo dev server. Aquí, **cada paquete tiene el suyo**: el host y cada mini app levantan su propio dev server, cada uno en un puerto.

### Activar Re.Pack en lugar de Metro

En cada paquete (host y mini apps), `react-native.config.js` cambia los comandos `start` y `bundle` de Metro por los de Re.Pack:

`react-native.config.js`:

```js
module.exports = {
  commands: require('@callstack/repack/commands/rspack')
}
```

Esto cubre `react-native start` y `react-native bundle`. En los builds de release de iOS, la fase "Bundle React Native code and images" de Xcode también tiene que usar Re.Pack; la guía de migración desde Metro, en la doc de Re.Pack, muestra el ajuste. En un proyecto nuevo, `npx @callstack/repack-init` automatiza buena parte de esta configuración.

### Un puerto por paquete

| Paquete | Puerto |
|---|---|
| `host` | 8081 (el por defecto) |
| `mini-app-cards` | 9000 |
| `mini-app-investments` | 9001 |
| `mini-app-insurance` | 9002 |

`mini-app-cards/package.json`:

```json
{
  "scripts": {
    "start": "react-native start --port 9000"
  }
}
```

### El host apunta a `localhost`

En dev, el host tiene que buscar la mini app en su dev server, y no en el CDN. Esta es la versión final de `getRemotes`: la variable `LOCAL_REMOTES` dice qué mini apps vienen de `localhost`, y las demás siguen viniendo del CDN.

`packages/host/rspack/getRemotes.mjs`:

```js
import sdkPackage from '@my-org/sdk/package.json' with { type: 'json' }

const CDN_URL = 'https://cdn.example.com'
const CHANNEL = 'live'
const DEV_PORTS = { cards: 9000, investments: 9001, insurance: 9002 }
const LOCAL_REMOTES = (process.env.LOCAL_REMOTES ?? '').split(',')

export const getRemotes = ({ platform }) => {
  return Object.fromEntries(
    Object.keys(DEV_PORTS).map(name => {
      const base = LOCAL_REMOTES.includes(name)
        ? `http://localhost:${DEV_PORTS[name]}`
        : `${CDN_URL}/${CHANNEL}/${sdkPackage.runtimeVersion}/${name}`

      return [name, `${name}@${base}/${platform}/mf-manifest.json`]
    })
  )
}
```

Así solo necesitas correr el dev server de la mini app en la que estás trabajando.

### Paso a paso

```bash
# terminal 1: dev server de la mini app
pnpm --filter mini-app-cards start

# terminal 2: dev server del host, buscando cards en localhost
LOCAL_REMOTES=cards pnpm --filter host start

# solo en el emulador Android: libera el puerto de la mini app
adb reverse tcp:9000 tcp:9000

# terminal 3: instala y abre la app
pnpm --filter host android
```

`adb reverse` es la trampa más común. En el emulador Android, `localhost` es el propio emulador, y no tu computadora. `react-native run-android` ya libera el puerto 8081 del host, pero no los puertos de las mini apps. Sin eso, la pestaña de la mini app cae en el `ErrorBoundary`. El simulador de iOS no lo necesita.
