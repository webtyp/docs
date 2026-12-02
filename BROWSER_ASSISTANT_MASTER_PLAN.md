# Asistente de IA en el navegador (modelo, botón y panel) — master plan
> **Status:** IN PROGRESS · 2026-12-02 · fases 0 🔵, 1 (`wllama v0.0.2`, `sitec v0.2.117`), 1b (`llm v0.2.6`, `agentcontext v0.3.6`, `agent v1.1.27`), 2 (`components v0.8.84`), 3 (`widget v0.6.57`, `layout v0.3.147`) y `apptest v0.0.8` **publicadas en cascada**; **pendiente: fase L (medición WebGPU/CPU de Qwen3.5-2B vs 4B) y bandera `gotest` en `devflow`**. Dueño de ejecución: **Antigravity**.
> **Para retomar:** índice [WEBMCP_FORMS_MASTER_PLAN.md](WEBMCP_FORMS_MASTER_PLAN.md) (D1–D12 y reglas de trabajo en paralelo). Skills: `api-design`, `api-harness`, `zero-debt`, `components`, `widget-styling`, `ui-consistency`, `dom-elements`, `translations`, `testing`, `secrets`. Trabaja en local en esta máquina; no toques `mjosefa-cms` (lo integra AGENT_TOOLS).

**Este dominio.** Todo lo que la persona ve y lo que corre el modelo: un **botón «✦ IA»** estándar junto a la «i» del
encabezado, que aparece solo si la pantalla tiene herramientas registradas; un **panel lateral no modal** con el
paso de configuración (qué puede hacer el agente en esta pantalla, guardado en el equipo) y la conversación; la
**confirmación** antes de toda herramienta con `consequentialHint`; y el **modelo en el navegador** con
wllama (llama.cpp, GGUF), WebGPU si existe y CPU (WASM) si no; un solo modelo decide y escribe argumentos (D16).
**No** es de este dominio: qué herramientas existen, sus descripciones y su registro (→ [AGENT_TOOLS](AGENT_TOOLS_MASTER_PLAN.md)).

**La costura (D12 del índice) — lo único que usas del otro dominio:** el estándar WebMCP.
`document.modelContext.getTools()` lista las herramientas de la pantalla abierta (evento `toolchange` cuando cambian);
`executeTool(tool, input)` las ejecuta; `annotations.readOnlyHint` = solo lee; `annotations.consequentialHint` =
pedir «¿Confirmas?» antes. Mientras AGENT_TOOLS no termine, tu demo registra **herramientas falsas** a mano con
el mismo nombre que tendrán: `service_catalog.specialty.create|read|update|delete`.

**Referencias leídas 2026-12-02:** [spec WebMCP](https://webmachinelearning.github.io/webmcp/) (borrador; `document.modelContext`,
no `navigator.modelContext`; la confirmación de la persona **no está definida**: la pone el panel) · [README](https://github.com/webmachinelearning/webmcp)
(agentes en la página con `getTools()`/`executeTool()`) · [estado](https://github.com/webmachinelearning/webmcp/blob/main/implementation-status.md)
(Chrome 149/Edge 150 origin trial; `about:flags#enable-webmcp-testing`; polyfill `@w3c/webmcp-polyfill`) ·
[wllama](https://github.com/ngxson/wllama) (D16: GGUF; WebGPU automático, CPU WASM SIMD; `createSystemOne({state, questions})` da probabilidad por opción, [demo](https://github.com/ngxson/wllama/blob/master/examples/decision/index.html); `response_format: json_schema`, `grammar`, `reasoning`/`chat_template_kwargs` en [tipos](https://raw.githubusercontent.com/ngxson/wllama/refs/heads/master/src/types/types.ts); **comportamiento en el navegador sin verificar**: lo primero de la fase 1).
`docs/Implementación Web-MCP en Navegador.md` es investigación vieja: `requestUserInteraction` y `modelContextTesting` **no existen** en la spec actual.

**Diseño aprobado (D5):** hoy ![hoy](img/webmcp-forms-1-hoy.png) · primera vez ![configurar](img/webmcp-forms-2-configurar.png) ·
conversando ![conversar](img/webmcp-forms-3-conversar.png). Texto: «Un asistente de IA puede usar esta pantalla por ti,
con tus mismos permisos. Corre en este equipo: lo que escribes no sale a internet.»

## Preguntas abiertas
Ninguna.

## Decisiones por implementar
D5, D6, D8, D9, D10 (piezas `wllama`, `components/assistantpanel`), D15, D16, D19, D11 (nivel 2, 9/10) y D12 del índice, más:
| # | Decisión | Dónde se implementa |
|---|---|---|
| D14 (P12) | **El agente no escribe en el formulario.** Mientras piensa: tres puntos en el panel. Al terminar: tarjeta «Pediatría · color: azul → verde» con botón «Ver» (abre el registro en el formulario). La fila cambiada se desplaza a la vista y queda «recién cambiada» 1,5 s; con `prefers-reduced-motion`, solo contorno. Vale para **todo** cambio que no hizo esta persona (otra sesión o el agente). Razón: escribir en el formulario pisaría lo no guardado de la persona y sería un segundo camino de guardar | fases 2 y 3 |

## Fases
| Fase | Repo | Qué | Estado |
|---|---|---|---|
| 0 | `webtyp/docs` | `BROWSER_ASSISTANT_DESIGN.md`: gate de **api-design** (prior art con enlaces, prueba del novato, ledger, dónde va, qué borra) para `wllama`, `assistantpanel`, el estado de fila de D14 y cómo la app entrega la pieza armada (regla 9 de **api-harness**: sin campo `nil`, la línea se borra y no queda nada en el bundle); ecosystem search (`agent`, `agentworker`, `chatview`, `bubblethread`, `composebar`, `opfs`, `js`) | 🔵 alineado con D17–D19 y `AGENT_TOOLS_DESIGN.md` (`webtyp/docs/BROWSER_ASSISTANT_DESIGN.md`) |
| 1 | pieza del modelo (nuevo, `gonew … --owner webtyp`; `webtyp/wllama`, D16) | librería JS copiada y fijada en versión; implementa `llm.Decider` y `llm.Client`; elige WebGPU si existe, si no CPU; baja el modelo una vez y lo deja en caché del equipo (avance de descarga); conversación con herramientas leídas de `getTools()`; demo propia con herramientas falsas | cerrada `wllama v0.0.2` · `sitec v0.2.117` (`RenderJS` + `ArtifactSources` en librerías) |
| L | pieza del modelo | Medir (D16: Qwen3.5-2B y Qwen3.5-4B, el mismo modelo como decider y generador; las 36 preguntas de `agenteval/testdata/slm` + frases IA-CATALOG) en la máquina del dueño (WebGPU) y en una VM solo CPU: tamaño de descarga, memoria de la pestaña, tiempo por respuesta, aciertos con las frases de IA-CATALOG-01…03; tabla en `docs/PERFORMANCE.md` de la pieza | 🔴 tras 1 |
| 1b | `agent`, `llm`, `agentcontext` | arnés (D15); contexto de cada turno según D19 del índice (persona, app, hora, pantalla y su ayuda, herramientas; el asistente escucha `view.ScreenWatcher`): versión de `agent` que corre en el cliente (generado a JS por `goesm`), turno con `llm.Decider` + `llm.Client` de la pieza del modelo, confirmación con `consequentialHint`, herramientas de la pantalla vía el lado lector de `webmcp`; firmas `AppGuide`/`UserPreferences` solo en el diseño | cerrada `llm v0.2.6` · `agentcontext v0.3.6` · `agent v1.1.27` |
| 2 | `components` (`assistantpanel`) | botón + panel + configuración por pantalla (guardada en el equipo, D6) + conversación (`bubblethread`, `composebar`) + confirmación con `consequentialHint` + tarjeta de resultado (D14); registro en `components/conformance_test.go`; pruebas de comportamiento | cerrada `components v0.8.84` |
| 3 | `layout`, `widget` | lugar del botón en el encabezado de `platformd` (junto a la «i»); fila «recién cambiada» en `crudview` (D14) | cerrada `widget v0.6.57` · `layout v0.3.147` |
| 4 | `apptest` (`assistant.go`), `devflow` | `AskAssistant(texto)`, `ExpectAgentCalled(def, acción)`; nivel 2 corre N=10 y pasa con 9/10; bandera de `gotest` para el nivel 2 (lento) | 🟡 parcial: `apptest v0.0.8` publicado; falta bandera en `devflow` (`gotest`) |
| E | — | Entregar a AGENT_TOOLS, en este master, la línea exacta que la app agrega en `web/browser` (o `config`) para tener el asistente, y la lista de `replace` que necesita | 🟡 preliminar lista en [BROWSER_ASSISTANT_DESIGN.md](BROWSER_ASSISTANT_DESIGN.md) §2.6 (`tools.Assistant = …`); cierra tras fase L y `devflow` |

**Historias de IA de este dominio (nivel 2, con modelo, 9/10):** IA-CATALOG-01 «Cambia el color de Pediatría a verde» ·
02 «Agrega la especialidad Kinesiología con código KI» · 03 «Borra Nutrición» → pide confirmación; con «No» no borra.

## Trabajo local sin commit
Ninguno (todo publicado sin `replace` locales).

## Bloqueos
- Ninguno.

## Relación con otras olas
- AGENT_ECOSYSTEM en pausa (D10); `agent` y `llm` vuelven como arnés y contratos (D15 del índice). Su experiencia sirve (memoria en equipos de 4 GB, D25; `llm/docs/EFFICIENT_SLM.md`).
- Repo compartido `apptest`: aquí solo `assistant.go`. `mjosefa-cms` lo toca solo AGENT_TOOLS.
