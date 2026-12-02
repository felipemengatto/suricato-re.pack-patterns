# 0. Conceitos: antes de começar

Este capítulo é para quem conhece React Native, Metro e Expo, mas nunca usou Re.Pack nem montou um super app. Ele explica as peças e os nomes que o resto do guia usa sem parar para explicar.

## O que é um super app

É **um app só na loja**, montado com várias partes independentes. Cada parte, o **mini app**, é feita por um time e publicada sem gerar uma versão nova na loja.

Pense num app de banco: a aba de cartões, a de investimentos e a de seguros podem ser três mini apps, de três times diferentes. O app instalado no celular é só a "casca" (o **host**). Ele baixa cada aba quando o usuário abre.

| Ganha | Paga |
|---|---|
| Cada time publica a sua parte sem esperar os outros | Mais peças para configurar (bundler, CDN, versões) |
| Correção chega ao usuário sem passar pela revisão da loja | Host e mini apps precisam combinar versões ([capítulo 5](05-versoes.md)) |
| O app inicial fica menor: cada parte é baixada quando abre | Precisa de internet para abrir um mini app pela primeira vez |

## Por que não dá para fazer isso com o Metro

O Metro, o bundler padrão do React Native e do Expo, junta **todo** o JS do app num bundle só. Mesmo com `expo-updates`, uma atualização troca esse bundle inteiro.

Para um super app, o bundler precisa de duas coisas que o Metro não faz:

1. **Carregar, em runtime, código que veio de outro build.** O mini app é compilado em outro momento, às vezes em outro repositório.
2. **Compartilhar libs entre esses builds.** O mini app não pode trazer a própria cópia do React ou do Redux; precisa usar a do host.

O **Re.Pack** substitui o Metro. Ele usa o **Rspack**, um bundler compatível com o webpack, e traz o **Module Federation**, que faz exatamente essas duas coisas.

| | Metro | Re.Pack |
|---|---|---|
| Arquivo de configuração | `metro.config.js` | `rspack.config.mjs` |
| Comando de dev | `npx react-native start` | O mesmo, depois de ligar o Re.Pack no `react-native.config.js` |
| O que sai do build | Um bundle com todo o JS | O bundle do host + um bundle por mini app |
| Atualização sem loja | Troca o bundle inteiro (`expo-updates`) | Cada mini app é trocado sozinho, no CDN |

## Module Federation em 2 minutos

O Module Federation nasceu na web, no webpack 5. A ideia: **um build carrega código de outro build em runtime, e os dois dividem as dependências**. O Re.Pack trouxe isso para o React Native.

| Termo | O que é, neste guia |
|---|---|
| **Host** | O app nativo instalado da loja. Carrega primeiro e chama os mini apps. |
| **Remote** | Um build que pode ser carregado por outro. Aqui, cada mini app é um remote. |
| **Container** | O pacote que o build de um remote gera: o ponto de entrada e os pedaços de JS dele. |
| **`exposes`** | O que o mini app deixa o host importar. Ex.: `'./App'` aponta para a tela principal dele. |
| **`mf-manifest.json`** | O "índice" do container: diz ao host quais arquivos baixar. É o que a URL do remote aponta. |
| **`shared`** | A lista de libs que host e mini apps dividem, em vez de cada um ter a sua. |
| **`singleton`** | Regra de que só **uma** cópia daquela lib pode rodar. Obrigatório para React, Redux e o SDK. |
| **`eager`** | A lib já vem no bundle inicial. Só o host usa (`true`); os mini apps usam a do host. |
| **Shared scope** | O "estoque" de libs compartilhadas que o host registra e os mini apps consultam. |
| **`import('cards/App')`** | Como o host abre um módulo de um mini app: um import dinâmico comum, que o Module Federation intercepta para baixar o mini app. |
| **`requiredVersion`** | A versão de uma lib que o mini app espera encontrar no host ([capítulo 5](05-versoes.md)). |
| **`runtimeVersion`** | Número do projeto que diz quais mini apps combinam com qual APK ([capítulo 5](05-versoes.md)). Não é do Module Federation; é uma convenção deste guia. |

## Se você vem do Expo

- **O Expo Go não serve.** Ele só traz os módulos nativos que já vêm nele e usa o bundler do Expo CLI; aqui o bundler é o Re.Pack. O app precisa ser um projeto nativo próprio, com as pastas `android/` e `ios/` (bare, ou Expo depois do prebuild). A doc do Re.Pack não tem guia para Expo Go, dev client ou prebuild. O que ela cobre é usar **Expo Modules** num projeto Re.Pack, com o plugin `@callstack/repack-plugin-expo-modules`.
- **Você já conhece o `runtimeVersion`.** No `expo-updates`, ele diz "este bundle JS só vale para binários com este runtime". Aqui é a mesma ideia. A diferença é que, em vez de um bundle inteiro, cada mini app tem o seu, e todos ficam na pasta daquele `runtimeVersion` no CDN.
- **Módulo nativo continua exigindo build novo.** Igual ao Expo: nenhum mini app consegue adicionar código nativo. Tudo que é nativo mora no host.

## O caminho, do toque no ícone até o mini app na tela

```
APK (host)                                  CDN
──────────                                  ───
1. abre o app
2. roda o bundle do host:
   React, Redux, SDK, navegação (eager)
3. cria a store e o <Provider>
4. usuário toca na aba "Cartões"
5. import('cards/App') ──────────────────►  live/2/cards/android/mf-manifest.json
                       ◄──────────────────  bundle do mini app cards
6. o mini app pede react, react-redux, SDK
   → recebe as cópias do host (singleton)
7. o slice do cards é injetado na store
8. a tela do cards renderiza dentro do host
   e lê a mesma store
```

Cada passo tem um capítulo:

- Passos 1 a 3 e 5: quem é host, mini app e SDK, e como o host carrega o mini app ([capítulo 1](01-arquitetura.md)).
- Passo 6: libs compartilhadas e singletons ([capítulo 2](02-singletons.md)).
- Passos 3, 7 e 8: a store única e os slices injetados ([capítulo 3](03-store-rtk-duck.md)).
- Depois que a tela abre, buscar dados da API ([capítulo 4](04-thunks-api.md)).
- A pasta `live/2/` e por que ela importa ([capítulo 5](05-versoes.md)).
