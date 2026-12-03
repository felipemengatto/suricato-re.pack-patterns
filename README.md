![React Native Super App Patterns: Re.Pack, Module Federation and Redux Toolkit](assets/social-preview.png)

# React Native Super App Patterns

Patterns for splitting a React Native super app (Re.Pack + Module Federation v2) into **host**, **mini apps** and a **shared SDK**, with **one singleton Redux store** (Redux Toolkit + thunks + duck pattern) shared safely across all of them.

The official docs of Re.Pack, Module Federation and Redux explain each tool on its own. What they leave in limbo is how to put them together: where code lives, who owns the store, how a mini app adds its own state without importing the host, and what breaks when a singleton is duplicated. This repo fills that gap.

> **A note before you dive in**
>
> This guide reflects my own opinion and the way I see this architecture. It is not the one right way, and it does not claim other approaches are wrong. It is simply a combination of several well-known patterns, brought together in one place and explained end to end.
>
> If you see things differently, spot a mistake or know a better way, I would love to hear it. Contributions and improvements are always welcome: open an issue or send a pull request.

## Languages

| | |
|---|---|
| 🇧🇷 Português | [docs/pt-BR](docs/pt-BR/README.md) |
| 🇺🇸 English | [docs/en](docs/en/README.md) |
| 🇪🇸 Español | [docs/es](docs/es/README.md) |

## Chapters (same in every language)

0. Concepts: before you start
1. Architecture: host, mini apps and SDK
2. Shared dependencies and singletons
3. One store: Redux Toolkit + duck pattern
4. Thunks and API calls
5. Versions: runtimeVersion and requiredVersion
6. Mini apps in separate repositories
7. TypeScript with aliases (`@/`)
8. Rules and checklist

## License

MIT
