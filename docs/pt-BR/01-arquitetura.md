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

O host instalado e os mini apps baixados precisam combinar. Use um `runtimeVersion` (ex.: no `package.json` do SDK) e publique os mini apps em `live/<runtimeVersion>/<mini-app>/`. Suba o número sempre que mudar:

- a API pública do SDK (tipos, ações, componentes);
- uma dependência nativa ou compartilhada;
- a forma da store raiz.

APKs antigos continuam lendo `live/<versão antiga>` e não quebram.
