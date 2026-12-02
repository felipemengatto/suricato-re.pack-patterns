# 8. Reglas y checklist

## Reglas

1. Solo el host tiene código nativo, crea la store y renderiza el `<Provider>`.
2. La mini app importa solo del SDK.
3. Toda lib usada por el host y la mini app está en la lista de singletons, con sus subrutas.
4. Host `eager: true`, mini app `eager: false`, `requiredVersion` = versión instalada.
5. El SDK exporta fábricas (`createAppStore`, `createApi`), no instancias.
6. El estado de la mini app entra por `slice.injectInto(rootReducer)`, con nombre prefijado.
7. La API solo en un thunk, dentro del duck del dueño.
8. Un selector derivado usa `createSelector`.
9. Si cambió la API del SDK, lo nativo o la forma de la store raíz → sube el `runtimeVersion`.
10. Carga las mini apps con `lazy(() => import('cards/App'))` + `Suspense` + `ErrorBoundary` en el host, para que una falla de red no tumbe la app.

## Checklist antes del merge

- [ ] ¿Algún import de una mini app apunta al host u otra mini app?
- [ ] ¿Una lib nueva usada en más de un paquete entró en `shared-deps.json`?
- [ ] ¿Una lib nueva tiene código nativo? Entonces entró en el host y el `runtimeVersion` subió.
- [ ] ¿Cambió la versión de alguna lib de `shared-deps.json`? Entonces el `runtimeVersion` subió.
- [ ] ¿El slice nuevo tiene nombre prefijado y se inyecta, no se agrega en el host?
- [ ] ¿Algún componente llama a `fetch`?
- [ ] ¿Algún selector crea un array/objeto nuevo sin `createSelector`?
- [ ] ¿Algún componente lee `state.<slice>` directo, en vez de usar el selector del duck?
- [ ] ¿El dato global lo carga el host y las mini apps solo lo leen?
- [ ] ¿Algún archivo del SDK usa `@/` en vez de un import relativo?
- [ ] ¿Algún alias apunta a la carpeta de otro paquete?
- [ ] (Repos separados) ¿La mini app usa la versión exacta del SDK y de sus `peerDependencies`?

## Errores comunes y causa

| Síntoma | Causa probable |
|---|---|
| `could not find react-redux context value` | `react-redux` no es singleton, o la mini app creó su propio `<Provider>` |
| `Invalid hook call` | dos copias de `react` |
| El estado de la mini app desaparece al reabrir | slice inyectado con el mismo nombre por otra mini app |
| Funciona en dev, se rompe en producción | `requiredVersion` no definido (nadie avisa que la versión cambió) |
| La app instalada se rompe tras el deploy de una mini app | la API del SDK cambió sin subir `runtimeVersion` |
| La pestaña de la mini app cae en el `ErrorBoundary` solo en el emulador Android, en dev | Faltó `adb reverse tcp:<puerto> tcp:<puerto>` para el puerto de la mini app |
