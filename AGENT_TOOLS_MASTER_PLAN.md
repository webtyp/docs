# Herramientas para agentes (qué se ofrece, qué se abre, cómo se registra) — master plan
> **Status:** IN PROGRESS · 2026-12-02 · fases 1–4 publicadas (`webmcp` registra en `document.modelContext`; `agent` lee sus herramientas como `llm.ToolDef`, D22); fases 5 y 6 publicadas (`apptest` `CallAgentTool`; `service_catalog` ofrece especialidades e IA-CATALOG-01/02/03/05); D23 publicada; fase I hecha en local (IA-CATALOG-01…05 nivel 1 🟢), espera revisión del dueño (fase P). `mjosefa-cms` (fase I) aún usa `mcp.Tools{Allowed}`: se cambia al integrar. Dueño de ejecución: **Claude**.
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
Ninguna.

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
Cerrado (publicado, sin pendientes): `model v0.2.28` · `definitioncheck v0.0.11` (fase 1) · `agenttools v0.0.2` (fase 2, D20) · fase 3 (D21): `mcp v0.3.40` (solo protocolo: `Tool.InputSchema`/`Destructive`, `SchemaOf`, `Tools{}.MountTools(…, tools)`; sin `HarvestOps`, `ToolNameOf`, `NewCaller` ni `crud`) · `devbrowser v0.6.33` · `devflow v0.4.231` · `appkit v0.2.69` (`App.OpenToAgents`, `AgentOperations()`; herramientas con permiso de la persona por llamada) · `appkitc v0.0.61` · `devskills v0.0.102` · fase 4 (D19): `view v0.6.101` (`ScreenWatcher`) · `layout v0.3.148` (`Tools.ScreenWatchers`) · `webmcp v0.0.2` (registro con `AbortController` por pantalla, polyfill `@w3c/webmcp-polyfill` 0.2.1 fijado, lado lector `Available`/`Run`; prueba wasm `TestScreenShown_RegistersInModelContextAndWithdraws`) · fase 4b (D22, un solo tipo de herramienta): `llm v0.2.7` (`ToolDef.ReadOnly`/`AsksFirst`) · `agenttools v0.0.3` (embebe `llm.ToolDef`) · `agent v1.1.28` (`ToolSource` lee `[]llm.ToolDef`; sin `ScreenTool`) · `webmcp v0.0.3` · fase 5: `webmcp v0.0.4` (`execute` responde `{content:[{type:"text",text}], isError}`: el agente lee «¿Cuál?»/«sin permiso») · `apptest v0.0.9` (`CallAgentTool`, `ExpectReply`/`ExpectRefused`, `ExpectAgentToolAsksFirst`, `ExpectNoAgentTools`; prueba en Chrome real llega con las historias de fase 6) · `devskills v0.0.104` (skill **testing**: historias de IA) · fase 6: `agenttools v0.0.4` (la lectura devuelve el color por su nombre, D18) · `service_catalog v0.6.75` (`SpecialtyModel` ofrece las 4 acciones, `AgentAsksFirst: model.Delete`; `TestSpecialty_OffersEveryActionToAgents`; historias IA-CATALOG-01/02/03/05 escritas, aún sin correr; IA-CATALOG-04 🔴 hasta P23) · fase 6b (D23): `model v0.2.29` (`ErrorForbidden`) · `router v0.5.14` (403) · `agenttools v0.0.5` · `appkit v0.2.70` · `service_catalog v0.6.76` (IA-CATALOG-04) · fase I: `appkitc v0.0.62` (con `OpenToAgents` el `main` del navegador arma `webmcp`) · `webmcp v0.0.5` (el polyfill entra como `<script type=module>` avalado por Trusted Types: la CSP prohíbe `eval`) · `devskills v0.0.105` (todo publicado sin cascada: cada consumidor toma la versión al tocarse).

| Fase | Repo | Qué | Estado |
|---|---|---|---|
| 0 | `webtyp/docs` | `AGENT_TOOLS_DESIGN.md`: gate de **api-design** (prior art con enlaces, prueba del novato, ledger, dónde va, qué borra) para `OfferedToAgents`, `AgentAsksFirst`, `OpenToAgents`, `mcp.ToolFor`, `webmcp` y los ayudantes de `apptest`; ecosystem search | 🔵 🟢 hecho 2026-12-02: [AGENT_TOOLS_DESIGN.md](AGENT_TOOLS_DESIGN.md) |
| I | `mjosefa-cms` | `OpenToAgents: []*model.Definition{&servicecatalog.SpecialtyModel}`; `Agents: mcp.Tools{}`; sin `config/services/mcp.go`; `web/browser/main.go` regenerado (arma `webmcp`); `Given.AddColor`, `SignInWithRole`, `RoleThatCannotDelete: "Profesional"` | 🔵 🟡 [Claude · 2026-12-02 15:40] hecho en local, sin commit: IA-CATALOG-01…05 nivel 1 🟢 en Chrome real con la CSP de la app (`go test -tags stories -run 'TestStories/IA-CATALOG' ./tests/`) · nivel 2 espera la fase E de BROWSER_ASSISTANT |
| P | `mjosefa-cms`, `apptest`, `service_catalog/stories` | revisión del dueño de la fase I → publicar `apptest` (`session.go`) cuando Antigravity commitee lo suyo · etiqueta `stories/vX` de `service_catalog` · quitar los 2 `replace` · commit de los archivos de esta ola en `mjosefa-cms` · cerrar el master | 🔴 espera revisión |

**Historias de IA de este dominio (nivel 1, sin modelo):** IA-CATALOG-01 cambiar color de Pediatría · 02 agregar
«Kinesiología» (KI) · 03 la herramienta de borrar lleva `consequentialHint` · 04 sin permiso → «sin permiso» ·
05 sin `OpenToAgents` no se registra ninguna herramienta.

## Trabajo local sin commit
- `mjosefa-cms` (de esta ola): `config/app.go` (`OpenToAgents`), `config/services/backend.go` (`Agents: mcp.Tools{}`), `config/services/mcp.go` (borrado), `web/browser/main.go` (regenerado), `tests/stories_test.go` (`AddColor`, `SignInWithRole`, `RoleThatCannotDelete`, `addPaletteColor`), `go.mod`/`go.sum` (versiones de esta ola). `replace` de esta ola: `webtyp.com/apptest => ../../webtyp/apptest` y `github.com/veltylabs/service_catalog/stories => ../modules/service_catalog/stories`. En los mismos archivos hay cambios de otras olas (feriados, menú, entrada, historias de calendario): no commitearlos ni revertirlos por error.
- `apptest/session.go`: `FillField` trata `type=color` como selector (la historia elige un color). No se publica: `apptest` tiene `assistant.go` y `assistant_test.go` de Antigravity sin commit, y `gopush` se los llevaría. Se publica cuando Antigravity commitee lo suyo.
- `service_catalog/stories`: `gopush` no crea la etiqueta `stories/vX` del submódulo; la última es `stories/v0.6.74`, sin las historias IA.
(En `mjosefa-cms`, `components`, `business_calendar` hay trabajo ajeno: ver índice.)

## Bloqueos
- 2026-12-02 · Encontrado en la fase I, de otros dominios: `crudview` no exporta el nombre del botón «+» (`"cv-crudtoggle"` escrito a mano en historias); `roomstories.GiveRoomWithThisPC` no habilita el PC (sin aviso) si antes se creó otra especialidad; H-ROOM-04 falla también sin los cambios de esta ola (trabajo local de otra ola); H-ENCOUNTER-03 falla solo con todas las historias en paralelo.

## Relación con otras olas
- Costura con BROWSER_ASSISTANT: solo el estándar WebMCP y D12 (índice). Repo compartido `apptest`: aquí solo `agent_tools.go`.
