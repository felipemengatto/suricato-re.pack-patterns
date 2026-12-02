# 1. Arquitetura: host, mini apps e SDK

## Os três papéis

| Pacote | O que é | Pode importar de |
|---|---|---|
| `host` | O app nativo instalado na loja. Dono de todos os módulos nativos, da navegação raiz, da store e do `<Provider>`. | `sdk` |
| `mini-app-*` | Bundle JS remoto baixado em runtime (container MF). Uma feature/aba. | `sdk` |
| `sdk` | Pacote do monorepo, **não** é um remote. Código compartilhado: store, tipos, tema, componentes, helpers puros. | libs externas |

```
monorepo/
  packages/
    host/                 # app nativo (android/, ios/), rspack.config.mjs
    sdk/                  # store, ducks globais, tipos, tema, componentes
      shared-deps.json
    mini-app-cards/       # container MF "cards"
    mini-app-investments/ # container MF "investments"
    mini-app-insurance/   # container MF "insurance"
```

Prefere cada mini app no próprio repositório git? Dá, e o [capítulo 6](06-repos-separados.md) mostra o que muda.

## A regra de importação

```
mini-app ──► sdk ◄── host
    ✖ mini-app ──► host
    ✖ mini-app ──► outro mini-app
```

**Por que o mini app não importa do host?** Para importar do host, o host teria que se expor como remote dos próprios mini apps. Isso cria uma dependência circular de Module Federation e o mini app deixa de compilar e rodar isolado em dev.

**Por que o mini app não importa de outro mini app?** Porque cada um tem deploy independente. Se o mini app A depende do B, publicar o B pode quebrar o A sem ninguém perceber.

## Onde mora o estado

| Escopo do estado | Onde fica o código | Exemplo |
|---|---|---|
| App inteiro (todos leem) | `sdk/src/ducks/<feature>` | sessão, preferências, idioma |
| Só de um mini app | `mini-app-x/src/ducks/<feature>` | lista de cartões, carteira de investimentos |
| Só do host | `host/src/ducks/<feature>` | onboarding, estado do shell |

> O **código** dos ducks globais mora no SDK, mas a **instância** da store é criada uma vez no host. Como o SDK é singleton, todos os mini apps recebem essa mesma instância.

## O host carrega o mini app

É aqui que as peças se encontram: o mini app expõe uma tela, e o host carrega essa tela como se fosse um componente qualquer.

### O mini app expõe uma tela

No `rspack.config.mjs` do mini app, o `exposes` diz o que o host pode importar (o config completo está no [capítulo 2](02-singletons.md)):

```js
exposes: { './App': './src/App' }
```

O `name` do container, no config do mini app, precisa ser um identificador JavaScript válido: `cards` funciona, `mini-app-cards` dá erro.

`mini-app-cards/src/App.tsx`: a porta de entrada do mini app.

```tsx
import { CardsScreen } from './screens/CardsScreen'

const App = () => <CardsScreen />

export default App
```

### O host carrega com `import()`

`host/src/remotes/CardsTab.tsx`:

```tsx
import { lazy, Suspense } from 'react'
import { ActivityIndicator, Text } from 'react-native'
import { ErrorBoundary } from 'react-error-boundary'

const CardsApp = lazy(() => import('cards/App'))

export const CardsTab = () => {
  return (
    <ErrorBoundary fallback={<Text>Cartões indisponíveis agora.</Text>}>
      <Suspense fallback={<ActivityIndicator />}>
        <CardsApp />
      </Suspense>
    </ErrorBoundary>
  )
}
```

`host/src/remotes/remotes.d.ts`:

```ts
declare module 'cards/App' {
  import type { ComponentType } from 'react'

  const App: ComponentType
  export default App
}
```

Cada peça tem um papel:

- **`import('cards/App')`**: um import dinâmico comum. O Module Federation intercepta, baixa o mini app e devolve o módulo exposto. O nome é `<remote>/<chave do exposes sem o ./>`, e a URL de onde ele baixa vem do `getRemotes` (veja [Como o host chega na pasta certa](#como-o-host-chega-na-pasta-certa)).
- **`lazy`**: só faz o import quando a aba renderiza pela primeira vez. Quem nunca abre a aba nunca baixa o mini app.
- **`Suspense`**: mostra o spinner enquanto o download acontece.
- **`ErrorBoundary`** (do pacote `react-error-boundary`): se não houver internet ou o CDN falhar, mostra a mensagem, e o resto do app continua funcionando.
- **`remotes.d.ts`**: o TypeScript não conhece `cards/App`, porque esse módulo só existe em runtime. A declaração diz o que ele exporta.

### Entra na navegação como qualquer tela

`host/src/navigation/RootNavigator.tsx`:

```tsx
import { NavigationContainer } from '@react-navigation/native'
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs'

import { CardsTab } from '../remotes/CardsTab'
import { InsuranceTab } from '../remotes/InsuranceTab'
import { InvestmentsTab } from '../remotes/InvestmentsTab'
import { HomeScreen } from '../screens/HomeScreen'

const Tab = createBottomTabNavigator()

export const RootNavigator = () => {
  return (
    <NavigationContainer>
      <Tab.Navigator>
        <Tab.Screen component={HomeScreen} name="Home" />
        <Tab.Screen component={CardsTab} name="Cards" />
        <Tab.Screen component={InvestmentsTab} name="Investments" />
        <Tab.Screen component={InsuranceTab} name="Insurance" />
      </Tab.Navigator>
    </NavigationContainer>
  )
}
```

Para o React Navigation, `CardsTab` é só mais um componente. O `InvestmentsTab` e o `InsuranceTab` seguem o mesmo modelo do `CardsTab`.

Se o mini app tiver várias telas, o `App` dele pode renderizar um navigator próprio, aninhado na aba. Isso funciona porque `@react-navigation/native` é singleton. Se ele usar outro pacote de navegação (ex.: `@react-navigation/native-stack`), coloque esse pacote também na lista de singletons.

## Versionamento de runtime

### O problema

O host é um APK/IPA: é compilado uma vez, passa pela loja e fica meses no celular do usuário. Os mini apps são bundles JS baixados em runtime e podem mudar todo dia. Se um mini app compilado contra um SDK novo for servido a um APK antigo, ele procura uma ação, um componente ou um módulo nativo que não existe ali, e o app quebra na mão do usuário.

### Onde fica o deploy

O mini app **não** vai para a loja nem para dentro do APK. O build do Re.Pack gera, por plataforma, o container (`mf-manifest.json` + bundles e chunks). Essa pasta é enviada para um storage de arquivos estáticos servido por CDN (ex.: S3 + CloudFront):

```
https://cdn.example.com/
  live/
    1/
      cards/
        android/   # mf-manifest.json, *.bundle
        ios/
      investments/
        android/
        ios/
    2/
      cards/
      investments/
```

### Por que essa estrutura

| Nível | O que é | Por que existe |
|---|---|---|
| `live/` | O canal: o que os usuários reais baixam. | Permite ter outros canais ao lado (ex.: `staging/`) para testar um mini app sem tocar produção. Promover é copiar de um canal para o outro. |
| `<runtimeVersion>/` | O contrato entre APK e bundles. | Cada APK só pede a pasta da versão com que foi compilado. Publicar a versão 2 nunca sobrescreve o que os APKs da versão 1 leem. |
| `<mini-app>/` | Um container MF. | Cada mini app tem deploy independente: publicar `cards` não toca `investments`. |

### Como o host chega na pasta certa

O `runtimeVersion` mora no `package.json` do SDK (`"runtimeVersion": 2`). O host lê esse número **no build**, então ele fica gravado no APK:

`packages/host/rspack/getRemotes.mjs`:

```js
import sdkPackage from '@my-org/sdk/package.json' with { type: 'json' }

const CDN_URL = 'https://cdn.example.com'
const CHANNEL = 'live'
const MINI_APPS = ['cards', 'investments', 'insurance']

export const getRemotes = ({ platform }) => {
  return Object.fromEntries(
    MINI_APPS.map(name => {
      const url = `${CDN_URL}/${CHANNEL}/${sdkPackage.runtimeVersion}/${name}/${platform}/mf-manifest.json`

      return [name, `${name}@${url}`]
    })
  )
}
```

No CI do mini app, o destino do upload usa o mesmo número: `live/2/cards/android/`.

### Quando subir o número

Suba o `runtimeVersion` sempre que mudar:

- a API pública do SDK (tipos, ações, componentes);
- uma dependência nativa ou compartilhada;
- a forma da store raiz.

Depois de subir, publique os mini apps na pasta nova **antes** de liberar o APK novo na loja. APKs antigos continuam lendo `live/<versão antiga>` e não quebram. Mudança que não mexe no contrato (bug fix, tela nova dentro do mini app) vai para a pasta atual, sem subir o número.

Para entender como o `runtimeVersion` e o `requiredVersion` trabalham juntos, quando subir o número e o que quebra, veja o [capítulo 5](05-versoes.md).

## Rodando em dev

Com o Metro, há um dev server só. Aqui, **cada pacote tem o seu**: o host e cada mini app sobem um dev server próprio, cada um numa porta.

### Ligando o Re.Pack no lugar do Metro

Em cada pacote (host e mini apps), o `react-native.config.js` troca os comandos `start` e `bundle` do Metro pelos do Re.Pack:

`react-native.config.js`:

```js
module.exports = {
  commands: require('@callstack/repack/commands/rspack')
}
```

Isso cobre o `react-native start` e o `react-native bundle`. Nos builds de release do iOS, a fase "Bundle React Native code and images" do Xcode também precisa usar o Re.Pack; o guia de migração do Metro, na doc do Re.Pack, mostra o ajuste. Num projeto novo, o `npx @callstack/repack-init` automatiza boa parte dessa configuração.

### Uma porta por pacote

| Pacote | Porta |
|---|---|
| `host` | 8081 (a padrão) |
| `mini-app-cards` | 9000 |
| `mini-app-investments` | 9001 |
| `mini-app-insurance` | 9002 |

`mini-app-cards/package.json`:

```json
{
  "scripts": {
    "start": "react-native start --port 9000"
  }
}
```

### O host aponta para o `localhost`

Em dev, o host precisa buscar o mini app no dev server dele, e não no CDN. Esta é a versão final do `getRemotes`: a variável `LOCAL_REMOTES` diz quais mini apps vêm do `localhost`, e os outros continuam vindo do CDN.

`packages/host/rspack/getRemotes.mjs`:

```js
import sdkPackage from '@my-org/sdk/package.json' with { type: 'json' }

const CDN_URL = 'https://cdn.example.com'
const CHANNEL = 'live'
const DEV_PORTS = { cards: 9000, investments: 9001, insurance: 9002 }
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

Assim você só precisa rodar o dev server do mini app em que está mexendo.

### Passo a passo

```bash
# terminal 1: dev server do mini app
pnpm --filter mini-app-cards start

# terminal 2: dev server do host, buscando o cards no localhost
LOCAL_REMOTES=cards pnpm --filter host start

# só no emulador Android: libera a porta do mini app
adb reverse tcp:9000 tcp:9000

# terminal 3: instala e abre o app
pnpm --filter host android
```

O `adb reverse` é a pegadinha mais comum. No emulador Android, `localhost` é o próprio emulador, e não o seu computador. O `react-native run-android` já libera a porta 8081 do host, mas não as portas dos mini apps. Sem isso, a aba do mini app cai no `ErrorBoundary`. O simulador do iOS não precisa disso.
