# 2. Dependências compartilhadas e singletons

## O problema

Se o host e um mini app empacotam cada um a sua cópia de `react-redux`, existem **dois `ReactReduxContext`**. O `<Provider>` do host fica em um, o `useSelector` do mini app procura no outro, e você recebe:

```
could not find react-redux context value; please ensure the component is wrapped in a <Provider>
```

O mesmo vale para `react`, `@reduxjs/toolkit` (instâncias de middleware) e o próprio SDK (a store).

## A solução: uma lista única de singletons

Mantenha a lista em **um lugar só**, dentro do SDK, e gere o `shared` do host e dos mini apps a partir dela.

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

## Por que `eager` só no host

- **Host `eager: true`:** as libs entram no bundle inicial e estão prontas antes de qualquer mini app.
- **Mini app `eager: false`:** ele não carrega a própria cópia; usa a que o host já registrou no shared scope.

## `requiredVersion` com a versão instalada

O padrão é `'*'`, e aí uma versão incompatível só falha em runtime, no celular do usuário. Lendo a versão real do `package.json`, o Module Federation avisa quando host e mini app divergem. Com `nodeLinker: hoisted` (pnpm) ou workspaces, todos resolvem a mesma versão.

## Subcaminhos

Se alguém importa `styled-components/native` ou `react-redux/alternate-renderers`, o subcaminho também precisa estar na lista. `shared` casa pelo especificador exato.

## Dependências nativas

Toda lib com código nativo entra **no host** (é ele que é compilado) e na lista de singletons. Mini app nunca adiciona nativo: o APK já instalado não teria o código.
