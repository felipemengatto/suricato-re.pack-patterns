# 5. Versões: `runtimeVersion` e `requiredVersion`

Os dois nomes parecem a mesma coisa, mas cuidam de problemas diferentes. Este capítulo explica cada um, mostra como eles trabalham juntos e diz o que quebra quando algo sai do lugar.

## Os dois em uma frase

- **`runtimeVersion`**: um número que **vocês** inventam e controlam. Ele diz "este APK e estes mini apps foram feitos um para o outro" e decide **de qual pasta** do CDN o APK baixa os mini apps.
- **`requiredVersion`**: uma opção do **Module Federation**, uma por lib. Ela diz "este mini app foi feito com o `react-redux` 9.1.2" e **confere**, na hora de carregar, se a cópia do host é essa.

Uma comparação: pense no APK como um videogame e nos mini apps como jogos.

- O `runtimeVersion` é a **geração do console**. A loja só mostra para o console da geração 1 os jogos feitos para a geração 1.
- O `requiredVersion` é o **aviso na caixa do jogo**: "requer o sistema 9.1.2". Se o console tem outro, aparece o aviso. O jogo tenta rodar mesmo assim.

## Lado a lado

| | `runtimeVersion` | `requiredVersion` |
|---|---|---|
| O que é | Um número do projeto | Uma opção do `shared` no Module Federation |
| Onde fica | `package.json` do SDK (`"runtimeVersion": 2`) | Config do rspack, gerada por `getSharedDependencies` |
| Cobre | O app inteiro: APK + todos os mini apps | Uma lib por vez |
| Quando age | **Antes** do download: escolhe a pasta | **Depois** do download: ao carregar o mini app |
| Quem confere | O host, ao montar a URL (`getRemotes`) | O runtime do Module Federation |
| Se der errado | O APK baixa um mini app incompatível | Aviso no console (ou erro, com `strictVersion`) |
| Quem muda | Vocês, na mão | Ninguém: acompanha a versão instalada |

## Por que precisa dos dois

- O `runtimeVersion` **previne**: o APK antigo nunca recebe um mini app feito para o APK novo.
- O `requiredVersion` **detecta**: se alguém esqueceu de subir o `runtimeVersion`, aparece um aviso apontando a lib exata.

Só com o `runtimeVersion`, um esquecimento passa calado. Só com o `requiredVersion`, o APK antigo baixa o mini app novo, recebe o aviso e quebra do mesmo jeito: o aviso não faz o APK buscar outra versão. Também não cobre mudança de módulo nativo nem da forma da store.

## Uma coisa que confunde: o SDK que roda é o do APK

O SDK está na lista de singletons, e o host carrega primeiro (`eager`). Então o código do SDK que o mini app usa é o que está **dentro do APK instalado**, e não o que estava no monorepo quando o mini app foi compilado.

Exemplo: você adiciona `selectCustomerTier` no SDK e usa no mini app `cards`. Para o APK antigo, `selectCustomerTier` não existe, porque o SDK dele é o antigo. É por isso que mudar a API do SDK pede um `runtimeVersion` novo.

## `requiredVersion` em detalhe

### Duas perguntas que cada pacote responde

- **`version`**: "qual versão eu tenho?"
- **`requiredVersion`**: "qual versão eu aceito usar?"

Como as libs da lista são singleton, só **uma cópia** roda no app: a do host. O `requiredVersion` do mini app confere se essa cópia é a que ele esperava.

### Lembrete rápido de versão

`9.2.1` = `MAJOR.MINOR.PATCH`

- **PATCH** (`9.2.0` → `9.2.1`): só correção de bug. Nada some, nada novo.
- **MINOR** (`9.1.0` → `9.2.0`): coisa nova adicionada. O que já existia continua.
- **MAJOR** (`9.x` → `10.0.0`): pode remover ou mudar coisas. Quebra código antigo.

### O que quebra e o que não quebra

Imagine o APK instalado com `react-redux` **9.1.2**. Um mini app é baixado:

| Mini app compilado com | O que o Module Federation faz | Quebra? |
|---|---|---|
| `9.1.2` | Nada, é igual. | Não |
| `9.1.3` (patch) | Aviso no console. Usa a `9.1.2` do host. | Não, na prática |
| `9.2.0` (minor), sem usar nada novo | Aviso no console. Usa a `9.1.2`. | Não |
| `9.2.0` (minor), usando um hook novo | Aviso no console. Usa a `9.1.2`, que não tem o hook. | **Sim**: `undefined is not a function` quando a tela abre |
| `10.0.0` (major) | Aviso no console. Usa a `9.1.2`. | **Provável**: APIs mudaram |
| Qualquer versão, sem `requiredVersion` | Nada. Nem aviso. | Igual às linhas acima, só que **sem pista nenhuma** |
| `date-fns` 3 no host e 4 no mini app (fora da lista de singletons) | Cada um usa a própria cópia. | Não (só o bundle fica maior) |

O Module Federation **não impede** o mini app de rodar com a versão errada. Ele só avisa. Quem quebra é o código, quando chama algo que não existe na cópia do host. Por isso o aviso importa: é a única pista antes do crash.

### Por que definir o `requiredVersion` na mão

Se você não define, o bundler tenta ler a versão no `package.json` do próprio mini app. Em monorepo isso falha com frequência: a lib chega pelo SDK e não está listada ali. Aí ele não tem com o que comparar, e a versão divergente passa calada até quebrar no celular do usuário.

O Re.Pack tem um detalhe a mais: nas entradas de `react` e `react-native` que o `ModuleFederationPluginV2` cria sozinho, o `requiredVersion` é `'*'`, e a própria doc dele recomenda fixar a versão que o host traz. Quando você define o `shared`, essas entradas padrão são substituídas. Por isso `react` e `react-native` precisam estar na sua lista.

O `getSharedDependencies` ([capítulo 2](02-singletons.md)) resolve isso lendo a versão **instalada** de cada lib e usando como `requiredVersion`. Ela é exata (`9.1.2`, não `^9.1.2`) de propósito: qualquer diferença gera aviso, até de patch. Dentro de um mesmo `runtimeVersion`, host e mini apps deveriam ter exatamente as mesmas versões, então qualquer aviso é sinal de que algo saiu do lugar.

### Quer que falhe alto em vez de avisar?

Com `strictVersion: true`, a versão fora da faixa vira **erro** ao carregar o mini app, em vez de aviso. O `ErrorBoundary` do host mostra a tela de erro e o resto do app segue funcionando. É uma falha clara e imediata, no lugar de um crash aleatório numa tela qualquer. Uma opção é ligar só nos builds de staging.

## `runtimeVersion` em detalhe

### Quando subir

| Mudança | Sobe? | Por quê |
|---|---|---|
| Bug fix dentro do mini app | Não | O APK não muda |
| Tela nova no mini app, usando só o que o SDK já tem | Não | O APK já tem tudo que ela usa |
| Slice novo injetado pelo mini app | Não | Mora no mini app (`injectInto`) |
| Lib JS nova usada só por um mini app (fora da lista) | Não | Vai dentro do bundle do mini app |
| Ação, seletor, componente ou tipo novo no SDK | **Sim** | O APK antigo tem o SDK antigo |
| Remover ou renomear algo do SDK | **Sim** | Mini apps antigos ainda usam |
| Mudar a forma da store raiz (slice global) | **Sim** | O estado do APK antigo tem outra forma |
| Qualquer versão de lib do `shared-deps.json` (até patch) | **Sim** | O APK tem a versão antiga |
| Lib nova usada por host e mini app (entra na lista) | **Sim** | O APK antigo não tem a lib |
| Lib com código nativo | **Sim**, e APK novo na loja | Nativo só entra compilando o host |

Na dúvida, suba. Subir custa um upload numa pasta nova. Esquecer custa crash no celular do usuário.

### Por que um número separado, e não a versão do app (`1.4.2`)?

A versão do app muda a cada release na loja, mesmo quando nada no contrato mudou: um ícone novo, um texto. Se a pasta fosse a versão do app, todo release obrigaria a recompilar e reenviar todos os mini apps para uma pasta nova. O `runtimeVersion` só muda quando o contrato muda, então vários releases do app (`1.4.2`, `1.4.3`, `1.5.0`) podem ler a mesma pasta `live/2/`.

### Como ele chega no APK e no CI

O número mora num lugar só, o `package.json` do SDK:

```json
{
  "name": "@my-org/sdk",
  "runtimeVersion": 2
}
```

- **Host:** o `getRemotes` ([capítulo 1](01-arquitetura.md#como-o-host-chega-na-pasta-certa)) lê esse número no build. Ele fica gravado no APK.
- **Mini app:** o CI lê o mesmo número para saber para onde enviar o build:

```bash
RUNTIME_VERSION=$(node -p "require('./packages/sdk/package.json').runtimeVersion")
aws s3 sync <pasta do build>/android "s3://my-bucket/live/$RUNTIME_VERSION/cards/android/"
```

## Uma história do começo ao fim

1. **Janeiro.** APK 1.0 na loja, com `runtimeVersion` 1 e `react-redux` 9.1.2. Os mini apps estão em `live/1/`.
2. **Fevereiro.** Bug fix no `cards`. O build vai para `live/1/cards/`. Todos os APKs 1.0 baixam a correção. O `requiredVersion` (9.1.2) bate com o host (9.1.2): nenhum aviso.
3. **Março.** O time atualiza o `react-redux` para 9.2.0 para usar um hook novo. É uma lib da lista, então o `runtimeVersion` vai para 2. Eles:
   1. compilam os mini apps e enviam para `live/2/`;
   2. criam a tag `runtime-2` no git;
   3. só então liberam o APK 2.0 na loja.
4. **Depois disso.** Quem ainda tem o APK 1.0 continua lendo `live/1/`, sem o hook novo, e nada quebra. Quem atualiza para o 2.0 passa a ler `live/2/`.
5. **Bug no `cards` para quem tem o APK 1.0.** A correção sai de um branch criado a partir da tag `runtime-1` (código com `react-redux` 9.1.2) e vai para `live/1/cards/`.

E se no passo 3 alguém **esquecesse** de subir o número? O mini app com 9.2.0 iria para `live/1/`. O APK 1.0 baixaria, o Module Federation mostraria um aviso parecido com `Unsatisfied version 9.1.2 ... required 9.2.0`, e a tela quebraria ao chamar o hook novo. O aviso no console é a pista para achar o erro rápido.

## Como manter tudo sincronizado

Os passos abaixo são para monorepo. Com mini apps em repositórios separados, veja o [capítulo 6](06-repos-separados.md).

**1. Uma versão por lib no monorepo inteiro.** Com pnpm, use o `catalog`: a versão é escrita uma vez e todos os pacotes apontam para ela.

`pnpm-workspace.yaml`:

```yaml
packages:
  - packages/*

catalog:
  react: 19.1.0
  react-native: 0.80.0
  react-redux: 9.2.0
  '@reduxjs/toolkit': 2.8.2
```

`packages/mini-app-cards/package.json` (e os do host e do SDK):

```json
{
  "dependencies": {
    "@my-org/sdk": "workspace:*",
    "react": "catalog:",
    "react-redux": "catalog:"
  }
}
```

**2. Nunca digite a versão no config do rspack.** O `getSharedDependencies` lê do `node_modules`, então o que está instalado é o que vai para o `requiredVersion`.

**3. Barre no CI quem fugir do catálogo.**

`scripts/check-shared-versions.mjs`:

```js
import { readdirSync, readFileSync } from 'node:fs'
import sharedDeps from '../packages/sdk/shared-deps.json' with { type: 'json' }

const errors = []

for (const dir of readdirSync('packages')) {
  const pkg = JSON.parse(readFileSync(`packages/${dir}/package.json`, 'utf8'))
  const deps = { ...pkg.dependencies, ...pkg.peerDependencies }

  for (const name of sharedDeps) {
    const range = deps[name]

    if (range && range !== 'catalog:' && !range.startsWith('workspace:')) {
      errors.push(`${dir}: ${name}@${range} (use "catalog:")`)
    }
  }
}

if (errors.length > 0) {
  console.error(errors.join('\n'))
  process.exit(1)
}
```

**4. Mexeu no catálogo ou na API do SDK? Suba o `runtimeVersion`** no mesmo PR (veja a tabela [Quando subir](#quando-subir)).

## Dicas

- **Uma tag git por `runtimeVersion`** (`runtime-1`, `runtime-2`). É de lá que saem as correções para APKs antigos.
- **Guarde os builds anteriores** (artefatos do CI). Se um deploy quebrar, voltar é reenviar o build anterior para a mesma pasta.
- **Mostre o `runtimeVersion` numa tela "Sobre" do app.** Ajuda o suporte a saber qual pasta aquele usuário lê.
- **Pasta antiga só sai quando ninguém mais usa.** Quando o console da loja mostrar que quase ninguém tem mais APKs daquele `runtimeVersion`, a pasta `live/<antiga>/` pode ser apagada.
