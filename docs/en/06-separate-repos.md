# 6. Mini apps in separate repositories

The rest of this guide uses a monorepo, but Module Federation does not require one. The host only needs a URL to download the mini app from the CDN. Whether the build came from a monorepo or from another repository makes no difference.

What changes is everything the monorepo solved on its own: the SDK via `workspace:*`, one version per lib in the `catalog`, and SDK and mini app changes in the same PR. This chapter shows the replacement for each one.

## When it is worth it

| Split when | Stay in the monorepo when |
|---|---|
| Each mini app belongs to a different team | The same team works on everything |
| Each team has its own release pace | SDK and mini app changes usually ship together |
| Teams need separate git permissions | Everyone can see and change everything |

Splitting trades convenience for independence. With separate repos, **version drift** becomes risk number 1, and [chapter 5](05-versions.md) becomes even more important.

## The recommended layout

The most common middle ground: **host and SDK in the same repo**, and each mini app in its own.

```
super-app/                 # contract repo: host + SDK
  packages/
    host/                  # uses the SDK via workspace:*
    sdk/                   # published as @my-org/sdk

mini-app-news/             # news team repo
  src/
  rspack.config.mjs
  package.json             # depends on @my-org/sdk 2.3.1

mini-app-profile/          # profile team repo
  ...
```

Why host and SDK together? Because they **are** the contract. The SDK running on the phone is the one inside the APK ([chapter 5](05-versions.md)), so both need to change in the same commit.

## The SDK becomes a published package

In the monorepo, the mini app imported the SDK straight from the sibling folder. Now it installs it from npm, from a private registry (GitHub Packages, npm org, Verdaccio).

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

What each part does:

- **`exports`**: the mini app imports the code (`@my-org/sdk`), the rspack helper (`@my-org/sdk/rspack`) and reads the `package.json` (for the `runtimeVersion`).
- **`types`**: the types ship with it. The `declare module '@my-org/sdk'` the mini app uses to register its slice ([chapter 3](03-store-rtk-duck.md)) works the same.
- **`peerDependencies` with exact versions**: this is the singleton list, with the version that is in the APK. This is what replaces the `catalog`.

## The singleton list comes from the SDK

In the monorepo, `shared-deps.json` had only the names, and the version came from `node_modules`. With separate repos, each repo has its own `node_modules`, so the version must come from a place everyone reads: the published SDK's `peerDependencies`.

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

Now there is a single source: a lib that is an SDK peer is a singleton, with the version the SDK declares. The host and every mini app call this same function. Subpaths (`react-redux/alternate-renderers`, for example) still need to go into the list separately, as in [chapter 2](02-singletons.md).

## The SDK version and the `runtimeVersion`

Simple rule: **the SDK major is the `runtimeVersion`**.

| Change in the SDK | New version | `runtimeVersion` |
|---|---|---|
| Internal fix, without changing what it exports | `2.3.1` → `2.3.2` (patch) | Stays 2 |
| Anything in chapter 5's [When to bump](05-versions.md) table: new, removed or renamed export, a lib from the list, the root store | `2.3.2` → `3.0.0` (major) | Goes to 3 |

Note that even a **new export** is a major here, not a minor as in regular semver. The reason is the one from chapter 5: the old APK has the old SDK, without the new export. In practice, the SDK only uses major and patch.

So nobody forgets, the SDK repo CI checks it:

`super-app/packages/sdk/scripts/check-runtime-version.mjs`:

```js
import sdkPackage from '../package.json' with { type: 'json' }

const major = Number(sdkPackage.version.split('.')[0])

if (major !== sdkPackage.runtimeVersion) {
  console.error(`SDK ${sdkPackage.version} has major ${major}, but runtimeVersion ${sdkPackage.runtimeVersion}`)
  process.exit(1)
}
```

What about the host? It uses the SDK via `workspace:*`, so every APK comes from a commit in which the SDK was also published. Create the `sdk@2.3.1` tag on that commit: that way you know which SDK is inside each APK.

## The mini app in its own repo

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

- The SDK with an **exact version**, no `^`. The mini app chooses which SDK (and therefore which `runtimeVersion`) it is built for.
- The libs from the list with **the same versions** as the SDK's `peerDependencies`.

`mini-app-news/.npmrc`:

```
@my-org:registry=https://npm.pkg.github.com
strict-peer-dependencies=true
```

With `strict-peer-dependencies`, `pnpm install` **fails** if someone installs a version different from the one the SDK asks for. The error shows up on the developer's computer, not on the user's phone.

`mini-app-news/rspack.config.mjs` (the Module Federation part):

```js
import { getSharedDependencies } from '@my-org/sdk/rspack'

new Repack.plugins.ModuleFederationPluginV2({
  exposes: { './App': './src/App' },
  name: 'news',
  shared: getSharedDependencies({ eager: false })
})
```

## The mini app CI

The `runtimeVersion` comes from the installed SDK, so the mini app always uploads to the right folder:

```bash
pnpm install --frozen-lockfile
RUNTIME_VERSION=$(node -p "require('@my-org/sdk/package.json').runtimeVersion")
pnpm build:android
aws s3 sync <build folder>/android "s3://my-bucket/live/$RUNTIME_VERSION/news/android/"
```

A bonus of separate repos: each repo only needs write permission on **its own folder** in the CDN (`live/*/news/`). The news team cannot overwrite the profile mini app, not even by mistake.

## Updating the SDK in the mini apps

What used to be one PR in the monorepo becomes a sequence:

1. **SDK repo:** the change ships as `3.0.0` (`runtimeVersion` 3) and is published. The host from the same commit produces APK 3, which does **not** go to the store yet.
2. **Each mini app repo:** updates `@my-org/sdk` to `3.0.0` and the libs from the list to the new versions, builds and publishes to `live/3/`.
3. **Host repo:** with every mini app in `live/3/`, APK 3 goes to the store.

So you do not depend on someone remembering, turn on Renovate or Dependabot in the mini app repos. They open the update PR on their own when a new SDK comes out.

And the fixes for people who still have APK 2? Each mini app repo keeps a `runtime-2` branch, with `@my-org/sdk` on `2.x`. The fix comes from there and goes to `live/2/`.

## Local development

**Running the mini app inside the host.** The mini app developer needs a host running in the simulator. Two pieces help:

- The host team publishes the host **debug APK** in CI. That way nobody needs to compile the native code.
- The mini app developer clones the host repo only to start its **JS dev server**, with the `LOCAL_REMOTES` variable saying which mini apps to fetch from `localhost`. The others keep coming from the CDN.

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

With `LOCAL_REMOTES=news pnpm start` in the host, the app loads `news` from the news repo dev server (port 9000), and `profile` from the folder published in the CDN.

**Testing an SDK that has not shipped yet.** Publish a test version (`3.0.0-beta.1`, with the `next` tag) and install it in the mini app. It is more predictable than `pnpm link`, which often duplicates `react` in `node_modules`.

## Summary: monorepo vs separate repos

| | Monorepo | Separate repos |
|---|---|---|
| How the mini app gets the SDK | `workspace:*` | npm package with an exact version |
| Source of lib versions | pnpm `catalog` | SDK `peerDependencies` |
| Where `requiredVersion` comes from | `node_modules` + `shared-deps.json` | The published SDK's `peerDependencies` |
| What blocks a wrong version | The catalog CI script | `strict-peer-dependencies` on install |
| Changing SDK and mini app | One PR | Publish the SDK, then one PR per mini app |
| `runtimeVersion` | Field in the SDK `package.json` | The same field, equal to the SDK major |
| CDN permission | One CI uploads everything | Each repo uploads only its own folder |
