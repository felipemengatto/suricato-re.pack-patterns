# 2. Dependencias compartidas y singletons

## El problema

Si el host y una mini app empaquetan cada uno su propia copia de `react-redux`, existen **dos `ReactReduxContext`**. El `<Provider>` del host queda en uno, el `useSelector` de la mini app busca en el otro, y recibes:

```
could not find react-redux context value; please ensure the component is wrapped in a <Provider>
```

Lo mismo vale para `react`, `@reduxjs/toolkit` (instancias de middleware) y el propio SDK (la store).

## La solución: una lista única de singletons

Mantén la lista en **un solo lugar**, dentro del SDK, y genera el `shared` del host y de las mini apps a partir de ella.

`packages/sdk/shared-deps.json`:

```json
[
  "react",
  "react-native",
  "react-redux",
  "@reduxjs/toolkit",
  "@react-navigation/native",
  "react-native-safe-area-context",
  "react-native-screens",
  "@my-org/sdk"
]
```

`packages/sdk/rspack/getSharedDependencies.mjs`:

```js
import { createRequire } from 'node:module'
import sharedDeps from '../shared-deps.json' with { type: 'json' }

const require = createRequire(import.meta.url)

export const getSharedDependencies = ({ eager }) =>
  Object.fromEntries(
    sharedDeps.map(name => {
      const { version } = require(`${name}/package.json`)

      return [name, { eager, requiredVersion: version, singleton: true }]
    })
  )
```

Host (`rspack.config.mjs`):

```js
new Repack.plugins.ModuleFederationPluginV2({
  name: 'host',
  remotes: getRemotes(),
  shared: getSharedDependencies({ eager: true })
})
```

Mini app:

```js
new Repack.plugins.ModuleFederationPluginV2({
  exposes: { './App': './src/App' },
  name: 'news',
  shared: getSharedDependencies({ eager: false })
})
```

## Por qué `eager` solo en el host

- **Host `eager: true`:** las libs entran en el bundle inicial y están listas antes de cualquier mini app.
- **Mini app `eager: false`:** no carga su propia copia; usa la que el host ya registró en el shared scope.

## `requiredVersion` con la versión instalada

El valor por defecto es `'*'`, y así una versión incompatible solo falla en runtime, en el celular del usuario. Al leer la versión real del `package.json`, Module Federation avisa cuando el host y la mini app difieren. Con `nodeLinker: hoisted` (pnpm) o workspaces, todos resuelven la misma versión.

## Subrutas

Si alguien importa `styled-components/native` o `react-redux/alternate-renderers`, la subruta también tiene que estar en la lista. `shared` coincide por el especificador exacto.

## Dependencias nativas

Toda lib con código nativo entra **en el host** (es el que se compila) y en la lista de singletons. Una mini app nunca agrega código nativo: el APK ya instalado no tendría ese código.
