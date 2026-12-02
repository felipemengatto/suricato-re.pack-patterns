# 6. Mini apps em repositórios separados

O resto deste guia usa um monorepo, mas o Module Federation não exige isso. O host só precisa de uma URL para baixar o mini app no CDN. Se o build veio de um monorepo ou de outro repositório, tanto faz.

O que muda é tudo o que o monorepo resolvia sozinho: o SDK via `workspace:*`, uma versão por lib no `catalog` e mudanças no SDK e no mini app no mesmo PR. Este capítulo mostra o substituto de cada um.

## Quando vale a pena

| Separe quando | Fique no monorepo quando |
|---|---|
| Cada mini app é de um time diferente | O mesmo time mexe em tudo |
| Cada time tem o próprio ritmo de release | Mudanças no SDK e nos mini apps costumam sair juntas |
| Os times precisam de permissões separadas no git | Todo mundo pode ver e mexer em tudo |

Separar troca conveniência por independência. Com repos separados, **divergência de versão** vira o risco número 1, e o [capítulo 5](05-versoes.md) fica ainda mais importante.

## O layout recomendado

O meio-termo mais comum: **host e SDK no mesmo repo**, e cada mini app no seu.

```
super-app/                 # repo do contrato: host + SDK
  packages/
    host/                  # usa o SDK via workspace:*
    sdk/                   # publicado como @my-org/sdk

mini-app-news/             # repo do time de notícias
  src/
  rspack.config.mjs
  package.json             # depende de @my-org/sdk 2.3.1

mini-app-profile/          # repo do time de perfil
  ...
```

Por que host e SDK juntos? Porque eles **são** o contrato. O SDK que roda no celular é o que está dentro do APK ([capítulo 5](05-versoes.md)), então os dois precisam mudar no mesmo commit.

## O SDK vira um pacote publicado

No monorepo, o mini app importava o SDK direto da pasta vizinha. Agora ele instala do npm, de um registry privado (GitHub Packages, npm org, Verdaccio).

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

O que cada parte faz:

- **`exports`**: o mini app importa o código (`@my-org/sdk`), o helper do rspack (`@my-org/sdk/rspack`) e lê o `package.json` (para o `runtimeVersion`).
- **`types`**: os tipos vão junto. O `declare module '@my-org/sdk'` que o mini app usa para registrar o slice ([capítulo 3](03-store-rtk-duck.md)) funciona igual.
- **`peerDependencies` com versão exata**: é a lista de singletons, com a versão que está no APK. Isso é o que substitui o `catalog`.

## A lista de singletons vem do SDK

No monorepo, o `shared-deps.json` tinha só os nomes, e a versão vinha do `node_modules`. Em repos separados, cada repo tem o próprio `node_modules`, então a versão precisa vir de um lugar que todos leem: as `peerDependencies` do SDK publicado.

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

Agora há uma fonte só: a lib que é peer do SDK é singleton, com a versão que o SDK declara. O host e todos os mini apps chamam essa mesma função. Subcaminhos (`react-redux/alternate-renderers`, por exemplo) continuam precisando entrar na lista à parte, como no [capítulo 2](02-singletons.md).

## A versão do SDK e o `runtimeVersion`

Regra simples: **o major do SDK é o `runtimeVersion`**.

| Mudança no SDK | Versão nova | `runtimeVersion` |
|---|---|---|
| Correção interna, sem mudar o que ele exporta | `2.3.1` → `2.3.2` (patch) | Continua 2 |
| Qualquer coisa da tabela [Quando subir](05-versoes.md) do capítulo 5: export novo, removido ou renomeado, lib da lista, store raiz | `2.3.2` → `3.0.0` (major) | Vai para 3 |

Repare que até um **export novo** é major aqui, e não minor como no semver comum. O motivo é o do capítulo 5: o APK antigo tem o SDK antigo, sem o export novo. Na prática, o SDK só usa major e patch.

Para ninguém esquecer, o CI do repo do SDK confere:

`super-app/packages/sdk/scripts/check-runtime-version.mjs`:

```js
import sdkPackage from '../package.json' with { type: 'json' }

const major = Number(sdkPackage.version.split('.')[0])

if (major !== sdkPackage.runtimeVersion) {
  console.error(`SDK ${sdkPackage.version} tem major ${major}, mas runtimeVersion ${sdkPackage.runtimeVersion}`)
  process.exit(1)
}
```

E o host? Ele usa o SDK via `workspace:*`, então todo APK sai de um commit em que o SDK também foi publicado. Crie a tag `sdk@2.3.1` nesse commit: assim dá para saber qual SDK está dentro de cada APK.

## O mini app no repo dele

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

- O SDK com **versão exata**, sem `^`. O mini app escolhe para qual SDK (e, portanto, para qual `runtimeVersion`) ele é feito.
- As libs da lista com **as mesmas versões** das `peerDependencies` do SDK.

`mini-app-news/.npmrc`:

```
@my-org:registry=https://npm.pkg.github.com
strict-peer-dependencies=true
```

Com `strict-peer-dependencies`, o `pnpm install` **falha** se alguém instalar uma versão diferente da que o SDK pede. O erro aparece no computador do dev, e não no celular do usuário.

`mini-app-news/rspack.config.mjs` (o trecho do Module Federation):

```js
import { getSharedDependencies } from '@my-org/sdk/rspack'

new Repack.plugins.ModuleFederationPluginV2({
  exposes: { './App': './src/App' },
  name: 'news',
  shared: getSharedDependencies({ eager: false })
})
```

## O CI do mini app

O `runtimeVersion` vem do SDK instalado, então o mini app sempre sobe para a pasta certa:

```bash
pnpm install --frozen-lockfile
RUNTIME_VERSION=$(node -p "require('@my-org/sdk/package.json').runtimeVersion")
pnpm build:android
aws s3 sync <pasta do build>/android "s3://my-bucket/live/$RUNTIME_VERSION/news/android/"
```

Um bônus de repos separados: cada repo só precisa de permissão de escrita na **própria pasta** do CDN (`live/*/news/`). O time de notícias não consegue sobrescrever o mini app de perfil nem por engano.

## Atualizando o SDK nos mini apps

O que no monorepo era um PR vira uma sequência:

1. **Repo do SDK:** a mudança sai como `3.0.0` (`runtimeVersion` 3) e é publicada. O host do mesmo commit gera o APK 3, que **ainda não** vai para a loja.
2. **Cada repo de mini app:** atualiza `@my-org/sdk` para `3.0.0` e as libs da lista para as versões novas, compila e publica em `live/3/`.
3. **Repo do host:** com todos os mini apps em `live/3/`, o APK 3 vai para a loja.

Para não depender de alguém lembrar, ligue o Renovate ou o Dependabot nos repos dos mini apps. Eles abrem o PR de atualização sozinhos quando sai um SDK novo.

E as correções para quem ainda tem o APK 2? Cada repo de mini app mantém um branch `runtime-2`, com `@my-org/sdk` em `2.x`. A correção sai dali e vai para `live/2/`.

## Desenvolvimento local

**Rodando o mini app dentro do host.** O dev do mini app precisa de um host rodando no simulador. Duas peças ajudam:

- O time do host publica no CI o **APK de debug** do host. Assim ninguém precisa compilar o nativo.
- O dev do mini app clona o repo do host só para subir o **dev server JS** dele, com a variável `LOCAL_REMOTES` dizendo quais mini apps buscar no `localhost`. Os outros continuam vindo do CDN.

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

Com `LOCAL_REMOTES=news pnpm start` no host, o app carrega o `news` do dev server do repo de notícias (porta 9000), e o `profile` da pasta publicada no CDN.

**Testando um SDK que ainda não saiu.** Publique uma versão de teste (`3.0.0-beta.1`, com a tag `next`) e instale no mini app. É mais previsível que `pnpm link`, que costuma duplicar o `react` no `node_modules`.

## Resumo: monorepo x repos separados

| | Monorepo | Repos separados |
|---|---|---|
| Como o mini app recebe o SDK | `workspace:*` | Pacote npm com versão exata |
| Fonte das versões das libs | `catalog` do pnpm | `peerDependencies` do SDK |
| De onde vem o `requiredVersion` | `node_modules` + `shared-deps.json` | `peerDependencies` do SDK publicado |
| O que barra versão errada | Script de CI do catálogo | `strict-peer-dependencies` no install |
| Mudar SDK e mini app | Um PR | Publicar o SDK, depois um PR por mini app |
| `runtimeVersion` | Campo no `package.json` do SDK | O mesmo campo, igual ao major do SDK |
| Permissão no CDN | Um CI sobe tudo | Cada repo sobe só a própria pasta |
