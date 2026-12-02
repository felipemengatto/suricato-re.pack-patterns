# 7. TypeScript with aliases (`@/`)

An alias is an import shortcut: instead of `../../../store/hooks`, you write `@/store/hooks`. You can use it in the host and in the mini apps, each with its own configuration. The SDK has a different rule, explained below.

## Summary

| Package | Can it use `@/`? | `@/` points to | Why |
|---|---|---|---|
| `host` | Yes | `packages/host/src` | Nobody imports host code |
| `mini-app-*` | Yes | `packages/mini-app-x/src` | Each mini app is a separate build, and nobody imports its code |
| `sdk` | **No**, in the monorepo | — | The SDK code is compiled **inside** the build of the host and of each mini app. There, `@/` points to their folder |

The host and the mini apps can use the **same** `@/` without conflict: each build reads only its own configuration.

## One alias, three configurations

Three different tools read your imports, and each one needs to know the alias:

| Tool | Where to configure | If it is missing |
|---|---|---|
| TypeScript (editor and `tsc`) | `paths` in `tsconfig.json` | The build works, but the editor turns red |
| Re.Pack (Rspack, at build time) | `resolve.alias` in `rspack.config.mjs` | The editor is happy, but the build breaks with `Module not found` |
| Jest (tests) | `moduleNameMapper` in `jest.config.js` | The app works, but the tests break |

Coming from Metro or Expo? There, the alias usually goes in `babel-plugin-module-resolver`. With Re.Pack you do not need it: Rspack is what finds the file, through `resolve.alias`.

## Host

`packages/host/tsconfig.json` (keep the `extends` the React Native template already has):

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

`packages/host/rspack.config.mjs` (only the `resolve` part):

```js
import path from 'node:path'
import { fileURLToPath } from 'node:url'
import * as Repack from '@callstack/repack'

const dirname = path.dirname(fileURLToPath(import.meta.url))

// inside Repack.defineRspackConfig({ ... }):
resolve: {
  ...Repack.getResolveOptions({ enablePackageExports: true }),
  alias: {
    '@': path.resolve(dirname, 'src')
  }
}
```

`packages/host/jest.config.js`:

```js
module.exports = {
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1'
  },
  preset: 'react-native'
}
```

In the host code:

```ts
import { CardsTab } from '@/remotes/CardsTab'
import { HomeScreen } from '@/screens/HomeScreen'
```

The `@` alias only catches imports that start with `@/`. Scoped packages, like `@my-org/sdk` or `@reduxjs/toolkit`, are not affected.

## Mini app

It is the same configuration as the host, pointing to the mini app's own folder.

`packages/mini-app-cards/tsconfig.json`:

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

`packages/mini-app-cards/rspack.config.mjs` (only the `resolve` part):

```js
resolve: {
  ...Repack.getResolveOptions({ enablePackageExports: true }),
  alias: {
    '@': path.resolve(dirname, 'src')
  }
}
```

`packages/mini-app-cards/jest.config.js`:

```js
module.exports = {
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1'
  },
  preset: 'react-native'
}
```

In the mini app code:

```ts
import { loadCards, selectCards } from '@/ducks/cards'
```

In a separate repository ([chapter 6](06-separate-repos.md)), the configuration is the same.

## SDK: why not use `@/`

In the monorepo, the host and the mini apps import the SDK straight from its folder, as source code. So the SDK files are compiled **by the build of whoever imports them**, with the importer's alias.

See what happens if the SDK uses `@/`:

```ts
// packages/sdk/src/store/createAppStore.ts
import { rootReducer } from '@/store/rootReducer' // ❌
```

1. The host compiles the app. The host's Rspack reaches this SDK file.
2. For the host's Rspack, `@/` is `packages/host/src`.
3. It looks for `packages/host/src/store/rootReducer`. If it does not exist, the build breaks. If the host has a file with that name, it uses **the wrong file**, without warning.

The host's TypeScript makes the same mistake when it checks the types of the SDK files.

**The rule:** inside the SDK, use relative imports. Whoever uses the SDK always imports it by the package name (`@my-org/sdk`), never by the folder.

```ts
// packages/sdk/src/store/createAppStore.ts
import { rootReducer } from './rootReducer' // ✅
```

Keep the SDK folders shallow (`store/`, `ducks/`, `api/`), and the relative paths stay short.

You can work around it with per-folder aliases in Rspack and project references in TypeScript. But that is extra configuration in **every** consumer, for each SDK alias. Relative is simpler.

### Exception: SDK compiled before publishing

With mini apps in separate repositories ([chapter 6](06-separate-repos.md)), the SDK is compiled to `dist/` before being published. Then it can use `@/` internally, as long as the build rewrites the aliases to relative paths. `tsc-alias` does that after `tsc`:

`super-app/packages/sdk/package.json`:

```json
{
  "scripts": {
    "build": "tsc -p tsconfig.build.json && tsc-alias -p tsconfig.build.json"
  }
}
```

Whoever installs the SDK gets JavaScript and `.d.ts` files with relative paths, and the alias does not leak.

## Prefer `@/src/store`?

The guide uses `@/store` because it is shorter. If you prefer the path to start at the package root (`@/src/store`), point the alias to the root instead of `src`:

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./*"]
    }
  }
}
```

```js
alias: {
  '@': dirname
}
```

And in Jest: `'^@/(.*)$': '<rootDir>/$1'`.

## Rules

- The same `@/` in the host and in each mini app is safe: each build reads only its own configuration.
- Never create an alias to **another** package's folder (e.g. `@investments/*` → `../mini-app-investments/src/*`). That breaks the import rule from [chapter 1](01-architecture.md): a mini app does not import from the host or from another mini app.
- In the SDK, relative imports only (unless it is compiled with `tsc-alias` before publishing).
- A new alias goes into all three places: `tsconfig.json`, `rspack.config.mjs` and `jest.config.js`.
