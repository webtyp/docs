# Herramientas para agentes (qué se ofrece, qué se abre, cómo se registra) — master plan
> **Status:** IN PROGRESS · 2026-12-02 · fases 1–4 publicadas (`webmcp v0.0.2` registra en `document.modelContext`); sigue fase 5; **P22** (tipo que lee `agent`) bloquea solo la fase I. `mjosefa-cms` (fase I) aún usa `mcp.Tools{Allowed}`: se cambia al integrar. Dueño de ejecución: **Claude**.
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
**P22 — El asistente no puede leer las herramientas de `webmcp` sin código de pegamento.** Lo que se ve: en la fase I
`mjosefa-cms` no compila al pasar `webmcp` al asistente. Causa: `webmcp.Tools.Available()` devuelve `[]agenttools.Tool`
(`webmcp/webmcp.go:75`) y `agent.ToolSource` pide `[]agent.ScreenTool` (`agent/screen_tools.go:11-23`, de Antigravity): mismos
5 datos (Name, Description, InputSchema, ReadOnly, AsksFirst), dos tipos. Hechos que pesan: `agent` lo importan `agentworker`,
`agentmemory`, `agenteval` y `mjosefa-cote`; hoy depende de `llm`, `mcp`, `model`, `agentcontext`, no de `crud`/`router`.
`agenttools` depende de `crud`, `router`, `model`, `lang`, y su `Tool` trae `Run(input, caller, done)`. `agent` ya pasa cada
herramienta al modelo como `llm.ToolDef{Name, Description, InputSchema}` (`llm/request.go:4`; `llm` solo depende de `context`, `fmt`).
```go
assistant := agent.New(agent.Config{ScreenTools: agentTools}) // mjosefa-cms; agentTools *webmcp.Tools — hoy no compila
// A: agent.ToolSource.Available() []agenttools.Tool         (se borra agent.ScreenTool)
// B: webmcp importa agent: Available() []agent.ScreenTool     (agent no cambia)
// C: la app escribe screenToolsOf(agentTools) que copia campo a campo (nadie cambia)
// D: llm.ToolDef suma ReadOnly y AsksFirst; agenttools.Tool lo embebe; webmcp.Available() []llm.ToolDef;
//    agent.ToolSource.Available() []llm.ToolDef                (se borra agent.ScreenTool)
```
| | Pros | Contras |
|---|---|---|
| A | 1 tipo; `agent` no se toca más que 3 archivos | `agent` y sus 4 consumidores (también `agentworker`, de servidor) pasan a depender de `crud`/`router`/`lang`; el asistente ve `Tool.Run` y podría ejecutar sin el chequeo «solo la pantalla abierta» de `webmcp.Run` |
| B | `agent` (de Antigravity) no cambia | el cable depende de quien lo usa: `webmcp` arrastra `llm`, `mcp`, `agentcontext`, `unixid`; un segundo asistente obligaría a `webmcp` a importarlo también |
| C | nadie cambia; cada lado libre | dos tipos para lo mismo para siempre; ~10 líneas copiadas en cada app (rompe DRY y la regla 11: el dueño del cable entrega ambos extremos) |
| D | 1 tipo en la pieza más baja que ambos ya conocen; `agent` no suma dependencias; el asistente no ve `Run` | toca 3 repos (`llm`, `agenttools`, `agent`); `llm.ToolDef` carga 2 datos que el modelo no lee (son para la app: confirmar antes) |
**Recomiendo D** (antes recomendé A sin ver que traía `crud` a `agent`). Acoplamiento: nadie depende de algo más alto; DRY: un tipo; cero deuda:
sin pegamento por app; el costo es una vez (3 repos). Si no quieres que `llm` cargue las 2 marcas, **B** es la segunda. Respuesta:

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
Cerrado (publicado, sin pendientes): `model v0.2.28` · `definitioncheck v0.0.11` (fase 1) · `agenttools v0.0.2` (fase 2, D20) · fase 3 (D21): `mcp v0.3.40` (solo protocolo: `Tool.InputSchema`/`Destructive`, `SchemaOf`, `Tools{}.MountTools(…, tools)`; sin `HarvestOps`, `ToolNameOf`, `NewCaller` ni `crud`) · `devbrowser v0.6.33` · `devflow v0.4.231` · `appkit v0.2.69` (`App.OpenToAgents`, `AgentOperations()`; herramientas con permiso de la persona por llamada) · `appkitc v0.0.61` · `devskills v0.0.102` · fase 4 (D19): `view v0.6.101` (`ScreenWatcher`) · `layout v0.3.148` (`Tools.ScreenWatchers`) · `webmcp v0.0.2` (registro con `AbortController` por pantalla, polyfill `@w3c/webmcp-polyfill` 0.2.1 fijado, lado lector `Available`/`Run`; prueba wasm `TestScreenShown_RegistersInModelContextAndWithdraws`) ( publicado sin cascada: cada consumidor toma la versión al tocarse).

| Fase | Repo | Qué | Estado |
|---|---|---|---|
| 0 | `webtyp/docs` | `AGENT_TOOLS_DESIGN.md`: gate de **api-design** (prior art con enlaces, prueba del novato, ledger, dónde va, qué borra) para `OfferedToAgents`, `AgentAsksFirst`, `OpenToAgents`, `mcp.ToolFor`, `webmcp` y los ayudantes de `apptest`; ecosystem search | 🔵 🟢 hecho 2026-12-02: [AGENT_TOOLS_DESIGN.md](AGENT_TOOLS_DESIGN.md) |
| 5 | `apptest` (`agent_tools.go`) | `CallAgentTool(def, acción, registro)`: ejecuta la herramienta registrada en el Chrome de la historia (nivel 1); regla «historias de IA» en skill **testing** | 🔴 lista para empezar |
| 6 | `service_catalog` | `SpecialtyModel`: ofrece las 4 acciones, `AgentAsksFirst: model.Delete`; IA-CATALOG-01…05 **nivel 1** en `stories/`; sección en `docs/TESTS.md` | 🔴 tras 5 |
| I | `mjosefa-cms` | `OpenToAgents: […SpecialtyModel]`; `Agents: mcp.Tools{}` y borrar `config/services/mcp.go` (sube a `appkit v0.2.69`, `mcp v0.3.40`); conectar la pieza del asistente con la línea que entregue BROWSER_ASSISTANT; `replace` locales; correr IA-CATALOG-01…05 niveles 1 y 2 | 🔴 tras 6, P22 y fase E de BROWSER_ASSISTANT |
| P | todos | revisión del dueño → publicar de abajo hacia arriba (`webmcp` → `apptest` → `service_catalog` → `mjosefa-cms`), quitar `replace`, cerrar | 🔴 al final |

**Historias de IA de este dominio (nivel 1, sin modelo):** IA-CATALOG-01 cambiar color de Pediatría · 02 agregar
«Kinesiología» (KI) · 03 la herramienta de borrar lleva `consequentialHint` · 04 sin permiso → «sin permiso» ·
05 sin `OpenToAgents` no se registra ninguna herramienta.

## Trabajo local sin commit
Ninguno de esta ola (`mcp` volvió a su estado publicado).
(En `mjosefa-cms`, `components`, `business_calendar` hay trabajo ajeno: ver índice.)

## Bloqueos

## Relación con otras olas
- Costura con BROWSER_ASSISTANT: solo el estándar WebMCP y D12 (índice). Repo compartido `apptest`: aquí solo `agent_tools.go`.
