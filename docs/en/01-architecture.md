# 1. Architecture: host, mini apps and SDK

## The three roles

| Package | What it is | Can import from |
|---|---|---|
| `host` | The native app installed from the store. Owner of all native modules, the root navigation, the store and the `<Provider>`. | `sdk` |
| `mini-app-*` | Remote JS bundle downloaded at runtime (MF container). One feature/tab. | `sdk` |
| `sdk` | Monorepo package, **not** a remote. Shared code: store, types, theme, components, pure helpers. | external libs |

```
monorepo/
  packages/
    host/                 # native app (android/, ios/), rspack.config.mjs
    sdk/                  # store, global ducks, types, theme, components
      shared-deps.json
    mini-app-cards/       # MF container "cards"
    mini-app-investments/ # MF container "investments"
    mini-app-insurance/   # MF container "insurance"
```

Prefer each mini app in its own git repository? You can, and [chapter 6](06-separate-repos.md) shows what changes.

## The import rule

```
mini-app ──► sdk ◄── host
    ✖ mini-app ──► host
    ✖ mini-app ──► other mini-app
```

**Why can't a mini app import from the host?** To import from the host, the host would have to expose itself as a remote of its own mini apps. This creates a circular Module Federation dependency, and the mini app can no longer build and run on its own in dev.

**Why can't a mini app import from another mini app?** Because each one is deployed independently. If mini app A depends on B, publishing B can break A without anyone noticing.

## Where state lives

| State scope | Where the code lives | Example |
|---|---|---|
| Whole app (everyone reads) | `sdk/src/ducks/<feature>` | session, preferences, language |
| Only one mini app | `mini-app-x/src/ducks/<feature>` | card list, investment portfolio |
| Only the host | `host/src/ducks/<feature>` | onboarding, shell state |

> The **code** of the global ducks lives in the SDK, but the store **instance** is created once in the host. Since the SDK is a singleton, all mini apps receive that same instance.

## The host loads the mini app

This is where the pieces meet: the mini app exposes a screen, and the host loads that screen as if it were any other component.

### The mini app exposes a screen

In the mini app's `rspack.config.mjs`, `exposes` says what the host can import (the full config is in [chapter 2](02-singletons.md)):

```js
exposes: { './App': './src/App' }
```

The container `name`, in the mini app config, must be a valid JavaScript identifier: `cards` works, `mini-app-cards` throws an error.

`mini-app-cards/src/App.tsx`: the mini app's entry point.

```tsx
import { CardsScreen } from './screens/CardsScreen'

const App = () => <CardsScreen />

export default App
```

### The host loads it with `import()`

`host/src/remotes/CardsTab.tsx`:

```tsx
import { lazy, Suspense } from 'react'
import { ActivityIndicator, Text } from 'react-native'
import { ErrorBoundary } from 'react-error-boundary'

const CardsApp = lazy(() => import('cards/App'))

export const CardsTab = () => {
  return (
    <ErrorBoundary fallback={<Text>Cards are unavailable right now.</Text>}>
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

Each piece has a role:

- **`import('cards/App')`**: a regular dynamic import. Module Federation intercepts it, downloads the mini app and returns the exposed module. The name is `<remote>/<exposes key without ./>`, and the URL it downloads from comes from `getRemotes` (see [How the host reaches the right folder](#how-the-host-reaches-the-right-folder)).
- **`lazy`**: only runs the import when the tab renders for the first time. Whoever never opens the tab never downloads the mini app.
- **`Suspense`**: shows the spinner while the download happens.
- **`ErrorBoundary`** (from the `react-error-boundary` package): if there is no internet or the CDN fails, it shows the message, and the rest of the app keeps working.
- **`remotes.d.ts`**: TypeScript does not know `cards/App`, because that module only exists at runtime. The declaration says what it exports.

### It goes into navigation like any other screen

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

For React Navigation, `CardsTab` is just another component. `InvestmentsTab` and `InsuranceTab` follow the same model as `CardsTab`.

If the mini app has several screens, its `App` can render its own navigator, nested inside the tab. This works because `@react-navigation/native` is a singleton. If it uses another navigation package (e.g. `@react-navigation/native-stack`), add that package to the singleton list too.

## Runtime versioning

### The problem

The host is an APK/IPA: it is compiled once, goes through the store and stays on the user's phone for months. The mini apps are JS bundles downloaded at runtime and can change every day. If a mini app built against a new SDK is served to an old APK, it looks for an action, a component or a native module that does not exist there, and the app breaks in the user's hands.

### Where the deploy goes

The mini app does **not** go to the store or inside the APK. The Re.Pack build generates the container for each platform (`mf-manifest.json` + bundles and chunks). That folder is uploaded to a static file storage served by a CDN (e.g. S3 + CloudFront):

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

### Why this structure

| Level | What it is | Why it exists |
|---|---|---|
| `live/` | The channel: what real users download. | Lets you keep other channels next to it (e.g. `staging/`) to test a mini app without touching production. Promoting means copying from one channel to the other. |
| `<runtimeVersion>/` | The contract between APK and bundles. | Each APK only asks for the folder of the version it was compiled with. Publishing version 2 never overwrites what version 1 APKs read. |
| `<mini-app>/` | One MF container. | Each mini app is deployed independently: publishing `cards` does not touch `investments`. |

### How the host reaches the right folder

The `runtimeVersion` lives in the SDK `package.json` (`"runtimeVersion": 2`). The host reads this number **at build time**, so it gets baked into the APK:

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

In the mini app CI, the upload target uses the same number: `live/2/cards/android/`.

### When to bump the number

Bump the `runtimeVersion` whenever one of these changes:

- the public API of the SDK (types, actions, components);
- a native or shared dependency;
- the shape of the root store.

After bumping, publish the mini apps to the new folder **before** releasing the new APK in the store. Old APKs keep reading `live/<old version>` and do not break. A change that does not touch the contract (bug fix, new screen inside the mini app) goes to the current folder, without bumping the number.

To understand how `runtimeVersion` and `requiredVersion` work together, when to bump the number and what breaks, see [chapter 5](05-versions.md).

## Running in dev

With Metro, there is a single dev server. Here, **each package has its own**: the host and each mini app start their own dev server, each on a port.

### Enabling Re.Pack instead of Metro

In each package (host and mini apps), `react-native.config.js` swaps Metro's `start` and `bundle` commands for Re.Pack's:

`react-native.config.js`:

```js
module.exports = {
  commands: require('@callstack/repack/commands/rspack')
}
```

This covers `react-native start` and `react-native bundle`. In iOS release builds, the Xcode "Bundle React Native code and images" phase must also use Re.Pack; the Metro migration guide in the Re.Pack docs shows the change. In a new project, `npx @callstack/repack-init` automates a good part of this setup.

### One port per package

| Package | Port |
|---|---|
| `host` | 8081 (the default) |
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

### The host points to `localhost`

In dev, the host must fetch the mini app from its dev server, not from the CDN. This is the final version of `getRemotes`: the `LOCAL_REMOTES` variable says which mini apps come from `localhost`, and the others keep coming from the CDN.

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

That way you only need to run the dev server of the mini app you are working on.

### Step by step

```bash
# terminal 1: mini app dev server
pnpm --filter mini-app-cards start

# terminal 2: host dev server, fetching cards from localhost
LOCAL_REMOTES=cards pnpm --filter host start

# Android emulator only: opens the mini app port
adb reverse tcp:9000 tcp:9000

# terminal 3: installs and opens the app
pnpm --filter host android
```

`adb reverse` is the most common gotcha. On the Android emulator, `localhost` is the emulator itself, not your computer. `react-native run-android` already opens the host's port 8081, but not the mini app ports. Without it, the mini app tab falls into the `ErrorBoundary`. The iOS simulator does not need this.
