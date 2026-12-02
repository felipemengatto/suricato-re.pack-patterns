# 0. Conceptos: antes de empezar

Este capítulo es para quien conoce React Native, Metro y Expo, pero nunca usó Re.Pack ni armó un super app. Explica las piezas y los nombres que el resto de la guía usa sin detenerse a explicar.

## Qué es un super app

Es **una sola app en la tienda**, armada con varias partes independientes. Cada parte, la **mini app**, la hace un equipo y se publica sin generar una versión nueva en la tienda.

Piensa en una app de banco: la pestaña de tarjetas, la de inversiones y la de seguros pueden ser tres mini apps, de tres equipos distintos. La app instalada en el celular es solo la "cáscara" (el **host**). Descarga cada pestaña cuando el usuario la abre.

| Ganas | Pagas |
|---|---|
| Cada equipo publica su parte sin esperar a los demás | Más piezas que configurar (bundler, CDN, versiones) |
| Una corrección llega al usuario sin pasar por la revisión de la tienda | El host y las mini apps tienen que coincidir en versiones ([capítulo 5](05-versiones.md)) |
| La app inicial es más chica: cada parte se descarga al abrirla | Hace falta internet para abrir una mini app por primera vez |

## Por qué no se puede hacer con Metro

Metro, el bundler por defecto de React Native y de Expo, junta **todo** el JS de la app en un solo bundle. Incluso con `expo-updates`, una actualización reemplaza ese bundle entero.

Para un super app, el bundler necesita dos cosas que Metro no hace:

1. **Cargar, en runtime, código que vino de otro build.** La mini app se compila en otro momento, a veces en otro repositorio.
2. **Compartir libs entre esos builds.** La mini app no puede traer su propia copia de React o de Redux; tiene que usar la del host.

**Re.Pack** reemplaza a Metro. Usa **Rspack**, un bundler compatible con webpack, y trae **Module Federation**, que hace exactamente esas dos cosas.

| | Metro | Re.Pack |
|---|---|---|
| Archivo de configuración | `metro.config.js` | `rspack.config.mjs` |
| Comando de dev | `npx react-native start` | El mismo, después de activar Re.Pack en `react-native.config.js` |
| Qué sale del build | Un bundle con todo el JS | El bundle del host + un bundle por mini app |
| Actualización sin tienda | Reemplaza el bundle entero (`expo-updates`) | Cada mini app se reemplaza sola, en el CDN |

## Module Federation en 2 minutos

Module Federation nació en la web, en webpack 5. La idea: **un build carga código de otro build en runtime, y los dos comparten las dependencias**. Re.Pack lo trajo a React Native.

| Término | Qué es, en esta guía |
|---|---|
| **Host** | La app nativa instalada desde la tienda. Carga primero y llama a las mini apps. |
| **Remote** | Un build que otro puede cargar. Aquí, cada mini app es un remote. |
| **Container** | El paquete que genera el build de un remote: su punto de entrada y sus pedazos de JS. |
| **`exposes`** | Lo que la mini app deja importar al host. Ej.: `'./App'` apunta a su pantalla principal. |
| **`mf-manifest.json`** | El "índice" del container: le dice al host qué archivos descargar. Es a lo que apunta la URL del remote. |
| **`shared`** | La lista de libs que el host y las mini apps comparten, en vez de que cada uno tenga la suya. |
| **`singleton`** | La regla de que solo **una** copia de esa lib puede correr. Obligatorio para React, Redux y el SDK. |
| **`eager`** | La lib ya viene en el bundle inicial. Solo el host lo usa (`true`); las mini apps usan la del host. |
| **Shared scope** | El "stock" de libs compartidas que el host registra y las mini apps consultan. |
| **`import('cards/App')`** | Cómo el host abre un módulo de una mini app: un import dinámico común, que Module Federation intercepta para descargar la mini app. |
| **`requiredVersion`** | La versión de una lib que la mini app espera encontrar en el host ([capítulo 5](05-versiones.md)). |
| **`runtimeVersion`** | Número del proyecto que dice qué mini apps combinan con qué APK ([capítulo 5](05-versiones.md)). No es de Module Federation; es una convención de esta guía. |

## Si vienes de Expo

- **Expo Go no sirve.** Solo trae los módulos nativos que ya vienen con él y usa el bundler de Expo CLI; aquí el bundler es Re.Pack. La app tiene que ser un proyecto nativo propio, con las carpetas `android/` e `ios/` (bare, o Expo después del prebuild). La doc de Re.Pack no tiene guía para Expo Go, dev client ni prebuild. Lo que cubre es usar **Expo Modules** en un proyecto Re.Pack, con el plugin `@callstack/repack-plugin-expo-modules`.
- **Ya conoces el `runtimeVersion`.** En `expo-updates`, dice "este bundle JS solo vale para binarios con este runtime". Aquí es la misma idea. La diferencia es que, en vez de un bundle entero, cada mini app tiene el suyo, y todos quedan en la carpeta de ese `runtimeVersion` en el CDN.
- **Un módulo nativo sigue exigiendo un build nuevo.** Igual que en Expo: ninguna mini app puede agregar código nativo. Todo lo nativo vive en el host.

## El camino, del toque en el ícono a la mini app en pantalla

```
APK (host)                                  CDN
──────────                                  ───
1. se abre la app
2. corre el bundle del host:
   React, Redux, SDK, navegación (eager)
3. crea la store y el <Provider>
4. el usuario toca la pestaña "Tarjetas"
5. import('cards/App') ──────────────────►  live/2/cards/android/mf-manifest.json
                       ◄──────────────────  bundle de la mini app cards
6. la mini app pide react, react-redux, SDK
   → recibe las copias del host (singleton)
7. el slice de cards se inyecta en la store
8. la pantalla de cards se renderiza dentro del host
   y lee la misma store
```

Cada paso tiene un capítulo:

- Pasos 1 a 3 y 5: quién es el host, la mini app y el SDK, y cómo el host carga la mini app ([capítulo 1](01-arquitectura.md)).
- Paso 6: libs compartidas y singletons ([capítulo 2](02-singletons.md)).
- Pasos 3, 7 y 8: la store única y los slices inyectados ([capítulo 3](03-store-rtk-duck.md)).
- Después de que se abre la pantalla, traer datos de la API ([capítulo 4](04-thunks-api.md)).
- La carpeta `live/2/` y por qué importa ([capítulo 5](05-versiones.md)).
