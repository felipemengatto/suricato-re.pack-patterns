# Re.Pack patterns: host, mini apps and singleton state

A practical guide to split a React Native super app (Re.Pack 5 + Module Federation v2) into a **host**, **mini apps** and a **shared SDK**, with **one single Redux store** (Redux Toolkit + thunks + duck pattern) shared safely.

## Why this guide exists

- The Re.Pack docs explain Module Federation, but do not say **where each piece of code should live**.
- The Module Federation docs explain `singleton` and `eager`, but say nothing about **shared state**.
- The Redux docs explain the store, but assume **a single bundle**.

Putting the three together without breaking anything is what this guide shows, with code.

## Chapters

Never used Re.Pack or built a super app? Start with chapter 0.

0. [Concepts: before you start](00-concepts.md)
1. [Architecture: host, mini apps and SDK](01-architecture.md)
2. [Shared dependencies and singletons](02-singletons.md)
3. [One store: Redux Toolkit + duck pattern](03-store-rtk-duck.md)
4. [Thunks and API calls](04-thunks-api.md)
5. [Versions: runtimeVersion and requiredVersion](05-versions.md)
6. [Mini apps in separate repositories](06-separate-repos.md)
7. [TypeScript with aliases (`@/`)](07-typescript-aliases.md)
8. [Rules and checklist](08-rules-checklist.md)

## Summary in 5 lines

1. The **host** is the only native app. It creates the store and the `<Provider>`.
2. The **SDK** is a monorepo package with the store code, types and helpers. It is a `singleton` in Module Federation.
3. Each **mini app** only imports from the SDK. Never from the host, never from another mini app.
4. Each mini app **injects its own slice** into the store when it loads (`combineSlices().inject`).
5. Every API call lives in a **thunk inside the duck** of the owner of that feature.
