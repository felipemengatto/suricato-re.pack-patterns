# Padrões Re.Pack: host, mini apps e estado singleton

Guia prático para dividir um super app React Native (Re.Pack 5 + Module Federation v2) em **host**, **mini apps** e **SDK compartilhado**, com **uma única store Redux** (Redux Toolkit + thunks + duck pattern) compartilhada com segurança.

## Por que este guia existe

- A doc do Re.Pack explica Module Federation, mas não diz **onde cada código deve morar**.
- A doc do Module Federation explica `singleton` e `eager`, mas não fala de **estado compartilhado**.
- A doc do Redux explica a store, mas assume **um único bundle**.

Juntar os três sem quebrar nada é o que este guia mostra, com código.

## Capítulos

Nunca usou Re.Pack nem montou um super app? Comece pelo capítulo 0.

0. [Conceitos: antes de começar](00-conceitos.md)
1. [Arquitetura: host, mini apps e SDK](01-arquitetura.md)
2. [Dependências compartilhadas e singletons](02-singletons.md)
3. [Uma store: Redux Toolkit + duck pattern](03-store-rtk-duck.md)
4. [Thunks e chamadas de API](04-thunks-api.md)
5. [Versões: runtimeVersion e requiredVersion](05-versoes.md)
6. [Mini apps em repositórios separados](06-repos-separados.md)
7. [TypeScript com aliases (`@/`)](07-typescript-aliases.md)
8. [Regras e checklist](08-regras-checklist.md)

## Resumo em 5 linhas

1. O **host** é o único app nativo. Ele cria a store e o `<Provider>`.
2. O **SDK** é um pacote do monorepo com o código da store, tipos e helpers. É `singleton` no Module Federation.
3. Cada **mini app** só importa do SDK. Nunca do host, nunca de outro mini app.
4. Cada mini app **injeta o próprio slice** na store quando carrega (`combineSlices().inject`).
5. Toda chamada de API fica em um **thunk dentro do duck** do dono daquela feature.
