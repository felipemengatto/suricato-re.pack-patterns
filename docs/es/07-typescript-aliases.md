# 7. TypeScript con aliases (`@/`)

Un alias es un atajo de import: en vez de `../../../store/hooks`, escribes `@/store/hooks`. Se puede usar en el host y en las mini apps, cada uno con su propia configuración. El SDK tiene una regla distinta, explicada abajo.

## Resumen

| Paquete | ¿Puede usar `@/`? | `@/` apunta a | Por qué |
|---|---|---|---|
| `host` | Sí | `packages/host/src` | Nadie importa código del host |
| `mini-app-*` | Sí | `packages/mini-app-x/src` | Cada mini app es un build separado, y nadie importa su código |
| `sdk` | **No**, en el monorepo | — | El código del SDK se compila **dentro** del build del host y de cada mini app. Ahí, `@/` apunta a la carpeta de ellos |

El host y las mini apps pueden usar el **mismo** `@/` sin conflicto: cada build lee solo su propia configuración.

## Un alias, tres configuraciones

Tres herramientas distintas leen tus imports, y cada una necesita conocer el alias:

| Herramienta | Dónde se configura | Si falta |
|---|---|---|
| TypeScript (editor y `tsc`) | `paths` en `tsconfig.json` | El build funciona, pero el editor se pone rojo |
| Re.Pack (Rspack, en el build) | `resolve.alias` en `rspack.config.mjs` | El editor está feliz, pero el build se rompe con `Module not found` |
| Jest (pruebas) | `moduleNameMapper` en `jest.config.js` | La app funciona, pero las pruebas se rompen |

¿Vienes de Metro o de Expo? Ahí el alias suele ir en `babel-plugin-module-resolver`. Con Re.Pack no hace falta: el que encuentra el archivo es Rspack, por `resolve.alias`.

## Host

`packages/host/tsconfig.json` (mantén el `extends` que ya trae el template de React Native):

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

`packages/host/rspack.config.mjs` (solo la parte de `resolve`):

```js
import path from 'node:path'
import { fileURLToPath } from 'node:url'
import * as Repack from '@callstack/repack'

const dirname = path.dirname(fileURLToPath(import.meta.url))

// dentro de Repack.defineRspackConfig({ ... }):
resolve: {
  ...Repack.getResolveOptions({ enablePackageExports: true }),
  alias: {
    '@': path.resolve(dirname, 'src')
  }
}
```

`packages/host/jest.config.js`:

```js
module.exports = {
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1'
  },
  preset: 'react-native'
}
```

En el código del host:

```ts
import { CardsTab } from '@/remotes/CardsTab'
import { HomeScreen } from '@/screens/HomeScreen'
```

El alias `@` solo atrapa imports que empiezan con `@/`. Los paquetes con scope, como `@my-org/sdk` o `@reduxjs/toolkit`, no se ven afectados.

## Mini app

Es la misma configuración del host, apuntando a la carpeta de la propia mini app.

`packages/mini-app-cards/tsconfig.json`:

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

`packages/mini-app-cards/rspack.config.mjs` (solo la parte de `resolve`):

```js
resolve: {
  ...Repack.getResolveOptions({ enablePackageExports: true }),
  alias: {
    '@': path.resolve(dirname, 'src')
  }
}
```

`packages/mini-app-cards/jest.config.js`:

```js
module.exports = {
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1'
  },
  preset: 'react-native'
}
```

En el código de la mini app:

```ts
import { loadCards, selectCards } from '@/ducks/cards'
```

En un repositorio separado ([capítulo 6](06-repos-separados.md)), la configuración es la misma.

## SDK: por qué no usar `@/`

En el monorepo, el host y las mini apps importan el SDK directo de su carpeta, como código fuente. Entonces los archivos del SDK se compilan **con el build de quien los importa**, con el alias de quien los importa.

Mira lo que pasa si el SDK usa `@/`:

```ts
// packages/sdk/src/store/createAppStore.ts
import { rootReducer } from '@/store/rootReducer' // ❌
```

1. El host compila la app. El Rspack del host llega a este archivo del SDK.
2. Para el Rspack del host, `@/` es `packages/host/src`.
3. Busca `packages/host/src/store/rootReducer`. Si no existe, el build se rompe. Si existe un archivo con ese nombre en el host, usa **el archivo equivocado**, sin avisar.

El TypeScript del host comete el mismo error cuando revisa los tipos de los archivos del SDK.

**La regla:** dentro del SDK, usa imports relativos. Quien usa el SDK siempre lo importa por el nombre del paquete (`@my-org/sdk`), nunca por la carpeta.

```ts
// packages/sdk/src/store/createAppStore.ts
import { rootReducer } from './rootReducer' // ✅
```

Mantén las carpetas del SDK poco profundas (`store/`, `ducks/`, `api/`), y los caminos relativos quedan cortos.

Se puede rodear con alias por carpeta en Rspack y project references en TypeScript. Pero eso es configuración extra en **cada** consumidor, para cada alias del SDK. Relativo es más simple.

### Excepción: SDK compilado antes de publicar

Con mini apps en repositorios separados ([capítulo 6](06-repos-separados.md)), el SDK se compila a `dist/` antes de publicarse. Ahí sí puede usar `@/` internamente, siempre que el build reescriba los aliases a caminos relativos. `tsc-alias` lo hace después de `tsc`:

`super-app/packages/sdk/package.json`:

```json
{
  "scripts": {
    "build": "tsc -p tsconfig.build.json && tsc-alias -p tsconfig.build.json"
  }
}
```

Quien instala el SDK recibe JavaScript y `.d.ts` con caminos relativos, y el alias no se filtra.

## ¿Prefieres `@/src/store`?

La guía usa `@/store` porque es más corto. Si prefieres que el camino empiece por la raíz del paquete (`@/src/store`), apunta el alias a la raíz en vez de `src`:

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./*"]
    }
  }
}
```

```js
alias: {
  '@': dirname
}
```

Y en Jest: `'^@/(.*)$': '<rootDir>/$1'`.

## Reglas

- El mismo `@/` en el host y en cada mini app es seguro: cada build lee solo su propia configuración.
- Nunca crees un alias hacia la carpeta de **otro** paquete (ej.: `@investments/*` → `../mini-app-investments/src/*`). Eso rompe la regla de importación del [capítulo 1](01-arquitectura.md): una mini app no importa del host ni de otra mini app.
- En el SDK, solo imports relativos (salvo que se compile con `tsc-alias` antes de publicar).
- Un alias nuevo va en los tres lugares: `tsconfig.json`, `rspack.config.mjs` y `jest.config.js`.
