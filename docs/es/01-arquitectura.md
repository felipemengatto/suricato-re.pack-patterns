# 1. Arquitectura: host, mini apps y SDK

## Los tres roles

| Paquete | Qué es | Puede importar de |
|---|---|---|
| `host` | La app nativa instalada desde la tienda. Dueña de todos los módulos nativos, de la navegación raíz, de la store y del `<Provider>`. | `sdk` |
| `mini-app-*` | Bundle JS remoto descargado en runtime (contenedor MF). Una feature/pestaña. | `sdk` |
| `sdk` | Paquete del monorepo, **no** es un remote. Código compartido: store, tipos, tema, componentes, helpers puros. | libs externas |

```
monorepo/
  packages/
    host/            # app nativa (android/, ios/), rspack.config.mjs
    sdk/             # store, ducks globales, tipos, tema, componentes
      shared-deps.json
    mini-app-news/   # contenedor MF "news"
    mini-app-profile/# contenedor MF "profile"
```

## La regla de importación

```
mini-app ──► sdk ◄── host
    ✖ mini-app ──► host
    ✖ mini-app ──► otra mini-app
```

**¿Por qué la mini app no importa del host?** Para importar del host, este tendría que exponerse como remote de sus propias mini apps. Eso crea una dependencia circular de Module Federation y la mini app deja de compilar y correr aislada en dev.

**¿Por qué la mini app no importa de otra mini app?** Porque cada una tiene su propio deploy. Si la mini app A depende de la B, publicar la B puede romper la A sin que nadie lo note.

## Dónde vive el estado

| Alcance del estado | Dónde está el código | Ejemplo |
|---|---|---|
| Toda la app (todos leen) | `sdk/src/ducks/<feature>` | sesión, preferencias, idioma |
| Solo de una mini app | `mini-app-x/src/ducks/<feature>` | feed de noticias, carrito |
| Solo del host | `host/src/ducks/<feature>` | onboarding, estado del shell |

> El **código** de los ducks globales vive en el SDK, pero la **instancia** de la store se crea una sola vez en el host. Como el SDK es singleton, todas las mini apps reciben esa misma instancia.

## Versionado de runtime

El host instalado y las mini apps descargadas tienen que coincidir. Usa un `runtimeVersion` (por ejemplo, en el `package.json` del SDK) y publica las mini apps en `live/<runtimeVersion>/<mini-app>/`. Sube el número siempre que cambie:

- la API pública del SDK (tipos, acciones, componentes);
- una dependencia nativa o compartida;
- la forma de la store raíz.

Los APK antiguos siguen leyendo `live/<versión anterior>` y no se rompen.
