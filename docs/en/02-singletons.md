# 2. Shared dependencies and singletons

## The problem

If the host and a mini app each bundle their own copy of `react-redux`, there are **two `ReactReduxContext`s**. The host `<Provider>` sits in one, the mini app `useSelector` looks in the other, and you get:

```
could not find react-redux context value; please ensure the component is wrapped in a <Provider>
```

The same applies to `react`, `@reduxjs/toolkit` (middleware instances) and the SDK itself (the store).

## The solution: a single list of singletons

Keep the list in **one place only**, inside the SDK, and generate the `shared` of the host and of the mini apps from it.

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

## Why `eager` only in the host

- **Host `eager: true`:** the libs go into the initial bundle and are ready before any mini app.
- **Mini app `eager: false`:** it does not load its own copy; it uses the one the host already registered in the shared scope.

## `requiredVersion` with the installed version

The default is `'*'`, so an incompatible version only fails at runtime, on the user's phone. By reading the real version from `package.json`, Module Federation warns when the host and the mini app differ. With `nodeLinker: hoisted` (pnpm) or workspaces, everyone resolves the same version.

## Subpaths

If someone imports `styled-components/native` or `react-redux/alternate-renderers`, the subpath must also be in the list. `shared` matches the exact specifier.

## Native dependencies

Every lib with native code goes **in the host** (it is the one that gets compiled) and in the singleton list. A mini app never adds native code: the already installed APK would not have it.
