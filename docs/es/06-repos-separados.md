# 6. Mini apps en repositorios separados

El resto de esta guía usa un monorepo, pero Module Federation no lo exige. El host solo necesita una URL para descargar la mini app del CDN. Que el build venga de un monorepo o de otro repositorio da igual.

Lo que cambia es todo lo que el monorepo resolvía solo: el SDK vía `workspace:*`, una versión por lib en el `catalog` y los cambios del SDK y de la mini app en el mismo PR. Este capítulo muestra el reemplazo de cada uno.

## Cuándo vale la pena

| Separa cuando | Quédate en el monorepo cuando |
|---|---|
| Cada mini app es de un equipo distinto | El mismo equipo toca todo |
| Cada equipo tiene su propio ritmo de release | Los cambios del SDK y de las mini apps suelen salir juntos |
| Los equipos necesitan permisos separados en git | Todos pueden ver y tocar todo |

Separar cambia comodidad por independencia. Con repos separados, la **divergencia de versiones** se vuelve el riesgo número 1, y el [capítulo 5](05-versiones.md) se vuelve todavía más importante.

## El layout recomendado

El punto medio más común: **host y SDK en el mismo repo**, y cada mini app en el suyo.

```
super-app/                 # repo del contrato: host + SDK
  packages/
    host/                  # usa el SDK vía workspace:*
    sdk/                   # publicado como @my-org/sdk

mini-app-news/             # repo del equipo de noticias
  src/
  rspack.config.mjs
  package.json             # depende de @my-org/sdk 2.3.1

mini-app-profile/          # repo del equipo de perfil
  ...
```

¿Por qué host y SDK juntos? Porque ellos **son** el contrato. El SDK que corre en el celular es el que está dentro del APK ([capítulo 5](05-versiones.md)), así que los dos tienen que cambiar en el mismo commit.

## El SDK se vuelve un paquete publicado

En el monorepo, la mini app importaba el SDK directo de la carpeta vecina. Ahora lo instala desde npm, desde un registry privado (GitHub Packages, npm org, Verdaccio).

`super-app/packages/sdk/package.json`:

```json
{
  "name": "@my-org/sdk",
  "version": "2.3.1",
  "runtimeVersion": 2,
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    },
    "./package.json": "./package.json",
    "./rspack": "./rspack/getSharedDependencies.mjs"
  },
  "files": ["dist", "rspack"],
  "peerDependencies": {
    "@react-navigation/native": "7.1.14",
    "@reduxjs/toolkit": "2.8.2",
    "react": "19.1.0",
    "react-native": "0.80.0",
    "react-native-safe-area-context": "5.5.2",
    "react-native-screens": "4.13.1",
    "react-redux": "9.2.0"
  },
  "publishConfig": {
    "registry": "https://npm.pkg.github.com"
  }
}
```

Qué hace cada parte:

- **`exports`**: la mini app importa el código (`@my-org/sdk`), el helper de rspack (`@my-org/sdk/rspack`) y lee el `package.json` (para el `runtimeVersion`).
- **`types`**: los tipos van incluidos. El `declare module '@my-org/sdk'` que la mini app usa para registrar su slice ([capítulo 3](03-store-rtk-duck.md)) funciona igual.
- **`peerDependencies` con versión exacta**: es la lista de singletons, con la versión que está en el APK. Esto es lo que reemplaza al `catalog`.

## La lista de singletons viene del SDK

En el monorepo, `shared-deps.json` tenía solo los nombres, y la versión venía de `node_modules`. Con repos separados, cada repo tiene su propio `node_modules`, así que la versión tiene que venir de un lugar que todos leen: las `peerDependencies` del SDK publicado.

`super-app/packages/sdk/rspack/getSharedDependencies.mjs`:

```js
import sdkPackage from '../package.json' with { type: 'json' }

export const getSharedDependencies = ({ eager }) => {
  const versions = { ...sdkPackage.peerDependencies, [sdkPackage.name]: sdkPackage.version }

  return Object.fromEntries(
    Object.entries(versions).map(([name, version]) => {
      return [name, { eager, requiredVersion: version, singleton: true }]
    })
  )
}
```

Ahora hay una sola fuente: una lib que es peer del SDK es singleton, con la versión que declara el SDK. El host y todas las mini apps llaman a esta misma función. Los subpaths (`react-redux/alternate-renderers`, por ejemplo) siguen teniendo que entrar en la lista aparte, como en el [capítulo 2](02-singletons.md).

## La versión del SDK y el `runtimeVersion`

Regla simple: **el major del SDK es el `runtimeVersion`**.

| Cambio en el SDK | Versión nueva | `runtimeVersion` |
|---|---|---|
| Corrección interna, sin cambiar lo que exporta | `2.3.1` → `2.3.2` (patch) | Sigue en 2 |
| Cualquier cosa de la tabla [Cuándo subirlo](05-versiones.md) del capítulo 5: export nuevo, quitado o renombrado, lib de la lista, store raíz | `2.3.2` → `3.0.0` (major) | Pasa a 3 |

Fíjate que hasta un **export nuevo** es major aquí, y no minor como en el semver común. El motivo es el del capítulo 5: el APK antiguo tiene el SDK antiguo, sin el export nuevo. En la práctica, el SDK solo usa major y patch.

Para que nadie se olvide, el CI del repo del SDK lo verifica:

`super-app/packages/sdk/scripts/check-runtime-version.mjs`:

```js
import sdkPackage from '../package.json' with { type: 'json' }

const major = Number(sdkPackage.version.split('.')[0])

if (major !== sdkPackage.runtimeVersion) {
  console.error(`SDK ${sdkPackage.version} tiene major ${major}, pero runtimeVersion ${sdkPackage.runtimeVersion}`)
  process.exit(1)
}
```

¿Y el host? Usa el SDK vía `workspace:*`, así que cada APK sale de un commit en el que el SDK también se publicó. Crea el tag `sdk@2.3.1` en ese commit: así sabes qué SDK está dentro de cada APK.

## La mini app en su propio repo

`mini-app-news/package.json`:

```json
{
  "name": "mini-app-news",
  "dependencies": {
    "@my-org/sdk": "2.3.1",
    "@react-navigation/native": "7.1.14",
    "@reduxjs/toolkit": "2.8.2",
    "react": "19.1.0",
    "react-native": "0.80.0",
    "react-native-safe-area-context": "5.5.2",
    "react-native-screens": "4.13.1",
    "react-redux": "9.2.0"
  }
}
```

- El SDK con **versión exacta**, sin `^`. La mini app elige para qué SDK (y, por lo tanto, para qué `runtimeVersion`) está hecha.
- Las libs de la lista con **las mismas versiones** que las `peerDependencies` del SDK.

`mini-app-news/.npmrc`:

```
@my-org:registry=https://npm.pkg.github.com
strict-peer-dependencies=true
```

Con `strict-peer-dependencies`, `pnpm install` **falla** si alguien instala una versión distinta de la que pide el SDK. El error aparece en la computadora del desarrollador, y no en el celular del usuario.

`mini-app-news/rspack.config.mjs` (la parte de Module Federation):

```js
import { getSharedDependencies } from '@my-org/sdk/rspack'

new Repack.plugins.ModuleFederationPluginV2({
  exposes: { './App': './src/App' },
  name: 'news',
  shared: getSharedDependencies({ eager: false })
})
```

## El CI de la mini app

El `runtimeVersion` viene del SDK instalado, así que la mini app siempre sube a la carpeta correcta:

```bash
pnpm install --frozen-lockfile
RUNTIME_VERSION=$(node -p "require('@my-org/sdk/package.json').runtimeVersion")
pnpm build:android
aws s3 sync <carpeta del build>/android "s3://my-bucket/live/$RUNTIME_VERSION/news/android/"
```

Un bonus de los repos separados: cada repo solo necesita permiso de escritura en **su propia carpeta** del CDN (`live/*/news/`). El equipo de noticias no puede sobrescribir la mini app de perfil ni por error.

## Actualizando el SDK en las mini apps

Lo que en el monorepo era un PR se vuelve una secuencia:

1. **Repo del SDK:** el cambio sale como `3.0.0` (`runtimeVersion` 3) y se publica. El host del mismo commit genera el APK 3, que **todavía no** va a la tienda.
2. **Cada repo de mini app:** actualiza `@my-org/sdk` a `3.0.0` y las libs de la lista a las versiones nuevas, compila y publica en `live/3/`.
3. **Repo del host:** con todas las mini apps en `live/3/`, el APK 3 va a la tienda.

Para no depender de que alguien se acuerde, activa Renovate o Dependabot en los repos de las mini apps. Abren el PR de actualización solos cuando sale un SDK nuevo.

¿Y las correcciones para quien todavía tiene el APK 2? Cada repo de mini app mantiene una rama `runtime-2`, con `@my-org/sdk` en `2.x`. La corrección sale de ahí y va a `live/2/`.

## Desarrollo local

**Corriendo la mini app dentro del host.** El desarrollador de la mini app necesita un host corriendo en el simulador. Dos piezas ayudan:

- El equipo del host publica en el CI el **APK de debug** del host. Así nadie necesita compilar lo nativo.
- El desarrollador de la mini app clona el repo del host solo para levantar su **dev server JS**, con la variable `LOCAL_REMOTES` diciendo qué mini apps buscar en `localhost`. Las demás siguen viniendo del CDN.

`super-app/packages/host/rspack/getRemotes.mjs`:

```js
import sdkPackage from '@my-org/sdk/package.json' with { type: 'json' }

const CDN_URL = 'https://cdn.example.com'
const CHANNEL = 'live'
const DEV_PORTS = { news: 9000, profile: 9001 }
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

Con `LOCAL_REMOTES=news pnpm start` en el host, la app carga `news` del dev server del repo de noticias (puerto 9000), y `profile` de la carpeta publicada en el CDN.

**Probando un SDK que todavía no salió.** Publica una versión de prueba (`3.0.0-beta.1`, con el tag `next`) e instálala en la mini app. Es más predecible que `pnpm link`, que suele duplicar `react` en `node_modules`.

## Resumen: monorepo vs repos separados

| | Monorepo | Repos separados |
|---|---|---|
| Cómo recibe la mini app el SDK | `workspace:*` | Paquete npm con versión exacta |
| Fuente de las versiones de las libs | `catalog` de pnpm | `peerDependencies` del SDK |
| De dónde viene el `requiredVersion` | `node_modules` + `shared-deps.json` | `peerDependencies` del SDK publicado |
| Qué bloquea una versión equivocada | El script de CI del catálogo | `strict-peer-dependencies` en el install |
| Cambiar SDK y mini app | Un PR | Publicar el SDK, después un PR por mini app |
| `runtimeVersion` | Campo en el `package.json` del SDK | El mismo campo, igual al major del SDK |
| Permiso en el CDN | Un CI sube todo | Cada repo sube solo su propia carpeta |
