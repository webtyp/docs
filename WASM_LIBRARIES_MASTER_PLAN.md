# Librerías WASM declaradas — master plan
> **Status:** IN PROGRESS · 2026-11-28 · todo publicado y sin `replace`; solo queda la fase 1d (tests del edge en el entorno workerd existente).

**Para retomar:** leer las skills **wasm**, **framework-map**, **isomorphic-libraries**, **ui-icons**/**ui-images** (precedente de declaración por archivo) y **api-design**. Proyecto de prueba: `veltylabs/mjosefa-cms` (`webtyp dev`).

**Qué pasa hoy:** el navegador (`web/browser`) ya compila a ES Module con `goesm`, pero quedó un segundo camino WASM para el navegador detrás de `WEBTYP_FRONTEND=wasm`. Nadie escribe esa variable: solo la leen `app/client_goesm.go:17` y `sitec/wasm_builder_exec.go:124` (la misma regla en dos repos) y la ponen 3 tests de `sitec`. Efectos visibles: la TUI muestra el selector «Wasm Mode» (Grande stLib / Pequeño tinygo), que compila un `.wasm` que el navegador no usa, y 4 tests de `app` fallan porque prueban ese camino como si fuera el de siempre (`tests/caso1_trio_servido_test.go`, `tests/caso2_artefactos_emparejados_test.go`, `tests/bug_mode_switch_test.go`, `tests/bug_mode_switch_reload_test.go`). Además, un Worker WASM (ej. `pdf.wasm`) solo existe si **la app** crea a mano `web/workers/<nombre>/main.go` (`sitec/workers.go:13`); `webtyp/pdf` trae ese `main` solo como ejemplo (`pdf/examples/worker_pdf/main.go`).

## Preguntas abiertas
Ninguna.

## Decisiones por implementar
| # | Decisión | Dónde se implementa |
|---|---|---|
| D6 (P4) | El edge de `goflare` es **solo JavaScript** (nunca `edge.wasm`; `sitec.NewWasmBuilder` sigue genérico, Go o TinyGo, para otro destino que necesite WASM): se construye ahora el puente `goesm` ↔ Cloudflare en `cloudflare` (un `export default { fetch, scheduled, queue }` que llama al handler Go del módulo `goesm`, sin `binding` WASM) y `goflare` borra todo su camino WASM (D4). | `cloudflare`, `goflare` |
| D5 (P3) | Cada `webworker/main.go` declara su compilador en la etiqueta: `//go:build wasm && tinygo` (TinyGo) o `//go:build wasm && !tinygo` (Go estándar); sin ella, o si admite ambos, `sitec` falla mostrando las dos líneas. `sitec` compila con ese compilador y llama `js.WebWorker(nombre, url, js.RuntimeTinyGo | js.RuntimeGo)`; se borra el estado global `js.SetRuntime` (`wasm_exec_go.js` se queda). TinyGo: variante plana + `.simd` en release (`simdTargetJSON`). Go: hoy sin SIMD para wasm (Go 1.27.3: `GOWASM` = satconv, signext), un solo binario al que apuntan los dos scripts. | `js`, `sitec`, skill **wasm** |
| D4 | El edge (`web/edge`, `goflare`) **tampoco** es WASM: Go tipado compilado a JS con `goesm`, siempre. Se borra `WEBTYP_EDGE` (`goflare/edge_goesm.go:14`), `wasm.go`, el pegamento `wasm_exec` de `javascripts.go`, la subida de `edge.wasm` (`cloudflare.go:216`, `:328`) y lo que mide `edge.wasm` (`size.go`, comando `size` de `run.go:207`). El único WASM del ecosistema son los Web Workers (D2, D3). | `goflare`, skills **wasm**, **app-rest-edge**, **framework-map** |
| D3 (P2) | La carpeta del binario se llama **`webworker/`**: en una librería `pdf/webworker/main.go`; en una app, `web/workers/<nombre>/` se renombra a **`web/webworkers/<nombre>/`** (`sitec.WorkersDir`, sus tests y docs, `agenteval/web/workers/agent`). «Worker» a secas queda solo para Cloudflare (`web/edge`). | `sitec`, `pdf`, `app`, `agenteval`, skills **wasm**, **project-layout** |
| D2 (P1) | Una librería con Worker trae su propio binario en una carpeta `webworker/` con `main.go` (`//go:build wasm`, D3); `sitec` lo detecta si la librería está en el grafo de `reach.go` y compila `<librería>.wasm` + `<librería>.worker.js` con el pegamento de TinyGo; la app no escribe nada. Nombre del Worker = último elemento de la ruta del módulo; dos iguales → error que nombra ambas. El `gotest` de la librería compila ese `main` para WASM. | `sitec`, `pdf`, `app`, skill **wasm** |
| D1 | `web/browser` va **siempre** por `goesm`: se borra `WEBTYP_FRONTEND` (en `app` y `sitec`), el pegamento `wasm_exec` del navegador (`SyncJSRuntime`, `OnWasmExecChange`), el selector «Wasm Mode» L/M/S de la TUI y los 4 tests de `app` que prueban ese camino; `goesm` recibe sus propios tests (sirve el HTML y `script.js` como módulo con SRI). El WASM de TinyGo queda solo para Workers declarados por librerías (P1) o por la app (`web/workers/`). | `sitec`, `app`, skills **wasm**, **framework-map**, **project-layout**, **isomorphic-libraries** |

## Fases
Cerrado (publicado, sin pendientes): `fmt v1.0.4` (ya estaba) · `router v0.5.10` · `js v0.1.8` · `sitec v0.2.107` (incluye el arreglo de `web/public`, fase 1e) · `cloudflare v0.0.90` · `goflare v0.5.79` · `pdf v0.1.48` · `devflow v0.4.207` · `app v0.8.42` (incluye el trabajo de FRONTEND_JS y el arreglo de `TestShutdown`: un demonio que se apaga lo dice antes de validar la ruta) · `agenteval v0.4.111` (deps `server` v0.2.144, `mcp` v0.3.36) · skills reescritas sin STATUS en `devskills v0.0.80` (**wasm**, **agents-md** bloque base, **project-layout**, **app-rest-edge**, **framework-map**, **isomorphic-libraries**; cada `AGENTS.md` se refresca con el bloque nuevo antes de su próximo despacho, regla de **agents-md**). Las cascadas dejaron fallando, por causas propias y ajenas a esta ola: `pharmacy_manager`, `network_manager`, `gorelease`, `auth/tests` (estilo), `agentworker` (U1000), `goflare-demo` (`sqlite` v0.3.26), `mjosefa-cote` (tests con la API vieja de `avatar`).

| Fase | Repo | Qué | Estado |
|---|---|---|---|
| 1d | `cloudflare`, `goflare` | Los tests del edge corren en el **único** entorno workerd que ya existe: `cloudflare/tests/d1docker/` (Miniflare 4 en Docker, imagen `webtyp-d1-conformance`), ampliado — nunca uno nuevo. Agregar ahí el caso «edge real»: compilar un edge con `goesm`, subir `edge.js`+`app.js` y comprobar 200/404/`x-goflare`, instancia reutilizada y fallo con nombre si `main` no registra handler (lo probado a mano en el scratchpad); revisar qué tests de `goflare` simulan Cloudflare con fakes y pasarlos ahí; el nombre `d1docker` queda corto y se decide al implementar | 🔵 pendiente |

## Bloqueos
- 2026-11-28 · `mjosefa-cms/web/public` (y seguramente otras apps) conserva un `browser.wasm` de la era WASM que nadie sirve: borrarlo a mano.

## Relación con otras olas
- Sucede a FRONTEND_JS (cerrada 2026-11-27 en `MASTER_PLANS.md`), que dejó el opt-out que D1 elimina.
- `WASM_SIZE_MASTER_PLAN.md` mide `browser.wasm`, que con D1 ya no existe (publicado): su alcance queda obsoleto y hay que revisarlo.
