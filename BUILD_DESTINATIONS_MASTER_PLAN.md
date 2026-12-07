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
| D24: borrar la etiqueta `browser` (4 herramientas + 7 archivos de prueba de módulos) | [`devflow/docs/PLAN_BROWSER_TAG.md`](https://github.com/webtyp/devflow/blob/main/docs/PLAN_BROWSER_TAG.md) |
| `appkit/browser` (par `notices`, nombre fuera de los lados) | [`appkit/docs/PLAN_SIDES.md`](https://github.com/webtyp/appkit/blob/main/docs/PLAN_SIDES.md) |
| Demo `seed/demo.go` de `alert_manager` | `alert_manager/docs/PLAN.md` (parte 2) |
| Demo `seed.Demo` de `access` (borra `web/browser/main.go`) | [`access/docs/PLAN.md`](https://github.com/webtyp/access/blob/main/docs/PLAN.md) |

**Hecho después del cierre:** D21 limpieza (`layoutscan` sin reglas de etiquetas, acepta `backend/`, `frontend/`, `buildassets/` y `web/webworkers/`); `router/mock` y `router/routertest` pasan a `router/backend/` (simulan un transporte de servidor).

**Sin objeto:** D22 (un solo compilador de `browser.wasm`): desde FRONTEND_JS la página sale de `goesm` y solo `sitec` compila con TinyGo (Workers). Fase 1 (`goflare` sin versión horneada): hecha. El bloqueo D16 vs D23 lo resolvió ARCHITECTURE D50 (`view.Layout`: `appkit` no importa `layout`).
