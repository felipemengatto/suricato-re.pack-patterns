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

¿Prefieres cada mini app en su propio repositorio git? Se puede, y el [capítulo 6](06-repos-separados.md) muestra qué cambia.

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

### El problema

El host es un APK/IPA: se compila una vez, pasa por la tienda y se queda meses en el celular del usuario. Las mini apps son bundles JS descargados en runtime y pueden cambiar todos los días. Si una mini app compilada contra un SDK nuevo se sirve a un APK antiguo, busca una acción, un componente o un módulo nativo que ahí no existe, y la app se rompe en las manos del usuario.

### Dónde va el deploy

La mini app **no** va a la tienda ni dentro del APK. El build de Re.Pack genera, por plataforma, el contenedor (`mf-manifest.json` + bundles y chunks). Esa carpeta se sube a un almacenamiento de archivos estáticos servido por un CDN (por ejemplo, S3 + CloudFront):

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

### Por qué esta estructura

| Nivel | Qué es | Por qué existe |
|---|---|---|
| `live/` | El canal: lo que descargan los usuarios reales. | Permite tener otros canales al lado (por ejemplo, `staging/`) para probar una mini app sin tocar producción. Promover es copiar de un canal al otro. |
| `<runtimeVersion>/` | El contrato entre el APK y los bundles. | Cada APK solo pide la carpeta de la versión con la que se compiló. Publicar la versión 2 nunca sobrescribe lo que leen los APK de la versión 1. |
| `<mini-app>/` | Un contenedor MF. | Cada mini app tiene deploy independiente: publicar `news` no toca `profile`. |

### Cómo llega el host a la carpeta correcta

El `runtimeVersion` vive en el `package.json` del SDK (`"runtimeVersion": 2`). El host lee ese número **en el build**, así que queda grabado en el APK:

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

En el CI de la mini app, el destino del upload usa el mismo número: `live/2/news/android/`.

### Cuándo subir el número

Sube el `runtimeVersion` siempre que cambie:

- la API pública del SDK (tipos, acciones, componentes);
- una dependencia nativa o compartida;
- la forma de la store raíz.

Después de subirlo, publica las mini apps en la carpeta nueva **antes** de liberar el APK nuevo en la tienda. Los APK antiguos siguen leyendo `live/<versión anterior>` y no se rompen. Un cambio que no toca el contrato (bug fix, pantalla nueva dentro de la mini app) va a la carpeta actual, sin subir el número.

Para entender cómo trabajan juntos el `runtimeVersion` y el `requiredVersion`, cuándo subir el número y qué se rompe, mira el [capítulo 5](05-versiones.md).
