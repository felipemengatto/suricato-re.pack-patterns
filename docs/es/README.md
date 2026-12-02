# Patrones Re.Pack: host, mini apps y estado singleton

Guía práctica para dividir una super app React Native (Re.Pack 5 + Module Federation v2) en **host**, **mini apps** y **SDK compartido**, con **una única store Redux** (Redux Toolkit + thunks + duck pattern) compartida de forma segura.

## Por qué existe esta guía

- La documentación de Re.Pack explica Module Federation, pero no dice **dónde debe vivir cada código**.
- La documentación de Module Federation explica `singleton` y `eager`, pero no habla del **estado compartido**.
- La documentación de Redux explica la store, pero asume **un solo bundle**.

Juntar los tres sin romper nada es lo que muestra esta guía, con código.

## Capítulos

¿Nunca usaste Re.Pack ni armaste un super app? Empieza por el capítulo 0.

0. [Conceptos: antes de empezar](00-conceptos.md)
1. [Arquitectura: host, mini apps y SDK](01-arquitectura.md)
2. [Dependencias compartidas y singletons](02-singletons.md)
3. [Una store: Redux Toolkit + duck pattern](03-store-rtk-duck.md)
4. [Thunks y llamadas a la API](04-thunks-api.md)
5. [Versiones: runtimeVersion y requiredVersion](05-versiones.md)
6. [Mini apps en repositorios separados](06-repos-separados.md)
7. [TypeScript con aliases (`@/`)](07-typescript-aliases.md)
8. [Reglas y checklist](08-reglas-checklist.md)

## Resumen en 5 líneas

1. El **host** es la única app nativa. Crea la store y el `<Provider>`.
2. El **SDK** es un paquete del monorepo con el código de la store, los tipos y los helpers. Es `singleton` en Module Federation.
3. Cada **mini app** solo importa del SDK. Nunca del host, nunca de otra mini app.
4. Cada mini app **inyecta su propio slice** en la store cuando carga (`combineSlices().inject`).
5. Toda llamada a la API vive en un **thunk dentro del duck** del dueño de esa feature.
