# 0. Concepts: before you start

This chapter is for people who know React Native, Metro and Expo, but have never used Re.Pack or built a super app. It explains the pieces and names the rest of the guide uses without stopping to explain.

## What a super app is

It is **a single app in the store**, built from several independent parts. Each part, the **mini app**, is made by one team and published without a new store release.

Think of a banking app: the cards tab, the investments tab and the insurance tab can be three mini apps, from three different teams. The app installed on the phone is only the "shell" (the **host**). It downloads each tab when the user opens it.

| You gain | You pay |
|---|---|
| Each team publishes its part without waiting for the others | More pieces to configure (bundler, CDN, versions) |
| Fixes reach users without going through store review | Host and mini apps must agree on versions ([chapter 5](05-versions.md)) |
| The initial app is smaller: each part is downloaded when opened | It needs internet to open a mini app for the first time |

## Why you cannot do this with Metro

Metro, the default bundler of React Native and Expo, puts **all** the app's JS into a single bundle. Even with `expo-updates`, an update replaces that whole bundle.

For a super app, the bundler needs two things Metro does not do:

1. **Load, at runtime, code that came from another build.** The mini app is compiled at another moment, sometimes in another repository.
2. **Share libs between those builds.** The mini app cannot bring its own copy of React or Redux; it must use the host's.

**Re.Pack** replaces Metro. It uses **Rspack**, a webpack-compatible bundler, and brings **Module Federation**, which does exactly those two things.

| | Metro | Re.Pack |
|---|---|---|
| Config file | `metro.config.js` | `rspack.config.mjs` |
| Dev command | `npx react-native start` | The same, after enabling Re.Pack in `react-native.config.js` |
| Build output | One bundle with all the JS | The host bundle + one bundle per mini app |
| Update without the store | Replaces the whole bundle (`expo-updates`) | Each mini app is replaced on its own, in the CDN |

## Module Federation in 2 minutes

Module Federation was born on the web, in webpack 5. The idea: **one build loads code from another build at runtime, and both share their dependencies**. Re.Pack brought it to React Native.

| Term | What it is, in this guide |
|---|---|
| **Host** | The native app installed from the store. It loads first and calls the mini apps. |
| **Remote** | A build that can be loaded by another one. Here, each mini app is a remote. |
| **Container** | The package a remote's build produces: its entry point and its JS chunks. |
| **`exposes`** | What the mini app lets the host import. E.g. `'./App'` points to its main screen. |
| **`mf-manifest.json`** | The container's "index": it tells the host which files to download. It is what the remote URL points to. |
| **`shared`** | The list of libs host and mini apps share, instead of each having its own. |
| **`singleton`** | The rule that only **one** copy of that lib can run. Required for React, Redux and the SDK. |
| **`eager`** | The lib is already in the initial bundle. Only the host uses it (`true`); mini apps use the host's. |
| **Shared scope** | The "stock" of shared libs the host registers and the mini apps look up. |
| **`import('cards/App')`** | How the host opens a module from a mini app: a regular dynamic import, which Module Federation intercepts to download the mini app. |
| **`requiredVersion`** | The version of a lib the mini app expects to find in the host ([chapter 5](05-versions.md)). |
| **`runtimeVersion`** | A project number that says which mini apps match which APK ([chapter 5](05-versions.md)). It is not from Module Federation; it is a convention of this guide. |

## If you come from Expo

- **Expo Go will not work.** It only has the native modules that ship with it and uses the Expo CLI bundler; here the bundler is Re.Pack. The app must be its own native project, with `android/` and `ios/` folders (bare, or Expo after prebuild). The Re.Pack docs have no guide for Expo Go, dev client or prebuild. What they cover is using **Expo Modules** in a Re.Pack project, with the `@callstack/repack-plugin-expo-modules` plugin.
- **You already know `runtimeVersion`.** In `expo-updates`, it says "this JS bundle only works for binaries with this runtime". Here it is the same idea. The difference is that, instead of one whole bundle, each mini app has its own, and all of them live in that `runtimeVersion`'s folder in the CDN.
- **A native module still requires a new build.** Same as Expo: no mini app can add native code. Everything native lives in the host.

## The path, from tapping the icon to the mini app on screen

```
APK (host)                                  CDN
──────────                                  ───
1. the app opens
2. runs the host bundle:
   React, Redux, SDK, navigation (eager)
3. creates the store and the <Provider>
4. the user taps the "Cards" tab
5. import('cards/App') ──────────────────►  live/2/cards/android/mf-manifest.json
                       ◄──────────────────  cards mini app bundle
6. the mini app asks for react, react-redux, SDK
   → gets the host's copies (singleton)
7. the cards slice is injected into the store
8. the cards screen renders inside the host
   and reads the same store
```

Each step has a chapter:

- Steps 1 to 3 and 5: who the host, mini app and SDK are, and how the host loads the mini app ([chapter 1](01-architecture.md)).
- Step 6: shared libs and singletons ([chapter 2](02-singletons.md)).
- Steps 3, 7 and 8: the single store and injected slices ([chapter 3](03-store-rtk-duck.md)).
- After the screen opens, fetching data from the API ([chapter 4](04-thunks-api.md)).
- The `live/2/` folder and why it matters ([chapter 5](05-versions.md)).
