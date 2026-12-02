# 2. Dependências compartilhadas e singletons

## O problema

Se o host e um mini app empacotam cada um a sua cópia de `react-redux`, existem **dois `ReactReduxContext`**. O `<Provider>` do host fica em um, o `useSelector` do mini app procura no outro, e você recebe:

```
could not find react-redux context value; please ensure the component is wrapped in a <Provider>
```

O mesmo vale para `react`, `@reduxjs/toolkit` (instâncias de middleware) e o próprio SDK (a store).

## A solução: uma lista única de singletons

Mantenha a lista em **um lugar só**, dentro do SDK, e gere o `shared` do host e dos mini apps a partir dela. (Com mini apps em repositórios separados, a lista vem das `peerDependencies` do SDK; veja o [capítulo 6](06-repos-separados.md).)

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

export const getSharedDependencies = ({ eager }) => {
  return Object.fromEntries(
    sharedDeps.map(name => {
      const { version } = require(`${name}/package.json`)

      return [name, { eager, requiredVersion: version, singleton: true }]
    })
  )
}
```

Host (`rspack.config.mjs`):

```js
new Repack.plugins.ModuleFederationPluginV2({
  name: 'host',
  remotes: getRemotes({ platform }),
  shared: getSharedDependencies({ eager: true })
})
```

O `getRemotes` monta a URL de cada mini app no CDN a partir do `runtimeVersion`. Veja [Como o host chega na pasta certa](01-arquitetura.md#como-o-host-chega-na-pasta-certa).

Mini app:

```js
new Repack.plugins.ModuleFederationPluginV2({
  exposes: { './App': './src/App' },
  name: 'cards',
  shared: getSharedDependencies({ eager: false })
})
```

## Por que `eager` só no host

- **Host `eager: true`:** as libs entram no bundle inicial e estão prontas antes de qualquer mini app.
- **Mini app `eager: false`:** ele não carrega a própria cópia; usa a que o host já registrou no shared scope.

## `requiredVersion` com a versão instalada

O `getSharedDependencies` usa a versão instalada de cada lib como `requiredVersion`, e assim o Module Federation avisa quando o mini app espera uma versão diferente da que está no host. O que esse aviso significa, o que quebra e como manter as versões sincronizadas está no [capítulo 5](05-versoes.md).

## Subcaminhos

Se alguém importa `styled-components/native` ou `react-redux/alternate-renderers`, o subcaminho também precisa estar na lista. `shared` casa pelo especificador exato.

## Dependências nativas

Toda lib com código nativo entra **no host** (é ele que é compilado) e na lista de singletons. Mini app nunca adiciona nativo: o APK já instalado não teria o código.
