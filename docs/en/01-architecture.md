# 1. Architecture: host, mini apps and SDK

## The three roles

| Package | What it is | Can import from |
|---|---|---|
| `host` | The native app installed from the store. Owner of all native modules, the root navigation, the store and the `<Provider>`. | `sdk` |
| `mini-app-*` | Remote JS bundle downloaded at runtime (MF container). One feature/tab. | `sdk` |
| `sdk` | Monorepo package, **not** a remote. Shared code: store, types, theme, components, pure helpers. | external libs |

```
monorepo/
  packages/
    host/            # native app (android/, ios/), rspack.config.mjs
    sdk/             # store, global ducks, types, theme, components
      shared-deps.json
    mini-app-news/   # MF container "news"
    mini-app-profile/# MF container "profile"
```

Prefer each mini app in its own git repository? You can, and [chapter 6](06-separate-repos.md) shows what changes.

## The import rule

```
mini-app ──► sdk ◄── host
    ✖ mini-app ──► host
    ✖ mini-app ──► other mini-app
```

**Why can't a mini app import from the host?** To import from the host, the host would have to expose itself as a remote of its own mini apps. This creates a circular Module Federation dependency, and the mini app can no longer build and run on its own in dev.

**Why can't a mini app import from another mini app?** Because each one is deployed independently. If mini app A depends on B, publishing B can break A without anyone noticing.

## Where state lives

| State scope | Where the code lives | Example |
|---|---|---|
| Whole app (everyone reads) | `sdk/src/ducks/<feature>` | session, preferences, language |
| Only one mini app | `mini-app-x/src/ducks/<feature>` | news feed, cart |
| Only the host | `host/src/ducks/<feature>` | onboarding, shell state |

> The **code** of the global ducks lives in the SDK, but the store **instance** is created once in the host. Since the SDK is a singleton, all mini apps receive that same instance.

## Runtime versioning

### The problem

The host is an APK/IPA: it is compiled once, goes through the store and stays on the user's phone for months. The mini apps are JS bundles downloaded at runtime and can change every day. If a mini app built against a new SDK is served to an old APK, it looks for an action, a component or a native module that does not exist there, and the app breaks in the user's hands.

### Where the deploy goes

The mini app does **not** go to the store or inside the APK. The Re.Pack build generates the container for each platform (`mf-manifest.json` + bundles and chunks). That folder is uploaded to a static file storage served by a CDN (e.g. S3 + CloudFront):

```
https://cdn.example.com/
  live/
    1/
      news/
        android/   # mf-manifest.json, *.bundle
        ios/
      profile/
        android/
        ios/
    2/
      news/
      profile/
```

### Why this structure

| Level | What it is | Why it exists |
|---|---|---|
| `live/` | The channel: what real users download. | Lets you keep other channels next to it (e.g. `staging/`) to test a mini app without touching production. Promoting means copying from one channel to the other. |
| `<runtimeVersion>/` | The contract between APK and bundles. | Each APK only asks for the folder of the version it was compiled with. Publishing version 2 never overwrites what version 1 APKs read. |
| `<mini-app>/` | One MF container. | Each mini app is deployed independently: publishing `news` does not touch `profile`. |

### How the host reaches the right folder

The `runtimeVersion` lives in the SDK `package.json` (`"runtimeVersion": 2`). The host reads this number **at build time**, so it gets baked into the APK:

`packages/host/rspack/getRemotes.mjs`:

```js
import sdkPackage from '@my-org/sdk/package.json' with { type: 'json' }

const CDN_URL = 'https://cdn.example.com'
const CHANNEL = 'live'
const MINI_APPS = ['news', 'profile']

export const getRemotes = ({ platform }) => {
  return Object.fromEntries(
    MINI_APPS.map(name => {
      const url = `${CDN_URL}/${CHANNEL}/${sdkPackage.runtimeVersion}/${name}/${platform}/mf-manifest.json`

      return [name, `${name}@${url}`]
    })
  )
}
```

In the mini app CI, the upload target uses the same number: `live/2/news/android/`.

### When to bump the number

Bump the `runtimeVersion` whenever one of these changes:

- the public API of the SDK (types, actions, components);
- a native or shared dependency;
- the shape of the root store.

After bumping, publish the mini apps to the new folder **before** releasing the new APK in the store. Old APKs keep reading `live/<old version>` and do not break. A change that does not touch the contract (bug fix, new screen inside the mini app) goes to the current folder, without bumping the number.

To understand how `runtimeVersion` and `requiredVersion` work together, when to bump the number and what breaks, see [chapter 5](05-versions.md).
