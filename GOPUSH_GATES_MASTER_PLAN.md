# Librerías sin etiquetas `wasm`/`!wasm` ni `frontend/` (gates de `gopush`) — master plan
> **Status:** PENDING · 2026-12-21 · D1–D8 cerradas, sin preguntas; fases 2 y 6 🟢 local, la 1 casi (falta el test de consumo de D1); listas: 3, 5 y 7. Publicar en cascada `devflow` → `time`/`apptest`.

**Para retomar:** skills **project-layout** («Sides»), **isomorphic-libraries**, **wasm**, **testing** («Frontend/backend testing pattern»), **api-design**, **api-harness**, **zero-debt**. Repos: `devflow` (reglas `sides`/`style` y pases de `gotest`), `apptest`, `time`, `components`, `pdf`, `wasmbrowsertest` (de salida).

## Qué pasa hoy (verificado 2026-12-21, leyendo el código)

1. **`gopush` no publica `time` ni `components`.** `time`: `style ❌ sides ❌` (`frontWasm.go`/`backStlib.go` con `//go:build wasm`/`!wasm`; `frontWasm.go:6` importa `syscall/js`). `components`: `style ❌` (32 `*_wasm_test.go` importan `syscall/js`) y `wasm ❌` (`Go program has already exited` solo en la corrida completa).
2. **El pase de navegador de `gotest` lo enciende la etiqueta.** `devflow/gotest.go:1334` (`ShouldEnableWasm`) lo activa solo si un `_test.go` compila para `js/wasm` y no en nativo, o si hay `frontend/` (`gotest.go:156`). `sides` no mira los `_test.go` (`devflow/sides.go:79`). Quitar la etiqueta sin D1 apaga Chrome en silencio: los tests DOM correrían contra los stubs de `js/value_nowasm.go` (todo `undefined`) y `gotest` quedaría verde.
3. **`components`:** 36 tests `wasm` (≈27 paquete externo, ≈9 interno, p. ej. `busybar` lee `b.shown`) y 48 `!wasm` (comparan el HTML de `Render().String()` en nativo).
4. **El pase de navegador no usa el compilador de producción.** `wasmbrowsertest` es un `go test -exec`: recibe un `.wasm` que **ya compiló** el toolchain de Go. Para TinyGo descarta ese binario y recompila desde el código (`wasmbrowsertest/tinygo.go:22`): el ejecutor ya decide compiladores. `goesm` no sabe compilar un paquete de test (solo `main`; su suite de conformidad corre programas en Node). Solo las historias (`stories/`, `apptest`) prueban el JS que se entrega.
5. **Inventario** (producción con etiqueta `wasm`, sin `webworker/main.go`): `dom` 18 y `js` 9 (permitidos), `agenteval` 16, `cloudflare` 12, `lang` 7, `crypto` 6, `goflare-demo` 6, `fetch` 5, `imagemin` 5, `json` 4, `avatar` 3, `goesm` 3, `wllama` 3, `time` 2 y otros 15 repos con 1–2. Carpetas `frontend/`: `agentworker`, `appkit`, `auth`, `dbsync`, `device`, `devtools`, `keyring`, `pdf`, `pwa`, `sse`, `webauthn`, `webmcp`.

## Preguntas abiertas

Ninguna.

## Decisiones por implementar
| # | Decisión | Dónde se implementa |
|---|---|---|
| D1 (P1) | **Los tests que necesitan una página viven en `tests/browser/`**, un módulo propio (`go.mod`) de tests nativos que abren Chrome con `apptest` (D6). Ninguna etiqueta `wasm`/`!wasm` en ningún `_test.go`: `sides` las reporta como `sides ⚠️ N` y el próximo cambio a ese repo las limpia (misma regla vigente que para producción, D3); un archivo nuevo nunca agrega una. Test de consumo: un test DOM fuera de `tests/browser/` **no** puede pasar verde en silencio | `devflow`, `components`, skills **testing** y **project-layout** |
| D2 (P3) | **`time` es un puente de plataforma**, como `js` y `dom`: entra a la lista permitida de `sides` (`isBrowserBaseModule`), conserva su par de archivos y solo cambia `syscall/js` → `webtyp.com/js` | `devflow`, `time`, skill **project-layout** |
| D3 (P4) | **Alcance de esta ola:** solo lo que bloquea `gopush` (`devflow`, `time`, `components`) más D4. La lista cerrada de puentes es `js`, `dom`, `time`; los demás repos del inventario limpian sus etiquetas con su próximo cambio (`sides ⚠️ N`, regla vigente) | `devflow`, skill **project-layout** |
| D5 (P2, reducida por D6) | **No se construye ningún ejecutor nuevo:** sin `goesm test -c` y sin renombrar `wasmbrowsertest`. El pase dentro de la página de `gotest` (`ShouldEnableWasm` + `wasmbrowsertest`) queda congelado, solo para los repos que todavía tienen tests con etiqueta `wasm`, y **se borra junto con el último**: `wasmbrowsertest` (el repo), el pase de `gotest` y `gotest_tinygo.go`. Mientras tanto no se mejora (tampoco la compilación doble de TinyGo), porque está de salida | `devflow`, `wasmbrowsertest`, skills **testing**, **wasm** |
| D6 (P7) | **`apptest` es la única forma de probar en el navegador**, también para librerías: nueva entrada sin servidor ni base de datos (D8: `RunStaticSite`). Compila la página de prueba `tests/browser/web/browser/main.go` y sus Workers con `sitec` (igual que en producción) y maneja Chrome desde afuera, como una persona. Sus historias no usan genéricos (D8) | `apptest`, skills **testing**, **framework-map** |
| D7 (P6) | **Una suite, cada entorno, contra la pieza real:** `pdf` corre `document/conformance` en nativo (motor del servidor) y en `tests/browser/` con la `apptest.RunStaticSite` (D6, D8) contra `pdf/frontend.Engine` → Worker TinyGo real compilado por `sitec`; un `document.Engine` del test lleva cada documento a la página con `Session.CallPageFunction`. `gotest` falla si una librería con `webworker/main.go` no tiene `tests/browser/`; se borra `webworker_build_test.go`. Regla en **testing** («One suite, every runtime») | `apptest`, `pdf`, `devflow`, skill **testing** |
| D8 (P8) | **`apptest.RunStaticSite(t, root, stories ...SiteStory)`** devuelve `*RunningSite`, que solo tiene `NewSession` y `NewSessionOnAnotherDevice` (sin `StopServer`, `RestartServer`, `DatabaseURL` ni `DoRawRequest`: pedir servidor donde no lo hay no compila). Historias: `apptest.SiteStory{ID, Says, Run: func(site *RunningSite)}`, sin genéricos. `Session.CallPageFunction(name, input)` para llamar una función que expone la página | `apptest`, skills **testing**, **framework-map** |
| D4 (P5) | **`frontend/` se une a la raíz en toda librería**; solo `appkit` la conserva porque compone el binario del navegador. Una fase por repo, después de D1 (sus tests pasan a `tests/browser/`) | 11 repos de la fase 5, skills **project-layout**, **isomorphic-libraries**, **wasm** |

## Fases
| Fase | Repo | Qué | Estado |
|---|---|---|---|
| 1 | `devflow`, skills | 🟢 local: `time` en la lista de puentes (`sides.go`), avisos `sides ⚠️ N` para tests con etiqueta `wasm` (`TestTagNotices`, no fallan) y pase «browser tests» sobre `tests/browser/` (`gotest_site.go`); skills **testing**, **project-layout**, **framework-map** actualizadas. **Falta:** el test de consumo de D1 (un test DOM sin etiqueta fuera de `tests/browser/` no debe pasar verde en silencio: hoy corre contra los stubs de `js` y pasa). Verificado: `gotest` de `devflow` en verde | 🟡 casi |
| 2 | `time` | 🟢 local: `frontWasm.go` usa `webtyp.com/js`; `go.mod` suma `webtyp.com/js`. Verificado con el `gotest` de `devflow` local: `style ✅ wasm ✅`, sin `sides ❌`. Sus tests con etiqueta `wasm` siguen (avisos, D1); `gopush` espera publicar `devflow` | 🟢 local |
| 3 | `components` | 🟢 local la parte que bloqueaba `gopush`: los 31 archivos pasan de `syscall/js` a `webtyp.com/js` (`style ✅`). **Falta (3b):** mover los 36 tests de página (≈3 300 líneas, 108 tests) a historias de `tests/browser/` — reescritos para comprobar lo que se ve, con una página de prueba por componente — y recién entonces quitar `!wasm` de los 48 nativos (hoy comparten nombres con los `wasm`, así que quitarla antes no compila). Hoy son 84 avisos `sides ⚠️ 84`, que no fallan | 🟢 local · 3b pendiente |
| 4 | `components` | `Go program has already exited`: intermitente, 1 fallo en 12 corridas de `gotest` (las otras 11 en verde, incluida la corrida completa). Sin reproducción no hay causa; se vigila. Desaparece con 3b, porque el pase `wasmbrowsertest` deja de tener tests en `components` | vigilar |
| 5 | `agentworker`, `auth`, `dbsync`, `device`, `devtools`, `keyring`, `pdf`, `pwa`, `sse`, `webauthn`, `webmcp` | D4: unir `frontend/` en la raíz; tests de página a `tests/browser/` | tras fase 1 |
| 6 | `apptest` | 🟢 local: `site.go` (`RunStaticSite`, `RunningSite`, `SiteStory`, `Session.CallPageFunction`), prueba de consumo `site_test.go` (compila un sitio con `goesm`, abre Chrome y llama a la función de la página) y README; `gotest` en verde. **Falta:** que `RunStaticSite` sirva los Workers (`pdf.wasm`) — se comprueba en la fase 7 | 🟢 local |
| 7 | `pdf`, `devflow`, skill **testing** | D7 | tras fase 6 |
| 8 | `wasmbrowsertest`, `devflow` | D5: cuando ya no quede ningún test con etiqueta `wasm` en el ecosistema, borrar el repo, el pase dentro de la página y `gotest_tinygo.go` | al final (cuenta `sides ⚠️`) |

Verificación por fase: `gotest` y `gopush` en verde **y** la salida muestra que `tests/browser/` corrió en Chrome. Un verde sin esa corrida cuenta como fallo.

## Bloqueos
Ninguno.

## Relación con otras olas
- `WASM_LIBRARIES_MASTER_PLAN.md`: fijó `goesm` para la página y WASM solo en Web Workers (D1–D5); esta ola aplica la regla a tests y librerías.
- `STDLIB_MIGRATION_MASTER_PLAN.md` / `CODE_GUARD_MASTER_PLAN.md`: tocan `fmt`/`json`; D3 los deja fuera de la lista de puentes.
- `TEST_DOMAIN_MASTER_PLAN.md`, `SECURITY_MITIGATION_MASTER_PLAN.md`: nombran `wasmbrowsertest`; se actualizan en la fase 8.
