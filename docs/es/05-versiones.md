# 5. Versiones: `runtimeVersion` y `requiredVersion`

Los dos nombres parecen lo mismo, pero se ocupan de problemas distintos. Este capítulo explica cada uno, muestra cómo trabajan juntos y dice qué se rompe cuando algo se sale de su lugar.

## Los dos en una frase

- **`runtimeVersion`**: un número que **ustedes** inventan y controlan. Dice "este APK y estas mini apps se hicieron el uno para el otro" y decide **de qué carpeta** del CDN el APK descarga las mini apps.
- **`requiredVersion`**: una opción de **Module Federation**, una por lib. Dice "esta mini app se hizo con `react-redux` 9.1.2" y **verifica**, al cargar, si la copia del host es esa.

Una comparación: piensa en el APK como una consola de videojuegos y en las mini apps como juegos.

- El `runtimeVersion` es la **generación de la consola**. La tienda solo le muestra a la consola de generación 1 los juegos hechos para la generación 1.
- El `requiredVersion` es el **aviso en la caja del juego**: "requiere el sistema 9.1.2". Si la consola tiene otro, aparece el aviso. El juego intenta correr igual.

## Lado a lado

| | `runtimeVersion` | `requiredVersion` |
|---|---|---|
| Qué es | Un número del proyecto | Una opción de `shared` en Module Federation |
| Dónde vive | `package.json` del SDK (`"runtimeVersion": 2`) | Config de rspack, generada por `getSharedDependencies` |
| Cubre | La app entera: APK + todas las mini apps | Una lib a la vez |
| Cuándo actúa | **Antes** de la descarga: elige la carpeta | **Después** de la descarga: al cargar la mini app |
| Quién verifica | El host, al armar la URL (`getRemotes`) | El runtime de Module Federation |
| Si sale mal | El APK descarga una mini app incompatible | Aviso en la consola (o error, con `strictVersion`) |
| Quién lo cambia | Ustedes, a mano | Nadie: sigue la versión instalada |

## Por qué se necesitan los dos

- El `runtimeVersion` **previene**: un APK antiguo nunca recibe una mini app hecha para el APK nuevo.
- El `requiredVersion` **detecta**: si alguien olvidó subir el `runtimeVersion`, aparece un aviso que señala la lib exacta.

Solo con el `runtimeVersion`, un olvido pasa en silencio. Solo con el `requiredVersion`, el APK antiguo descarga la mini app nueva, recibe el aviso y se rompe igual: el aviso no hace que el APK busque otra versión. Tampoco cubre cambios de módulos nativos ni de la forma de la store.

## Algo que confunde: el SDK que corre es el del APK

El SDK está en la lista de singletons, y el host carga primero (`eager`). Entonces el código del SDK que usa la mini app es el que está **dentro del APK instalado**, y no el que estaba en el monorepo cuando se compiló la mini app.

Ejemplo: agregas `selectCustomerTier` al SDK y lo usas en la mini app `cards`. Para el APK antiguo, `selectCustomerTier` no existe, porque su SDK es el antiguo. Por eso cambiar la API del SDK pide un `runtimeVersion` nuevo.

## `requiredVersion` en detalle

### Dos preguntas que responde cada paquete

- **`version`**: "¿qué versión tengo?"
- **`requiredVersion`**: "¿qué versión acepto usar?"

Como las libs de la lista son singleton, solo **una copia** corre en la app: la del host. El `requiredVersion` de la mini app verifica si esa copia es la que esperaba.

### Recordatorio rápido de versiones

`9.2.1` = `MAJOR.MINOR.PATCH`

- **PATCH** (`9.2.0` → `9.2.1`): solo corrección de bugs. Nada desaparece, nada nuevo.
- **MINOR** (`9.1.0` → `9.2.0`): se agregó algo nuevo. Lo que existía sigue.
- **MAJOR** (`9.x` → `10.0.0`): puede quitar o cambiar cosas. Rompe código antiguo.

### Qué se rompe y qué no

Imagina el APK instalado con `react-redux` **9.1.2**. Se descarga una mini app:

| Mini app compilada con | Qué hace Module Federation | ¿Se rompe? |
|---|---|---|
| `9.1.2` | Nada, es igual. | No |
| `9.1.3` (patch) | Aviso en la consola. Usa la `9.1.2` del host. | No, en la práctica |
| `9.2.0` (minor), sin usar nada nuevo | Aviso en la consola. Usa la `9.1.2`. | No |
| `9.2.0` (minor), usando un hook nuevo | Aviso en la consola. Usa la `9.1.2`, que no tiene el hook. | **Sí**: `undefined is not a function` al abrir la pantalla |
| `10.0.0` (major) | Aviso en la consola. Usa la `9.1.2`. | **Probable**: las APIs cambiaron |
| Cualquier versión, sin `requiredVersion` | Nada. Ni siquiera un aviso. | Igual que las filas de arriba, pero **sin ninguna pista** |
| `date-fns` 3 en el host y 4 en la mini app (fuera de la lista de singletons) | Cada uno usa su propia copia. | No (solo el bundle crece) |

Module Federation **no impide** que la mini app corra con la versión equivocada. Solo avisa. Lo que se rompe es el código, cuando llama a algo que no existe en la copia del host. Por eso el aviso importa: es la única pista antes del crash.

### Por qué definir el `requiredVersion` a mano

Si no lo defines, el bundler intenta leer la versión del `package.json` de la propia mini app. En un monorepo eso falla seguido: la lib llega por el SDK y no está listada ahí. Entonces no tiene con qué comparar, y la versión distinta pasa en silencio hasta romperse en el celular del usuario.

Re.Pack tiene un detalle más: en las entradas de `react` y `react-native` que `ModuleFederationPluginV2` crea solo, el `requiredVersion` es `'*'`, y su propia doc recomienda fijar la versión que trae el host. Cuando defines el `shared`, esas entradas por defecto se reemplazan. Por eso `react` y `react-native` tienen que estar en tu lista.

`getSharedDependencies` ([capítulo 2](02-singletons.md)) lo resuelve leyendo la versión **instalada** de cada lib y usándola como `requiredVersion`. Es exacta (`9.1.2`, no `^9.1.2`) a propósito: cualquier diferencia genera un aviso, incluso de patch. Dentro de un mismo `runtimeVersion`, el host y las mini apps deberían tener exactamente las mismas versiones, así que cualquier aviso es señal de que algo se salió de su lugar.

### ¿Quieres que falle fuerte en vez de avisar?

Con `strictVersion: true`, una versión fuera del rango se vuelve **error** al cargar la mini app, en vez de aviso. El `ErrorBoundary` del host muestra la pantalla de error y el resto de la app sigue funcionando. Es una falla clara e inmediata, en lugar de un crash aleatorio en cualquier pantalla. Una opción es activarlo solo en los builds de staging.

## `runtimeVersion` en detalle

### Cuándo subirlo

| Cambio | ¿Se sube? | Por qué |
|---|---|---|
| Bug fix dentro de la mini app | No | El APK no cambia |
| Pantalla nueva en la mini app, usando solo lo que el SDK ya tiene | No | El APK ya tiene todo lo que usa |
| Slice nuevo inyectado por la mini app | No | Vive en la mini app (`injectInto`) |
| Lib JS nueva usada solo por una mini app (fuera de la lista) | No | Va dentro del bundle de la mini app |
| Acción, selector, componente o tipo nuevo en el SDK | **Sí** | El APK antiguo tiene el SDK antiguo |
| Quitar o renombrar algo del SDK | **Sí** | Las mini apps antiguas todavía lo usan |
| Cambiar la forma de la store raíz (slice global) | **Sí** | El estado del APK antiguo tiene otra forma |
| Cualquier versión de una lib de `shared-deps.json` (incluso patch) | **Sí** | El APK tiene la versión antigua |
| Lib nueva usada por host y mini app (entra en la lista) | **Sí** | El APK antiguo no tiene la lib |
| Lib con código nativo | **Sí**, y APK nuevo en la tienda | Lo nativo solo entra compilando el host |

En la duda, súbelo. Subirlo cuesta un upload a una carpeta nueva. Olvidarlo cuesta un crash en el celular del usuario.

### ¿Por qué un número aparte, y no la versión de la app (`1.4.2`)?

La versión de la app cambia en cada release en la tienda, incluso cuando nada del contrato cambió: un ícono nuevo, un texto. Si la carpeta fuera la versión de la app, cada release obligaría a recompilar y volver a subir todas las mini apps a una carpeta nueva. El `runtimeVersion` solo cambia cuando cambia el contrato, así que varios releases de la app (`1.4.2`, `1.4.3`, `1.5.0`) pueden leer la misma carpeta `live/2/`.

### Cómo llega al APK y al CI

El número vive en un solo lugar, el `package.json` del SDK:

```json
{
  "name": "@my-org/sdk",
  "runtimeVersion": 2
}
```

- **Host:** `getRemotes` ([capítulo 1](01-arquitectura.md#cómo-llega-el-host-a-la-carpeta-correcta)) lee este número en el build. Queda grabado en el APK.
- **Mini app:** el CI lee el mismo número para saber adónde subir el build:

```bash
RUNTIME_VERSION=$(node -p "require('./packages/sdk/package.json').runtimeVersion")
aws s3 sync <carpeta del build>/android "s3://my-bucket/live/$RUNTIME_VERSION/cards/android/"
```

## Una historia de principio a fin

1. **Enero.** APK 1.0 en la tienda, con `runtimeVersion` 1 y `react-redux` 9.1.2. Las mini apps están en `live/1/`.
2. **Febrero.** Bug fix en `cards`. El build va a `live/1/cards/`. Todos los APK 1.0 descargan la corrección. El `requiredVersion` (9.1.2) coincide con el host (9.1.2): ningún aviso.
3. **Marzo.** El equipo actualiza `react-redux` a 9.2.0 para usar un hook nuevo. Es una lib de la lista, así que el `runtimeVersion` pasa a 2. Ellos:
   1. compilan las mini apps y las suben a `live/2/`;
   2. crean el tag `runtime-2` en git;
   3. recién entonces liberan el APK 2.0 en la tienda.
4. **Después de eso.** Quien todavía tiene el APK 1.0 sigue leyendo `live/1/`, sin el hook nuevo, y nada se rompe. Quien actualiza a 2.0 pasa a leer `live/2/`.
5. **Bug en `cards` para quien tiene el APK 1.0.** La corrección sale de una rama creada desde el tag `runtime-1` (código con `react-redux` 9.1.2) y va a `live/1/cards/`.

¿Y si en el paso 3 alguien **olvidara** subir el número? La mini app con 9.2.0 iría a `live/1/`. El APK 1.0 la descargaría, Module Federation mostraría un aviso parecido a `Unsatisfied version 9.1.2 ... required 9.2.0`, y la pantalla se rompería al llamar al hook nuevo. El aviso en la consola es la pista para encontrar el error rápido.

## Cómo mantener todo sincronizado

Los pasos de abajo son para monorepo. Con mini apps en repositorios separados, mira el [capítulo 6](06-repos-separados.md).

**1. Una versión por lib en todo el monorepo.** Con pnpm, usa el `catalog`: la versión se escribe una vez y todos los paquetes apuntan a ella.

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

`packages/mini-app-cards/package.json` (y los del host y del SDK):

```json
{
  "dependencies": {
    "@my-org/sdk": "workspace:*",
    "react": "catalog:",
    "react-redux": "catalog:"
  }
}
```

**2. Nunca escribas la versión en el config de rspack.** `getSharedDependencies` lee de `node_modules`, así que lo que está instalado es lo que va al `requiredVersion`.

**3. Bloquea en el CI a quien se salga del catálogo.**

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

**4. ¿Tocaste el catálogo o la API del SDK? Sube el `runtimeVersion`** en el mismo PR (mira la tabla [Cuándo subirlo](#cuándo-subirlo)).

## Consejos

- **Un tag de git por `runtimeVersion`** (`runtime-1`, `runtime-2`). De ahí salen las correcciones para los APK antiguos.
- **Guarda los builds anteriores** (artefactos del CI). Si un deploy se rompe, volver atrás es subir de nuevo el build anterior a la misma carpeta.
- **Muestra el `runtimeVersion` en una pantalla "Acerca de" de la app.** Ayuda a soporte a saber qué carpeta lee ese usuario.
- **Una carpeta antigua solo se va cuando nadie la usa.** Cuando la consola de la tienda muestre que casi nadie tiene APK de ese `runtimeVersion`, la carpeta `live/<antigua>/` se puede borrar.
