# Orden de ejecución local (historias de mjosefa-cms, offline-first, ficha, recepción y publicación en cascada) — master plan
> **Status:** IN PROGRESS · 2026-12-23 · pasos 100 y 101 publicados · sin dueño: 102–106 (repos que dejaron atrás las cascadas de `model` v0.2.38 y `definitioncheck` v0.0.20), 83b etapa 4 (`H-ENCOUNTER-11`) y 8b · esperan al dueño: P27, P28, P29, P58/P60/P61 (ARCHITECTURE), 🔵 de `webauthn` (107) y 54. **Prioridad del dueño (2026-12-23):** el despliegue continuo tiene su propio plan, [SELFHOST_DEPLOY_MASTER_PLAN.md](SELFHOST_DEPLOY_MASTER_PLAN.md), y va antes que todo lo de este archivo; no se mezcla aquí.

Ordena en un solo flujo **local** los masters activos: `OFFLINE_FIRST`, `FICHA_CLINICA_DOCUMENTOS`, `RECEPCION_VISITAS` (en `cerover/mjosefa-cms/docs/`), `ARCHITECTURE` (D90, D91-sides, D94), `ACCESS_STEP_UP` (F4b/F4c), `ROOM_MAP` y `TEST_DOMAIN` (en `webtyp/docs/`). Aquí no se decide nada: cada paso ejecuta un plan escrito, mide, o publica. Meta: dejar en verde y publicado lo que `mjosefa-cms` consume; su salida a producción vive en `DEMO_EN_LINEA_MASTER_PLAN.md`.

**Para retomar (un solo chat, sin otros agentes, decisión del dueño 2026-12-17).** El chat lee este archivo y ejecuta los pasos en orden, corrigiendo en local sin `docs/PLAN.md` salvo que el paso lo pida. Skills: **project-layout** e **isomorphic-libraries** (sides por carpeta, nunca etiqueta), **testing** («A page test is a story on a static site»), **bug-fix-flow**, **zero-debt**, **codejob** (publicar con `gopush`), **master-plan**. Reglas de tests de página: [GOPUSH_GATES_DESIGN.md](GOPUSH_GATES_DESIGN.md) (D1, D4, D6). Proyecto de prueba: `cerover/mjosefa-cms`, historias con `go test -count=1 -tags stories -run TestStories ./tests/` (Postgres + Chrome headless). Antes de un `gopush`, `pgrep -af gopush`: nunca dos a la vez. El registro de la última cascada de cada repo está en `/tmp/gopush-gate-<repo>.log`. Los `EXEC_*.md` y la skill **local-agents** no se usan en este tramo.

## Preguntas abiertas


**P27 — Cómo lee un Worker de Cloudflare sus secretos ahora que `env` es solo de servidor (paso 100).** Lo que se ve: `goflare-demo` no compila su edge (`env.Get(DemoTokenBinding)` ya no lee `context.env`). La causa: `env` tenía dos versiones por etiqueta `wasm`; la del edge solo la usaba este demo y salió de `env` (D34). Hoy `cloudflare/d1` y `cloudflare/r2` repiten `js.Global().Get("context").Get("env").Get(name)` cada uno. A) Una función en `cloudflare/workers` que lean d1, r2 y las apps; B) el demo copia la línea como d1 y r2. **Recomiendo A**: el runtime es de `cloudflare` (`workers.go` ya lee `context`), y A borra dos copias (**zero-debt** DRY); B suma una tercera.
```go
// hoy (goflare-demo/edge/access.go:33)
func demoToken() string { return env.Get(DemoTokenBinding) }
// A — cloudflare/workers, y d1.NewEdge / r2.NewEdge la usan
func demoToken() string { token, _ := workers.Secret(DemoTokenBinding); return token }
// B — el demo lee el runtime a mano
func demoToken() string { return js.Global().Get("context").Get("env").Get(DemoTokenBinding).String() }
```
Respuesta:

**P28 — Dónde vive el cliente HTTP del navegador y el del servidor (`fetch`, paso 100).** Lo que se ve: `gotest` de `fetch` falla en `sides` (`client_wasm.go`/`client_stdlib.go` con etiqueta). Unos 30 paquetes lo usan desde los dos lados (`rpc.Caller`, `dbsync`, `auth/*`, `mcp`, módulos, `pdf/webworker`). A) La raíz guarda `Request`/`Response` y recibe un `Transport` que pasa el main (`fetchfrontend.Transport{}` en `web/browser`, `fetchbackend.Transport{}` en `web/server` y herramientas), como dice D34; cada consumidor compartido recibe el `Transport` por valor. B) Una sola implementación sobre `net/http`, que en `GOOS=js` ya usa el `fetch` del navegador (Go la trae), y se borra `client_wasm.go`. **Recomiendo A**: es la regla D34 tal cual y deja `net/http` fuera de la página (sitec la rechaza: **isomorphic-libraries**); B es una línea pero mete `net/http` en cada página y sitec la bloquearía. Costo de A: cambia la firma de los ~30 consumidores (un plan por repo). Ejemplo, `rpc/caller.go`:
```go
// hoy
fetch.Post(url).Body(data).Send(done)
// A — el caller recibe el transporte del main
c.transport.Post(url).Body(data).Send(done) // web/browser: rpc.NewCaller(fetchfrontend.Transport{})
// B — sin cambio en el consumidor; fetch usa net/http también en el navegador
fetch.Post(url).Body(data).Send(done)
```
Respuesta:

**P29 — ¿Cuándo se publican los pasos 100b y 102–106?** **master-plan** («Local execution» 3 y 4) pide no publicar hasta que todas las fases pasen y el dueño revise, y luego una sola cascada. A) Una sola publicación al final: `gopush --workspace` tras la revisión del dueño (lleva también el trabajo de otras olas de esos repos). B) Repo por repo apenas queda verde (desbloquea antes, pero cada `gopush` de una librería base dispara su propia cascada de unos 20 min). **Recomiendo A**: es la regla escrita y evita unas 15 cascadas superpuestas. Respuesta:

## Decisiones por implementar

| # | Decisión | Dónde se implementa |
|---|---|---|
| D17 (P17=A) | Las historias que asignan roles prueban el segundo factor de verdad: ACCESS_STEP_UP F2 (passkey en `mjosefa-cms`) y su D3-B (autenticador virtual de Chrome en `devbrowser`/`apptest`) | [ACCESS_STEP_UP_MASTER_PLAN.md](ACCESS_STEP_UP_MASTER_PLAN.md) F2 |

## Fases

**Cerrado (publicado, sin pendientes):** pasos 6 (puerta de historias PR1), 83a (`H-STAFF-02`, `H-CATALOG-02`), 100 (sides) y 101 (worker de PDF que no muere en silencio) — `js` v0.1.14 · `font` v0.0.8 · `pdf` v0.1.64 · `sitec` v0.2.159 · `migrate` v0.1.25 · `server` v0.2.173 · `erd` v0.0.92 · `vectordb` v0.2.42 · `webmcp` v0.0.81 · `env` v0.1.10 · `preferences` v0.0.39 · `device` v0.1.6 · `agentworker` v0.1.97 · `indexdb` v0.7.30 · `keyring` v0.2.15 · `postgres` v0.4.61 · `selfupdate` v0.0.69 · `iam` v0.0.244 · `cash_manager` v0.2.89 · `supply_manager` v0.2.133. Decisiones implementadas y en sus docs: D23, D26 (`backoff`, `device`, `server`, `sse`), D19 (`client_directory`), D24 (`selfupdate restore`), D18 (`iam/config/backend`).

**Trabajo local de otras olas (no tocar, se publica con su ola):** `mjosefa-cms` (11 archivos, 20 `replace`), `clinical_encounter` (14, 35 `replace`), `layout` (41, 4 `replace`), `components` (35, 2 `replace`), `appkit` (9, 1), `business_calendar` (5, 1), `agenteval` (19, 2), `fetch` (2: P28) y `publicsite` (PUBLIC_PRESENCE F6; el dueño: no se publica). Ver cada uno con `git status --short` y `grep -n replace go.mod`.

Marcas: `⬜` por hacer · `🟡` en curso · `✅` hecho · `🔵` puerta del dueño · `🚫` bloqueado · `⏸` espera al dueño.

| Paso | Dep. | Repo(s) | Qué hacer (plan exacto) | Estado |
|---|---|---|---|---|
| **B** | | | **Bloque B — Historias de `mjosefa-cms` en verde** | |
| 83 | — | `clinical_encounter/stories`, `mjosefa-cms` | **Historias de seguridad de `TEST_DOMAIN` (puerta PR1), lo que falta de 83b:** etapa 4 de [PLAN_SECURITY_STORIES_B.md](PLAN_SECURITY_STORIES_B.md), `H-ENCOUNTER-11` (adjuntos y PDF solo para quien atiende hoy). Etapas 1–3 hechas en local (`H-ACCESS-06`, `H-ACCESS-07` en `auth/stories`; `H-DEVICE-01` en `device_manager/stories`). `H-ACCESS-05` espera ACCESS_STEP_UP F2 | 🟡 falta etapa 4 |
| 54 | — | `layout/platformd` | **D9 en escritorio, lo acordado:** sin texto en la cabecera; la burbuja va en el ícono de cada módulo que trabaja sin conexión (`layout.Badged`, `platformd.go:849`) y el estado en palabras solo al pasar el mouse (`title`/`aria-label`) | ⬜ capturas listas (`docs/img/historial-cards-*.png`); falta el plan y la revisión del dueño |
| **C** | | | **Bloque C — Publicación** | |
| 100b | — | `money`, `devtui`, `notify`→`appkit`, `artifacts`→`sitec`, `avatar`, `pdf`, `json`, `binary` | **Etiquetas de plataforma que frenan cascadas (D34).** `money/moneytest/moneytest.go` y `devtui/remote_handler.go`: quitar la etiqueta. `notify/critical_file_log.go` (usa `os`) → `notify/backend/` (consumidor `appkit/backend/security_log_file.go`). `artifacts/build.go` (lo corre `sitec` al construir) → `artifacts/buildassets/` (consumidores `sitec/large.go:13,65`, `sitec/emit_core.go:146`, `sitec/large_internal_test.go:25`). `avatar/css.go` y `reference/svg.go` → `buildassets/` sin etiqueta, como `erd`; `avatar/check.go` según P61. `pdf/tests/browser/css.go` → `pdf/tests/browser/buildassets/css.go`. `json/benchmarks/clients/{stdlib,tinyjson}/main.go`: quitar `//go:build wasm` (si no compilan sin ella, pregunta en ARCHITECTURE). Pools `pool.back.go`/`pool.front.go` de `binary` y `json` según P58. `gotest` verde por repo | ⏸ P60 (si sale A, cada arreglo va con el próximo cambio del repo y este paso solo hace P58/P61), P58, P61 |
| 102 | — | `sse`, `auth`, `devtools` | **`syscall/js` en producción.** `sse/frontend/client.go:4` (+ `frontend/client_test.go:4`, `frontend/reconnect_test.go:4`): `sse` es kit, su `frontend/` se queda; usar `webtyp.com/js`. `auth/devicepermit/frontend/frontend.go:7` y `devtools/frontend/memstats.go:7`: no son kits, su `frontend/` se une a la raíz del paquete (GOPUSH_GATES D4) con `webtyp.com/js`; actualizar consumidores (`grep -rn "devicepermit/frontend\|devtools/frontend" ~/Dev/Project`). `gotest` verde | ⬜ |
| 103 | — | `jsvalue`, `input`, `svg`, `form` | **Tests de página fuera de `tests/browser/` (GOPUSH_GATES D1/D6).** Cambiar solo el import a `webtyp.com/js` convierte `style ❌` en `sides ❌`. Cada test que necesita la página pasa a `tests/browser/` (módulo propio con `apptest`) como historia `apptest.RunStaticSite`, modelo `components/tests/browser`: `jsvalue` `benchmark_test.go` (a `tests/bench_*` si no necesita página) y `jsvalue_test.go`; `input` `tests/placeholder_translate_test.go`; `svg` `tests/uc_sprite_meta_test.go`, `tests/uc_selectsearch_test.go`; `form` los `tests/*.front_test.go` y `tests/setoptions_independent_test.go` (causa probable de su `sides ❌`). `gotest` verde | ⬜ |
| 104 | — | `binary`, `json`, `gocheck`, `view` | **Avisos de `staticcheck`.** `binary`: `codecs_test.go:33,34,62,63` (comparar el `ok`), `codecs_test.go:299` borrar `assertEqualInt`. `json`: borrar `parser.go:609` `captureValue` y `tests/helpers_test.go:181-188` `ptrInt8/16`, `ptrUint8/16/32`; `tests/decode_nested_test.go:12`, `tests/parser_bool_null_test.go:11` → `x := …`. `gocheck/benchmark/weight`: `all_std_strings/main.go:8`, `all_wt_strings/main.go:8` `var n` (si es el sumidero del trabajo medido, usarlo al final de `main`; si no, borrar). `view`: `tests/fetch_test.go:46` → `err := …`. `gotest` verde | ⬜ |
| 105 | — | `sse` | **Un test que prueba a su propio doble.** `tests/mount_test.go:58-63` comprueba que la puerta simulada responde 403 (**zero-debt**); se rompió cuando cambió el doble. Borrar esas líneas: lo de `sse` (la ruta declara `model.AccessAuthenticated`, líneas 54-56) ya está probado; 401 sin sesión / 403 sin permiso es de `server/httpd` (`adapter.go:495`) | ⬜ |
| 106 | — | `devflow` | **El informe de `gopush` esconde la causa.** (1) `go mod tidy failed: failed`: mostrar el stderr de `go mod tidy` (10 fallas del 2026-12-23 sin diagnóstico; repetidas a mano, pasaban). (2) Versión recién etiquetada que el proxy aún no ve (`unknown revision`, `invalid version`): reintentar una vez tras unos segundos. (3) «Behind after failed cascades» lista módulos de `testdata/` (`github.com/test/dep1`…) con la versión repetida ~40 veces y «updated locally» repite `go.mod, go.sum`: excluir `testdata/` y quitar duplicados. Un test por punto en `devflow/tests`; empezar en `devflow/go_workspace_wave.go`, `go_replaces_chain.go` | ⬜ |
| 107 | 100b–106 | `webauthn` 🔵 · `model`, `definitioncheck` | **Publicar y recuperar a los atrasados.** `webauthn` (trabajo de otra ola sin commit; el commit de solo `go.mod` no compila): con el 🔵 del dueño, `go get webtyp.com/await@v0.1.3` (`go.mod:6` sigue en v0.1.2) y `gotest` verde. Luego publicar según P29 y `gopush --cascade-only` en `model` y en `definitioncheck` para subir a `vectordb`, `device_manager`, `room_layout`, `staff_manager`, `service_catalog`, `business_calendar`, `appkit`, `mjosefa-cms`, `appkitc` (quedaron atrás por `go mod tidy` pasajero) y a los arreglados; anotar quién sigue atrás y por qué. Fuera: `goflare-demo` (P27/P28) y `publicsite` (no se publica) | ⏸ P29, 🔵 `webauthn` |
| 8b | — | `components`, `fetch`, `goflare-demo`, planes ejecutados | Lo que queda del `gopush` de `mjosefa-cms` (2026-12-17). (1) `components`: ya sin etiquetas en `*/css.go` ni `assistantpanel/storage_*`; correr `gotest` y revisar los dos tests de cámara que veían una cámara «Live 3840×2160» en Chrome headless (`TestPeripheralCheck_EachDeviceSaysWhetherItIsThere`, `TestPhotoCapture_CameraChangedTellsWhetherItWorks`); se publica con su ola. (2) `fetch`, `goflare-demo`: P27/P28. (3) Borrar los planes ya ejecutados: `webtyp/definitionc/docs/PLAN_NO_ORM_HELPERS.md`, `webtyp/appkit/docs/PLAN_LOCAL_SEALED.md`, `webtyp/storage/docs/PLAN_READ_COLUMNS.md`, `webtyp/schedule/docs/PLAN.md`, `webtyp/selfupdate/docs/PLAN.md`, `webtyp/docs/PLAN_SECURITY_STORIES_A.md`, `veltylabs/iam/docs/PLAN_SIDES.md`, `cerover/modules/appointment_booking/docs/PLAN_UNBLOCK_BOOKING.md`, `cerover/modules/clinical_encounter/docs/PLAN_SERVICE_FORM_SCREEN.md`, `cerover/mjosefa-cms/docs/PLAN_BOX_SIN_CONEXION.md`; quitar la línea `STATUS` de `schedule` en **events-queues-and-alerts** (`schedule` v0.0.4 publicado) y correr `devskills` | ⬜ (1) y (3); ⏸ (2) |
| **D** | | | **Bloque D — Cierre y actualización de masters** | |
| 9 | 8b, 107 | `webtyp/docs`, `cerover/mjosefa-cms/docs` | Actualizar `Status` de este archivo y de los masters consolidados + `MASTER_PLANS.md` con las versiones publicadas | 🚫 espera 8b y 107 |

## Bloqueos

- 2026-12-23 · 100b y 107: esperan P29 (aquí) y P58, P60, P61 ([ARCHITECTURE_MASTER_PLAN.md](ARCHITECTURE_MASTER_PLAN.md)); `webauthn` espera el 🔵 del dueño.
- 2026-12-23 · `auth`, `devtools`, `sse`, `form`, `view` y los demás de 100b–104 no reciben las subidas de las cascadas hasta que su `gotest` pase (`style`/`sides`).

## Relación con otras olas

- ARCHITECTURE: P58 (pools de `binary`/`json`), P59 (bloque base viejo en 92 `AGENTS.md`), P60 (etiquetas viejas dejan repos fuera de las cascadas), P61 (`avatar.Check`) deciden 100b; fila «Etiquetas viejas».
- PUBLIC_PRESENCE: sus cascadas de F6 dejaron atrás a los repos de 100b–107.
- Producción: [DEMO_EN_LINEA_MASTER_PLAN.md](../../cerover/mjosefa-cms/docs/DEMO_EN_LINEA_MASTER_PLAN.md) (instalado con rodeos; su despliegue limpio espera SELFHOST_DEPLOY).
- Seguridad continua: [SECURITY_PENTEST_MASTER_PLAN.md](SECURITY_PENTEST_MASTER_PLAN.md) (D1–D3 cerradas: historias de pentesting `S-*` en `apptest` + `google/mantis` en Docker aislado; sigue P0).
- Quedan fuera (esperan diseño o al dueño): `OFFLINE_FIRST` P15 (`H-SYNC-01`), D5 («abre sin red» sobre build de release) y F6; `FICHA_CLINICA_DOCUMENTOS` F5/F6; `RECEPCION_VISITAS` D11 (impresora 80 mm); `ACCESS_STEP_UP` F2 (D17).
- Defectos de librerías vistos aquí y sin plan (`dom.Log` mudo en el navegador, `appkitc` y `config/services`, `securityevent` sin el campo): [ARCHITECTURE_MASTER_PLAN.md](ARCHITECTURE_MASTER_PLAN.md).
