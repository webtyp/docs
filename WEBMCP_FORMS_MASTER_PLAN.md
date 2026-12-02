# Asistente de IA en los formularios (WebMCP) — índice de la ola
> **Status:** IN PROGRESS · 2026-12-02 · P1–P18 respondidas (D1–D19); AGENT_TOOLS: diseño aprobado, fases 1–3 publicadas (`model`, `definitioncheck`, `agenttools`, `mcp v0.3.40`, `appkit v0.2.69`); BROWSER_ASSISTANT puede escribir su fase 0. 
> **Para retomar:** este índice + el master de tu dominio. Skills: `master-plan`, `api-design`, `api-harness`, `zero-debt`, `testing`.

**Qué se busca (dueño, 2026-12-02).** Cada módulo **ofrece** qué acciones vale la pena darle a un agente; la app
**elige** cuáles abre (o ninguna; quitarlo es una línea). Un **botón «IA» estándar** abre un panel aparte del
formulario; la primera vez explica qué significa y deja elegir qué puede hacer el agente en esa pantalla. El agente
es un **modelo pequeño en el navegador** (librería JS). Se prueba con **historias de IA** (`IA-<DOMINIO>-<NN>`).
Pantalla de prueba: «Especialidades» (`service_catalog`) en `mjosefa-cms`.

## Preguntas abiertas
Ninguna.

## Decisiones por implementar (comunes a los dos dominios)
| # | Decisión | Dónde se implementa |
|---|---|---|
| D1 (P1) | El agente actúa **por acción del formulario** (agregar / cambiar / borrar); los campos son argumentos | herramientas |
| D2 (P2) | El módulo ofrece en su `Definition` (`OfferedToAgents`, `AgentAsksFirst`, subconjuntos chequeados); la app elige con **una lista** `appkit.App.OpenToAgents` que sirve al navegador y al MCP de servidor; `mcp.Tools{Allowed}` y `ToolNameOf` en la app se borran | herramientas |
| D3 (P3) | La herramienta **llama la misma operación crud** que Guardar, con la sesión y permisos de la persona; no escribe en el formulario | herramientas |
| D4 (P4) | Descripción y esquema salen de los campos (`Label`, `Help`, `Permitted`, opciones), traducidos; cero texto por módulo. Quién lo arma: P13 | herramientas |
| D5 (P5) | Botón «✦ IA» junto a la «i» del encabezado, solo si la pantalla tiene herramientas; **panel lateral no modal**; texto aprobado: «Un asistente de IA puede usar esta pantalla por ti, con tus mismos permisos. Corre en este equipo: lo que escribes no sale a internet.» | asistente |
| D6 (P6) | Lo que la persona activa por pantalla se guarda **en el equipo** | asistente |
| D7 (P7) | Registro con el estándar **`document.modelContext.registerTool`** (+ polyfill); el panel es un agente más (`getTools` / `executeTool`); se registran al entrar a la pantalla y se quitan al salir (`signal`) | herramientas registra; asistente consume |
| D8 (P8, P15) | **wllama** (llama.cpp en el navegador, GGUF): WebGPU cuando el equipo lo tiene y CPU (WASM) si no; se prueba en la máquina del dueño (WebGPU) y en una VM solo CPU | asistente |
| D9 (P9) | Librería JS copiada y fijada en versión dentro del repo que la envuelve; modelo bajado una vez de Hugging Face y en caché del equipo; antes de producción, servido por la app | asistente |
| D10 (P10) | Piezas nuevas: `webtyp/webmcp`, `webtyp/wllama` (D16), `components/assistantpanel` (nombres pasan la prueba del novato en la fase 0 de cada master); AGENT_ECOSYSTEM **en pausa** | ambos |
| D11 (P11) | Historias de IA `IA-<DOMINIO>-<NN>`, archivo `stories/ia_<dominio>_<nn>_<flujo>.go`, sección «Historias de IA» en `docs/TESTS.md`; nivel 1 sin modelo (cada `gotest -stories`), nivel 2 con modelo, pasa con **9/10** | nivel 1 herramientas; nivel 2 asistente |
| D12 | **La costura entre dominios es el estándar WebMCP**, nada más: herramientas registra; asistente solo usa `getTools()`/`executeTool()` y `annotations`. Lectura → `readOnlyHint: true`; `AgentAsksFirst` → `consequentialHint: true`, y el panel pide «¿Confirmas?» ante toda herramienta con esa marca | ambos |
| D15 (P14) | **`webtyp/agent` es el arnés de toda la IA**: se escribe en Go y webtyp lo genera en JS en el cliente (`goesm`). **Arnés ≠ inferencia**: no hay inferencia propia; el modelo corre en una librería JS que implementa los contratos de `llm` (`Decider`, `Client`). El panel solo habla con `agent`. Firmas futuras (`AppGuide`: lo que cada módulo dice de sí; `UserPreferences`: preferencias de la persona) quedan escritas y aprobadas en el diseño, no como interfaces vacías en el código. Sale de la pausa: `agent`, `llm`; sigue en pausa: `decoder`, `nn`, `qwen`, `lfm`, `weights`, `weightsc` | asistente (`agent`, `llm`); herramientas (`webmcp` lado que lee) |
| D16 (P15) | **Un solo modelo normal** (GGUF) hace de decider (`createSystemOne`, sin pensamiento) y de generador de argumentos (`json_schema`); la fase L elige entre Qwen3.5-2B y Qwen3.5-4B con las 36 preguntas de `agenteval/testdata/slm` y las frases IA-CATALOG; meta ≥ 32/36; la memoria en PC de 4 GB se decide al ver los números. Pieza: `webtyp/wllama` (implementa `llm.Decider` y `llm.Client`) | asistente |
| D19 (P18) | **Contexto del agente: cada dueño entrega su pieza, `agent` la junta en cada turno, `agentcontext` la escribe** (un solo formato, probable sin navegador). Va siempre: nombre de la persona y de la app (`view.Session`), fecha y hora, pantalla y módulo actuales con su `Help` (`view.Screen`), herramientas de la pantalla (`webmcp`), la conversación. Aviso de pantalla: contrato `view.ScreenWatcher{ScreenShown(view.Screen)}` que llama el layout, entregado en `layoutapp.Tools.ScreenWatchers`; lo escuchan `webmcp` y el asistente. Futuro, solo firmas en el diseño: `AppGuide`, `UserPreferences`. Los permisos no viajan al modelo; el nombre de la persona solo al modelo local | herramientas: `view` + `layout/app` (fase 4); asistente: `agent` + `agentcontext` (fase 1b) |

## Reparto
| Master | Dominio | Quién | Estado |
|---|---|---|---|
| [AGENT_TOOLS_MASTER_PLAN.md](AGENT_TOOLS_MASTER_PLAN.md) | **Herramientas**: qué se ofrece y abre (`model`, `definitioncheck`, `appkit`, `mcp`, `crud`), registro WebMCP (`webmcp`), historias nivel 1 (`apptest`), integración en `service_catalog` y `mjosefa-cms` | Claude | 🔵 fases 1–6 publicadas (`webmcp v0.0.5`, `apptest v0.0.9`, `service_catalog v0.6.76`); fase I hecha en local, IA-CATALOG-01…05 nivel 1 🟢; espera revisión |
| [BROWSER_ASSISTANT_MASTER_PLAN.md](BROWSER_ASSISTANT_MASTER_PLAN.md) | **Asistente**: modelo en el navegador (`wllama`), botón y panel (`components`), configuración por equipo, laboratorio de medición, historias nivel 2, arnés `agent` (D15) | Antigravity | 🟢 publicadas fases 1–4 (`sitec v0.2.117`, `llm v0.2.6`, `agentcontext v0.3.6`, `wllama v0.0.2`, `agent v1.1.27`, `widget v0.6.57`, `components v0.8.84`, `layout v0.3.147`, `apptest v0.0.8`); pendiente fase L y bandera `devflow` |

**Reglas de trabajo en paralelo (misma máquina, local):**
- Cada agente toca **solo los repos de su master**. Repos compartidos: `view` y `layout` (herramientas: solo el aviso de pantalla, D19 — `view/screen_watcher.go` y su llamada en `layout/app`; asistente: encabezado de `platformd` y fila de `crudview`); `apptest` (herramientas escribe `agent_tools.go`,
  asistente escribe `assistant.go`; nadie toca el archivo del otro) y `mjosefa-cms` (**solo herramientas** lo cambia, incluido
  su `go.mod`; el asistente entrega su pieza con la línea exacta para la app en su master y herramientas la conecta).
- Ninguno publica (`gopush`, tags) hasta que el dueño revise; todo con `replace` locales anotados en cada master.
- Marca de fase `[<Agente> · AAAA-MM-DD HH:MM]` en `Estado` (skill **master-plan**, «Varios agentes»).
- El asistente avanza sin esperar a herramientas: prueba con una herramienta falsa registrada a mano en su demo (D12).
- Integración final (fase I del master de herramientas): las dos piezas en `mjosefa-cms`, IA-CATALOG-01…05 en ambos niveles.

## Bloqueos
- 2026-12-02 · **Resuelto localmente por Antigravity (`apptest/assistant.go` + `components/assistantpanel`, pendiente `gopush`)**: `ExpectAgentCalled` ahora usa `action.Verb()` (`".specialty.update"`) y lee `[data-tool-call]` emitido por `assistantpanel` (`TurnResult.ToolCalls`). Incluye `apptest/session.go` (`FillField` color) en el próximo `gopush`.
- 2026-12-02 · **Resuelto localmente por Antigravity (`js` + `router/security` + `sitec` + `server/httpd` + `app` + `wllama`, verificado en vivo, pendiente `gopush`)**: `js.Script{BlobWorker, CrossOriginIsolated}` → `csp.json` → `httpd` aplica `worker-src 'self' blob:` y COOP/COEP automáticamente solo en apps que importan una librería que lo declara; `wllama` quitó `new Function` y registra política `TrustedScriptURL` acotada a `blob:<origin>/`. Verificado cargando `LFM2-8B-A1B-Q4_0` (4.7 GB, 8 pthreads, 2 RPC workers) en `agenteval` sin errores JS.
- 2026-12-02 · **Heredado de LANGUAGE_SWITCHER (cerrado)**: pasar los textos de UI de `agenteval/ui/` (hoy en español en `ui/words.go` y las pantallas, ~40 con `%s`/`%d`) a claves en inglés + `lang.json`, `langc sync .`, verificar `EN ↔ ES` en vivo con el selector de idioma. Esperar a que Antigravity publique `agenteval` (tiene `seed/demo.go`, `lang.json`, `go.mod`, `lab/artifacts.go` sin commit).

## Relación con otras olas
- **AGENT_ECOSYSTEM** en pausa por D10 (línea en su estado); D15 saca de la pausa `agent` y `llm`. La regla del índice «agentes nunca en `mjosefa-cms`» tiene
  excepción para esta ola (dueño, 2026-12-02).
- **TEST_DOMAIN**: las historias de IA siguen sus D1, D11, D12.
- Trabajo local ajeno en `mjosefa-cms`, `components`, `business_calendar` (días sin atención, orden del menú, `replace` de
  `components` y `business_calendar`): no commitear ni revertir desde esta ola.
