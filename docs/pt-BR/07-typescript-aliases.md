# 7. TypeScript com aliases (`@/`)

Alias é um atalho de import: em vez de `../../../store/hooks`, você escreve `@/store/hooks`. Dá para usar no host e nos mini apps, cada um com a própria configuração. O SDK tem uma regra diferente, explicada abaixo.

## Resumo

| Pacote | Pode usar `@/`? | `@/` aponta para | Por quê |
|---|---|---|---|
| `host` | Sim | `packages/host/src` | Ninguém importa código do host |
| `mini-app-*` | Sim | `packages/mini-app-x/src` | Cada mini app é um build separado, e ninguém importa código dele |
| `sdk` | **Não**, no monorepo | — | O código do SDK é compilado **dentro** do build do host e de cada mini app. Lá, `@/` aponta para a pasta deles |

Host e mini apps podem usar o **mesmo** `@/` sem conflito: cada build lê só a própria configuração.

## Um alias, três configurações

Três ferramentas diferentes leem os seus imports, e cada uma precisa conhecer o alias:

| Ferramenta | Onde configurar | Se faltar |
|---|---|---|
| TypeScript (editor e `tsc`) | `paths` no `tsconfig.json` | O build funciona, mas o editor fica vermelho |
| Re.Pack (Rspack, no build) | `resolve.alias` no `rspack.config.mjs` | O editor fica feliz, mas o build quebra com `Module not found` |
| Jest (testes) | `moduleNameMapper` no `jest.config.js` | O app funciona, mas os testes quebram |

Vem do Metro ou do Expo? Lá o alias costuma ir no `babel-plugin-module-resolver`. Com o Re.Pack não precisa: quem encontra o arquivo é o Rspack, pelo `resolve.alias`.

## Host

`packages/host/tsconfig.json` (mantenha o `extends` que o template do React Native já traz):

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

`packages/host/rspack.config.mjs` (só o trecho do `resolve`):

```js
import path from 'node:path'
import { fileURLToPath } from 'node:url'
import * as Repack from '@callstack/repack'

const dirname = path.dirname(fileURLToPath(import.meta.url))

// dentro de Repack.defineRspackConfig({ ... }):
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

No código do host:

```ts
import { CardsTab } from '@/remotes/CardsTab'
import { HomeScreen } from '@/screens/HomeScreen'
```

O alias `@` só pega imports que começam com `@/`. Pacotes com escopo, como `@my-org/sdk` ou `@reduxjs/toolkit`, não são afetados.

## Mini app

É a mesma configuração do host, apontando para a pasta do próprio mini app.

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

`packages/mini-app-cards/rspack.config.mjs` (só o trecho do `resolve`):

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

No código do mini app:

```ts
import { loadCards, selectCards } from '@/ducks/cards'
```

Num repositório separado ([capítulo 6](06-repos-separados.md)), a configuração é a mesma.

## SDK: por que não usar `@/`

No monorepo, o host e os mini apps importam o SDK direto da pasta dele, como código-fonte. Então os arquivos do SDK são compilados **pelo build de quem importa**, com o alias de quem importa.

Veja o que acontece se o SDK usar `@/`:

```ts
// packages/sdk/src/store/createAppStore.ts
import { rootReducer } from '@/store/rootReducer' // ❌
```

1. O host compila o app. O Rspack do host chega nesse arquivo do SDK.
2. Para o Rspack do host, `@/` é `packages/host/src`.
3. Ele procura `packages/host/src/store/rootReducer`. Se não existir, o build quebra. Se existir um arquivo com esse nome no host, ele usa **o arquivo errado**, sem avisar.

O TypeScript do host faz a mesma confusão quando confere os tipos dos arquivos do SDK.

**A regra:** dentro do SDK, use imports relativos. Quem usa o SDK sempre importa pelo nome do pacote (`@my-org/sdk`), nunca pela pasta.

```ts
// packages/sdk/src/store/createAppStore.ts
import { rootReducer } from './rootReducer' // ✅
```

Mantenha as pastas do SDK rasas (`store/`, `ducks/`, `api/`), e os caminhos relativos ficam curtos.

Dá para contornar com alias por pasta no Rspack e project references no TypeScript. Mas isso é configuração extra em **cada** consumidor, para cada alias do SDK. Relativo é mais simples.

### Exceção: SDK compilado antes de publicar

Com mini apps em repositórios separados ([capítulo 6](06-repos-separados.md)), o SDK é compilado para `dist/` antes de ser publicado. Aí ele pode usar `@/` internamente, desde que o build reescreva os aliases para caminhos relativos. O `tsc-alias` faz isso depois do `tsc`:

`super-app/packages/sdk/package.json`:

```json
{
  "scripts": {
    "build": "tsc -p tsconfig.build.json && tsc-alias -p tsconfig.build.json"
  }
}
```

Quem instala o SDK recebe JavaScript e `.d.ts` com caminhos relativos, e o alias não vaza.

## Prefere `@/src/store`?

O guia usa `@/store` porque é mais curto. Se preferir que o caminho comece pela raiz do pacote (`@/src/store`), aponte o alias para a raiz em vez de `src`:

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

E no Jest: `'^@/(.*)$': '<rootDir>/$1'`.

## Regras

- O mesmo `@/` no host e em cada mini app é seguro: cada build lê só a própria configuração.
- Nunca crie alias para a pasta de **outro** pacote (ex.: `@investments/*` → `../mini-app-investments/src/*`). Isso fura a regra de importação do [capítulo 1](01-arquitetura.md): mini app não importa do host nem de outro mini app.
- No SDK, só imports relativos (a não ser que ele seja compilado com `tsc-alias` antes de publicar).
- Alias novo entra nos três lugares: `tsconfig.json`, `rspack.config.mjs` e `jest.config.js`.
