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
    host/            # app nativo (android/, ios/), rspack.config.mjs
    sdk/             # store, ducks globais, tipos, tema, componentes
      shared-deps.json
    mini-app-news/   # container MF "news"
    mini-app-profile/# container MF "profile"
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
| Só de um mini app | `mini-app-x/src/ducks/<feature>` | feed de notícias, carrinho |
| Só do host | `host/src/ducks/<feature>` | onboarding, estado do shell |

> O **código** dos ducks globais mora no SDK, mas a **instância** da store é criada uma vez no host. Como o SDK é singleton, todos os mini apps recebem essa mesma instância.

## Versionamento de runtime

### O problema

O host é um APK/IPA: é compilado uma vez, passa pela loja e fica meses no celular do usuário. Os mini apps são bundles JS baixados em runtime e podem mudar todo dia. Se um mini app compilado contra um SDK novo for servido a um APK antigo, ele procura uma ação, um componente ou um módulo nativo que não existe ali, e o app quebra na mão do usuário.

### Onde fica o deploy

O mini app **não** vai para a loja nem para dentro do APK. O build do Re.Pack gera, por plataforma, o container (`mf-manifest.json` + bundles e chunks). Essa pasta é enviada para um storage de arquivos estáticos servido por CDN (ex.: S3 + CloudFront):

```
https://cdn.example.com/
  live/
    1/
      news/
        android/   # mf-manifest.json, *.bundle
        ios/
      profile/
        android/
        ios/
    2/
      news/
      profile/
```

### Por que essa estrutura

| Nível | O que é | Por que existe |
|---|---|---|
| `live/` | O canal: o que os usuários reais baixam. | Permite ter outros canais ao lado (ex.: `staging/`) para testar um mini app sem tocar produção. Promover é copiar de um canal para o outro. |
| `<runtimeVersion>/` | O contrato entre APK e bundles. | Cada APK só pede a pasta da versão com que foi compilado. Publicar a versão 2 nunca sobrescreve o que os APKs da versão 1 leem. |
| `<mini-app>/` | Um container MF. | Cada mini app tem deploy independente: publicar `news` não toca `profile`. |

### Como o host chega na pasta certa

O `runtimeVersion` mora no `package.json` do SDK (`"runtimeVersion": 2`). O host lê esse número **no build**, então ele fica gravado no APK:

`packages/host/rspack/getRemotes.mjs`:

```js
import sdkPackage from '@my-org/sdk/package.json' with { type: 'json' }

const CDN_URL = 'https://cdn.example.com'
const CHANNEL = 'live'
const MINI_APPS = ['news', 'profile']

export const getRemotes = ({ platform }) => {
  return Object.fromEntries(
    MINI_APPS.map(name => {
      const url = `${CDN_URL}/${CHANNEL}/${sdkPackage.runtimeVersion}/${name}/${platform}/mf-manifest.json`

      return [name, `${name}@${url}`]
    })
  )
}
```

No CI do mini app, o destino do upload usa o mesmo número: `live/2/news/android/`.

### Quando subir o número

Suba o `runtimeVersion` sempre que mudar:

- a API pública do SDK (tipos, ações, componentes);
- uma dependência nativa ou compartilhada;
- a forma da store raiz.

Depois de subir, publique os mini apps na pasta nova **antes** de liberar o APK novo na loja. APKs antigos continuam lendo `live/<versão antiga>` e não quebram. Mudança que não mexe no contrato (bug fix, tela nova dentro do mini app) vai para a pasta atual, sem subir o número.

Para entender como o `runtimeVersion` e o `requiredVersion` trabalham juntos, quando subir o número e o que quebra, veja o [capítulo 5](05-versoes.md).
