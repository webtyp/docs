# Destinos de compilación — master plan
> **Status:** CLOSED · 2026-12-07 · las reglas viven en el skill **project-layout** («Sides»); lo que queda está en el plan de cada repo (tabla de abajo); el detalle de las decisiones, en git.

**Qué fue:** que cada binario compile solo lo suyo y que el código de servidor nunca llegue al navegador. Nació de `misitio` (Worker de Cloudflare).

## Cómo quedó (D34 y su aclaración, congeladas)

- **Lados por carpeta e imports, nunca por etiqueta:** la raíz es compartida y lleva también el código de navegador que compila en las dos plataformas; `backend/` = servidor y edge (lo único que se aísla); `frontend/` solo para lo que importa `syscall/js`; `buildassets/` = código que corre mientras `sitec` construye y nunca se entrega (marcador `webtyp.com/buildassets`). Lo generado por `definitionc` va en la raíz.
- **Una sola etiqueta:** `wasm` en el `main.go` de un Web Worker. La página y el edge son JS (`goesm`).
- **El candado:** `sitec.BuildBrowserModule` rechaza un navegador que alcance `net`, `net/http`, `database/sql`, `os/exec`, un paquete `backend` o código de construcción, nombrando la cadena; `os`, `io/fs` y `path/filepath` se rechazan cuando un paquete no estándar los importa directo (`sitec` v0.2.122). `gotest` lista por repo las etiquetas viejas y los imports cruzados (`sides ⚠️ N`).
- **Las ~490 etiquetas viejas** se quitan con el próximo cambio de cada repo, como las traducciones de `langc` (regla en **project-layout**); no hay ola.

## Lo que queda, y dónde vive

| Trabajo | Dónde |
|---|---|
| `appkit/browser` (par `notices`, nombre fuera de los lados). **Pregunta (diseño, contrato público):** el cliente `sse` solo compila en wasm y renombrar `appkit/browser` rompe consumidores nativos (`mjosefa-cms` `config/screens`, `tests/menu_test.go`; plantillas de `appkitc`). A) `appkit/frontend` con `notices.go` importando `sse`: los consumidores nativos se mudan o `sse` cliente compila nativo; C) paquete compartido renombrado (p. ej. `appkit/session`) con `Browser.Notices func() events.Subscriber` que inyecta el `main` generado desde `appkit/frontend`. Recomendado C (D34: lo que difiere por plataforma lo pasa el `main`). | [`appkit/docs/PLAN_SIDES.md`](https://github.com/webtyp/appkit/blob/main/docs/PLAN_SIDES.md) |

**Hecho después del cierre:** D21 limpieza (`layoutscan` sin reglas de etiquetas, acepta `backend/`, `frontend/`, `buildassets/` y `web/webworkers/`); `router/mock` y `router/routertest` pasan a `router/backend/` (simulan un transporte de servidor). D24: no queda etiqueta `browser` (`devflow` la rechaza en pruebas, `sitec` v0.2.125, `goflare` v0.5.121, `lang` v0.1.25 y los 7 módulos); demos `seed.Demo` de `access` v0.0.82 y `alert_manager` v0.1.54.

**Sin objeto:** D22 (un solo compilador de `browser.wasm`): desde FRONTEND_JS la página sale de `goesm` y solo `sitec` compila con TinyGo (Workers). Fase 1 (`goflare` sin versión horneada): hecha. El bloqueo D16 vs D23 lo resolvió ARCHITECTURE D50 (`view.Layout`: `appkit` no importa `layout`).
