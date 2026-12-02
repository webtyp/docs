# Herramientas para agentes (qué se ofrece, qué se abre, cómo se registra) — master plan
> **Status:** IN PROGRESS · 2026-12-02 · fases 1–4 publicadas (`webmcp` registra en `document.modelContext`; `agent` lee sus herramientas como `llm.ToolDef`, D22); fases 5 y 6 publicadas (`apptest` `CallAgentTool`; `service_catalog` ofrece especialidades e IA-CATALOG-01/02/03/05); espera **P23** (historia 04) y sigue fase I (`mjosefa-cms`). `mjosefa-cms` (fase I) aún usa `mcp.Tools{Allowed}`: se cambia al integrar. Dueño de ejecución: **Claude**.
> **Para retomar:** índice [WEBMCP_FORMS_MASTER_PLAN.md](WEBMCP_FORMS_MASTER_PLAN.md) (D1–D12 y reglas de trabajo en paralelo). Skills: `api-design`, `api-harness`, `zero-debt`, `testing`, `isomorphic-libraries`, `form-codegen`. Probar en `mjosefa-cms` (`https://localhost:8080/#service_catalog.specialties`).

**Este dominio.** Que un módulo diga qué acciones ofrece a un agente, que la app elija cuáles abre, que cada acción
llegue al agente con un nombre, una descripción y un esquema que un modelo pequeño entienda, y que la pantalla las
registre en `document.modelContext` (WebMCP) mientras está abierta. Termina integrando todo en `mjosefa-cms`.
**No** es de este dominio: el modelo, el botón, el panel, la confirmación en pantalla (→ [BROWSER_ASSISTANT](BROWSER_ASSISTANT_MASTER_PLAN.md)).

**Lo que existe hoy (publicado 2026-12-02):** un módulo ofrece con `OfferedToAgents`/`AgentAsksFirst` (`model`, chequeado por
`definitioncheck`); la app abre con `appkit.App.OpenToAgents`; `appkit/backend/agents.go` arma cada herramienta con
`agenttools.For` y la entrega a `mcp.Tools{}`; cada llamada corre por `crud` con el permiso de la persona (`permittedCaller`).
Probado en `appkit/tests/kit_test.go` (`TestMount_AgentsSeeWhatTheAppOpened`, `TestMount_AgentToolNeedsThePersonsPermission`).

## Preguntas abiertas
**P23 — «Sin permiso» le llega al agente como jerga.** Lo que se ve: si la persona no tiene permiso, el agente recibe
`rpc: 403 forbidden` y se lo repite así a la persona; la historia IA-CATALOG-04 no tiene una frase clara que comprobar. Causa:
`model.ErrorKind` (`model/error.go:7-20`) no tiene «sin permiso»: `router.KindOfStatus(403)` da `ErrorInternal` (`router/problem.go:8-16`),
así que `agenttools` no puede distinguirlo sin conocer HTTP.
```go
// A: model suma ErrorForbidden ↔ 403 en router; agenttools.Run traduce:
if model.KindOf(err) == model.ErrorForbidden { done("", fmt.Err(errNoPermission, …)) } // «No tienes permiso para cambiar especialidad; pídelo a un administrador.»
// B: agenttools mira err.(*rpc.Error).Status == 403 → importa el transporte del navegador (rompe D20: agenttools sin protocolo)
// C: la historia comprueba ExpectRefused("403") → la persona sigue leyendo jerga
```
**Recomiendo A.** Acoplamiento: cada pieza conoce solo `model`; DRY: el servidor y el navegador ya clasifican con `KindOf`, y la pantalla
también podría usarlo; Cero deuda: B y C dejan la jerga o atan `agenttools` a HTTP. Toca `model` y `router` (contrato). Respuesta:

## Decisiones por implementar
D1–D4, D7 (registro), D11 (nivel 1) y D12 del índice, más:
| # | Decisión | Dónde se implementa |
|---|---|---|
| D13 (P13) | **`mcp.ToolFor(op, &def)`** arma la herramienta completa (nombre, descripción y JSON Schema desde `Label`/`Help`/`Permitted`/opciones, traducidos; anotaciones D12); la usan el MCP de servidor y `webmcp`; las herramientas dejan de usar el texto `"Read specialty"` de `crud` (que se queda: lo lee el listado de rutas de `server/httpd`). Razón: el formato de herramienta es del protocolo y `mcp` ya arma el esquema (`mcp/tool_schema.go`); `crud` y `model` no cargan un formato que solo usan agentes | fase 2 |
| D17 (P16) | **El agente dice cuál registro con lo que dijo la persona**: argumento `which` («Pediatría», «pe»); se resuelve con la búsqueda de texto de la entidad (`crud.ReadArgs{Search}`): 1 resultado → actúa; 0 o varios → no cambia nada y responde «¿Cuál? …» | fases 2 y 4 |
| D20 (P19) | **Repo nuevo `webtyp/agenttools`** (una entidad vista por un agente: `agenttools.For(op, &def, appModules)`, `tool.Run(input, caller, done)`); no conoce ningún protocolo; `mcp` queda solo protocolo (y en fase 3 deja de importar `crud`); `appkit` lo conecta al MCP de servidor, `webmcp` al navegador. Reemplaza el «dónde» de D13 | fases 2–4 |
| D21 (P21) | **La app abre, `appkit` arma, `mcp` publica:** `appkit.App.OpenToAgents []*model.Definition`; `appkit/backend` arma cada `mcp.Tool` con `agenttools.For` y ejecuta `Run` sobre `crud.LoopbackActingAs` con permiso por llamada; `backend.Agents.MountTools(r, name, authorize, tools []mcp.Tool)`; `mcp.Tool.Args` → `InputSchema` (`mcp.SchemaOf(&X{})` en `devbrowser`/`devflow`); se borran `HarvestOps`, `Tools{Allowed}`, `ToolName(Of)` y el import de `crud` en `mcp` | fase 3 |
| D18 (P17) | **Valores de otra tabla por nombre** (`Options`, `Ref`: «verde» → id de `palette`), con el mismo buscador de D17; si la tabla tiene ≤ 20 filas, la descripción del campo lista los nombres actuales (solo ayuda; un solo camino) | fases 2 y 4 |

## Fases
Cerrado (publicado, sin pendientes): `model v0.2.28` · `definitioncheck v0.0.11` (fase 1) · `agenttools v0.0.2` (fase 2, D20) · fase 3 (D21): `mcp v0.3.40` (solo protocolo: `Tool.InputSchema`/`Destructive`, `SchemaOf`, `Tools{}.MountTools(…, tools)`; sin `HarvestOps`, `ToolNameOf`, `NewCaller` ni `crud`) · `devbrowser v0.6.33` · `devflow v0.4.231` · `appkit v0.2.69` (`App.OpenToAgents`, `AgentOperations()`; herramientas con permiso de la persona por llamada) · `appkitc v0.0.61` · `devskills v0.0.102` · fase 4 (D19): `view v0.6.101` (`ScreenWatcher`) · `layout v0.3.148` (`Tools.ScreenWatchers`) · `webmcp v0.0.2` (registro con `AbortController` por pantalla, polyfill `@w3c/webmcp-polyfill` 0.2.1 fijado, lado lector `Available`/`Run`; prueba wasm `TestScreenShown_RegistersInModelContextAndWithdraws`) · fase 4b (D22, un solo tipo de herramienta): `llm v0.2.7` (`ToolDef.ReadOnly`/`AsksFirst`) · `agenttools v0.0.3` (embebe `llm.ToolDef`) · `agent v1.1.28` (`ToolSource` lee `[]llm.ToolDef`; sin `ScreenTool`) · `webmcp v0.0.3` · fase 5: `webmcp v0.0.4` (`execute` responde `{content:[{type:"text",text}], isError}`: el agente lee «¿Cuál?»/«sin permiso») · `apptest v0.0.9` (`CallAgentTool`, `ExpectReply`/`ExpectRefused`, `ExpectAgentToolAsksFirst`, `ExpectNoAgentTools`; prueba en Chrome real llega con las historias de fase 6) · `devskills v0.0.104` (skill **testing**: historias de IA) · fase 6: `agenttools v0.0.4` (la lectura devuelve el color por su nombre, D18) · `service_catalog v0.6.75` (`SpecialtyModel` ofrece las 4 acciones, `AgentAsksFirst: model.Delete`; `TestSpecialty_OffersEveryActionToAgents`; historias IA-CATALOG-01/02/03/05 escritas, aún sin correr; IA-CATALOG-04 🔴 hasta P23) (todo publicado sin cascada: cada consumidor toma la versión al tocarse).

| Fase | Repo | Qué | Estado |
|---|---|---|---|
| 0 | `webtyp/docs` | `AGENT_TOOLS_DESIGN.md`: gate de **api-design** (prior art con enlaces, prueba del novato, ledger, dónde va, qué borra) para `OfferedToAgents`, `AgentAsksFirst`, `OpenToAgents`, `mcp.ToolFor`, `webmcp` y los ayudantes de `apptest`; ecosystem search | 🔵 🟢 hecho 2026-12-02: [AGENT_TOOLS_DESIGN.md](AGENT_TOOLS_DESIGN.md) |
| I | `mjosefa-cms` | `OpenToAgents: []*model.Definition{&servicecatalog.SpecialtyModel}`; `Agents: mcp.Tools{}` y borrar `config/services/mcp.go`; en `web/browser/main.go`: `webmcp.New(screens.Browser.Caller, config.App)` → `layoutapp.Tools{ScreenWatchers: …}` y `agent.Config{ScreenTools: …}` (con la línea de BROWSER_ASSISTANT); `Given.AddColor` (pantalla de paleta) en `tests/stories_test.go`; subir a `appkit v0.2.69`, `mcp v0.3.40`, `agenttools v0.0.4`, `webmcp v0.0.4`, `service_catalog v0.6.75`, `apptest v0.0.9`; correr IA-CATALOG-01…05 nivel 1 (y nivel 2 con BROWSER_ASSISTANT) | 🔴 lista (nivel 1); nivel 2 tras fase E de BROWSER_ASSISTANT |
| P | `mjosefa-cms` | revisión del dueño de la fase I → commit de `mjosefa-cms` sin `replace` de esta ola (las librerías ya están publicadas), cerrar el master | 🔴 al final |

**Historias de IA de este dominio (nivel 1, sin modelo):** IA-CATALOG-01 cambiar color de Pediatría · 02 agregar
«Kinesiología» (KI) · 03 la herramienta de borrar lleva `consequentialHint` · 04 sin permiso → «sin permiso» ·
05 sin `OpenToAgents` no se registra ninguna herramienta.

## Trabajo local sin commit
Ninguno de esta ola (`mcp` volvió a su estado publicado).
(En `mjosefa-cms`, `components`, `business_calendar` hay trabajo ajeno: ver índice.)

## Bloqueos

## Relación con otras olas
- Costura con BROWSER_ASSISTANT: solo el estándar WebMCP y D12 (índice). Repo compartido `apptest`: aquí solo `agent_tools.go`.
