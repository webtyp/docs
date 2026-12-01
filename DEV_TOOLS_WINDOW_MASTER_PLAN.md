# Herramientas de desarrollo en una ventana aparte — master plan
> **Status:** PENDING · 2026-11-30 · P1 A y P2 A decididas; sigue la fase 0 (probar «Ver como»)

**Disparador:** el desarrollador no tiene cómo ver ni probar la API de su app ni el diagrama de su base de datos. Las pantallas existen (`webtyp.com/layout/apiexplorer`, `webtyp.com/layout/schemaview`), pero el `script.js` del navegador se compila sin `-tags dev` (solo el servidor lleva la etiqueta: `app/section-build.go:318`), así que `devtools.Menu()` entrega `Tools{}` y el menú no muestra «Developer tools». Además, desde `layout` v0.3.141 esas pantallas ya no van dentro del `script.js` de la app (`layout/app` no las importa: las entrega `devtools.Menu()` como `layout.DevScreen`): se abren desde la TUI de `webtyp/app`, en una ventana nueva.

**Lo que ya existe (verificado 2026-11-30):**
- El servidor de desarrollo (con `-tags dev`) monta la tabla de rutas en `router.IntrospectionPath` (permiso `router.ResourceIntrospection`) y el diagrama en `erd.SchemaPath` (permiso `erd.ResourceSchema`): `devtools/server.go:18-32`.
- Las pantallas leen de una fuente: `apiexplorer.FromServer()` y `schemaview.FromServer()` piden esas rutas por `fetch` al mismo origen. «Probar» una operación del explorador la llama en el servidor de la app con la sesión del navegador.
- Cada herramienta se arma sola (`layout` v0.3.141, `devtools` v0.0.57): `apiexplorer.Screen(*Config)` y `schemaview.Screen(*Source)` devuelven un `layout.DevScreen{Permission, Build}`.
- La TUI ya abre el navegador (`app/browser_open.go:24`, `OpenBrowser(port, https)`) y sus secciones pueden declarar atajos (`ShortcutProvider`, `app/headless_tui.go:150-186`).
- El daemon compila el JS con goesm a través de `sitec`, de a un `main` por carpeta (`web/browser/main.go` → `script.js`).

**Para retomar:** leer los skills **master-plan**, **webtyp-app**, **project-layout** y **api-design**. Se prueba en `veltylabs/mjosefa-cms`.

## Preguntas abiertas

Ninguna.

## Decisiones por implementar

| # | Decisión | Dónde se implementa |
|---|---|---|
| D1 (dueño 2026-11-30) | Las herramientas de API y base de datos no van en el `script.js` de la app: se abren desde una opción de la TUI de `webtyp/app`, en una ventana nueva | `app`, `devtools`, `sitec` |
| D2 (P1 A) | **La página la sirve el servidor de la app, solo con `-tags dev`**, en `/_devtools/`, con su propio JS compilado por el daemon desde `webtyp.com/devtools` (`apiexplorer.Screen(apiexplorer.FromServer())`, `schemaview.Screen(schemaview.FromServer())`). Comparte origen con la app: «Probar» usa la sesión del navegador y los permisos `router.ResourceIntrospection` y `erd.ResourceSchema`. Un atajo de la TUI (`ShortcutProvider`) abre esa URL en una ventana nueva | `devtools`, `app`, `sitec` |
| D3 (P2 A) | **«Ver como» (`app.Tools.ViewAs`) se queda dentro de la app, solo con `-tags dev`**, porque cambia la sesión de la propia pestaña. El dueño nunca lo probó: antes de diseñar la ventana se prueba que funcione (fase 0) | `layout`, `devtools` |

## Fases

| Fase | Repo | Qué | Estado |
|---|---|---|---|
| 0 | `mjosefa-cms`, `layout` | Probar «Ver como» en vivo: hoy el `script.js` se compila sin `-tags dev`, así que no aparece (`app/section-build.go:318` pone la etiqueta solo al servidor). Compilar el navegador con `-tags dev` en desarrollo es parte de esta fase; luego, con el menú «Developer tools», elegir un rol y ver que la app cambia lo que muestra | ⬜ |
| 1 | `devtools`, `app`, `sitec` | D2: `docs/PLAN.md` con la puerta de **api-design** (ruta `/_devtools/`, segundo JS en el build de desarrollo, atajo de la TUI) | ⬜ |

## Bloqueos
Ninguno.

## Relación con otras olas
- **DEMO_DEVTOOLS (COMPLETED):** las demos de módulo siguen mostrando las herramientas dentro de la página con `LocalTools`; no cambian aquí.
