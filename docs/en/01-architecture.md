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

The installed host and the downloaded mini apps must match. Use a `runtimeVersion` (e.g. in the SDK `package.json`) and publish the mini apps at `live/<runtimeVersion>/<mini-app>/`. Bump the number whenever one of these changes:

- the public API of the SDK (types, actions, components);
- a native or shared dependency;
- the shape of the root store.

Old APKs keep reading `live/<old version>` and do not break.
