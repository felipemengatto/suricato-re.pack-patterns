# 8. Rules and checklist

## Rules

1. Only the host has native code, creates the store and renders the `<Provider>`.
2. A mini app imports only from the SDK.
3. Every lib used by the host and a mini app is in the singleton list, with subpaths.
4. Host `eager: true`, mini app `eager: false`, `requiredVersion` = installed version.
5. The SDK exports factories (`createAppStore`, `createApi`), not instances.
6. Mini app state enters through `slice.injectInto(rootReducer)`, with a prefixed name.
7. API only in a thunk, inside the owner's duck.
8. A derived selector uses `createSelector`.
9. If the SDK API, native code or the root store shape changed → bump the `runtimeVersion`.
10. Load mini apps with `lazy(() => import('cards/App'))` + `Suspense` + `ErrorBoundary` in the host, so a network failure does not take the app down.

## Checklist before merge

- [ ] Does any mini app import point to the host or another mini app?
- [ ] Did a new lib used in more than one package go into `shared-deps.json`?
- [ ] Does the new lib have native code? Then it went into the host and the `runtimeVersion` was bumped.
- [ ] Did the version of any lib in `shared-deps.json` change? Then the `runtimeVersion` was bumped.
- [ ] Does the new slice have a prefixed name and is it injected, not added in the host?
- [ ] Does any component call `fetch`?
- [ ] Does any selector create a new array/object without `createSelector`?
- [ ] Does any component read `state.<slice>` directly, instead of using the duck's selector?
- [ ] Is global data loaded by the host and only read by the mini apps?
- [ ] Does any SDK file use `@/` instead of a relative import?
- [ ] Does any alias point to another package's folder?
- [ ] (Separate repos) Does the mini app use the exact version of the SDK and of its `peerDependencies`?

## Common errors and cause

| Symptom | Likely cause |
|---|---|
| `could not find react-redux context value` | `react-redux` is not a singleton, or the mini app created its own `<Provider>` |
| `Invalid hook call` | two copies of `react` |
| Mini app state disappears on reopen | slice injected with the same name by another mini app |
| Works in dev, breaks in production | `requiredVersion` not set (nobody warns that the version diverged) |
| Installed app breaks after a mini app deploy | SDK API changed without bumping `runtimeVersion` |
| Mini app tab falls into the `ErrorBoundary` only on the Android emulator, in dev | Missing `adb reverse tcp:<port> tcp:<port>` for the mini app port |
