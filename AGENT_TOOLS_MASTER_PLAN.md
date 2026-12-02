# Herramientas para agentes (qué se ofrece, qué se abre, cómo se registra) — master plan
> **Status:** IN PROGRESS · 2026-12-02 · diseño aprobado; **fases 1 y 2 publicadas** (`model`, `definitioncheck`, `agenttools`); fase 3 **espera P21** (dueño: contrato `mcp.Tool` / `backend.Agents`). Dueño de ejecución: **Claude**.
> **Para retomar:** índice [WEBMCP_FORMS_MASTER_PLAN.md](WEBMCP_FORMS_MASTER_PLAN.md) (D1–D12 y reglas de trabajo en paralelo). Skills: `api-design`, `api-harness`, `zero-debt`, `testing`, `isomorphic-libraries`, `form-codegen`. Probar en `mjosefa-cms` (`https://localhost:8080/#service_catalog.specialties`).

**Este dominio.** Que un módulo diga qué acciones ofrece a un agente, que la app elija cuáles abre, que cada acción
llegue al agente con un nombre, una descripción y un esquema que un modelo pequeño entienda, y que la pantalla las
registre en `document.modelContext` (WebMCP) mientras está abierta. Termina integrando todo en `mjosefa-cms`.
**No** es de este dominio: el modelo, el botón, el panel, la confirmación en pantalla (→ [BROWSER_ASSISTANT](BROWSER_ASSISTANT_MASTER_PLAN.md)).

**Lo que existe hoy (verificado 2026-12-02):**
- MCP de servidor: `mjosefa-cms/config/services/backend.go:32` `Agents: mcp.Tools{Allowed: MCPTools()}`; `MCPTools()` = `nil`
  (`config/services/mcp.go:9`); `mcp.HarvestOps` cosecha las operaciones crud (`mcp/harvest.go`); `/mcp` en vivo lista `[]`.
- Esquema: `mcp/tool_schema.go` `inputSchemaOf` arma JSON Schema **solo con tipo y `required`** (ignora `Label`, `Help`, `Permitted`, opciones).
- Descripción: `crud/stored_entity.go:169` `rt.Describe(actionStr + " " + modelName)` → `"Read specialty"`.
- `readOnlyHint` cuando la acción es leer (`mcp/tools.go`); operaciones con MFA no se pueden exponer (`HarvestOps`).
- `SpecialtyModel` (`service_catalog/definition.go:26`): `Allow` = las 4 acciones; campos con `Label`/`Help` (`model/field.go:89-98`).

## Preguntas abiertas
**P21 — ¿Cómo recibe el MCP de servidor las herramientas de `agenttools` sin que `mcp` conozca entidades (D20)?** Hoy
`appkit` le pasa a `mcp` los módulos crud (`Agents.MountTools(r, name, authorize, pub, ops)`) y `mcp` cosecha sus operaciones
(`HarvestOps`), por eso `mcp` importa `crud`. Además `mcp.Tool` saca su esquema de una estructura Go (`Args model.Fielder`,
solo se usa para eso: `mcp/server.go:145`), y `agenttools` ya trae el esquema hecho (`InputSchema string`).
```go
// hoy — mjosefa-cms/config/services/backend.go:32
Agents: mcp.Tools{Allowed: MCPTools()},                       // lista de nombres; MCPTools() = nil

// A (recomiendo) — la app dice qué abre; appkit arma las herramientas; mcp solo publica
// config/app.go
var App = appkit.App{…, OpenToAgents: []*model.Definition{&servicecatalog.SpecialtyModel}}
// config/services/backend.go
Agents: mcp.Server{},                                         // implementa backend.Agents
// appkit/backend (raíz de composición, solo servidor): por cada acción ofrecida
t, _ := agenttools.For(op, def, app.Modules)
mcp.Tool{Name: t.Name, Description: t.Description, InputSchema: t.InputSchema, ReadOnly: t.ReadOnly, Destructive: t.AsksFirst,
	Resource: model.Resource(op.Entity), Action: op.Action,
	Execute: /* t.Run sobre crud.LoopbackActingAs(usuario), que además pide permiso para cada búsqueda por nombre */}
// backend.Agents pasa a: MountTools(r router.Router, name string, authorize model.Authorizer, tools []mcp.Tool) error
// mcp.Tool: Args model.Fielder → InputSchema string; las herramientas de desarrollo escriben InputSchema: mcp.SchemaOf(&X{})
//   (24 líneas en devbrowser y devflow, cambio mecánico; un solo camino para el esquema)
// se borran: HarvestOps, Tools{Allowed}, ToolName/ToolNameOf, el import de crud en mcp, config/services/mcp.go de las apps

// B — igual que A, pero mcp.Tool conserva Args y suma InputSchema (no toca devbrowser ni devflow)
mcp.Tool{Args: &X{}}            // herramientas de desarrollo
mcp.Tool{InputSchema: t.InputSchema} // herramientas de agente — dos caminos para lo mismo
```
- **Qué deja deuda: B.** Con B, una herramienta MCP puede describir sus argumentos de dos formas (`Args` o `InputSchema`).
  Quien escriba la próxima herramienta tiene que elegir, y `mcp` tiene que mantener los dos caminos y decidir qué hacer si
  vienen los dos. Eso es la deuda: dos caminos para lo mismo, para siempre. **A no deja deuda:** queda un solo camino
  (`InputSchema`); lo que cuesta es cambiarlo hoy en 24 líneas que ya existen.
- Lo demás es igual en A y B: `mcp` deja de depender de `crud`, y `mcp` y `agenttools` no se conocen.

**Recomiendo A.** El costo son 24 líneas mecánicas en `devbrowser` y `devflow` (y su publicación). Permisos: cada llamada
de la herramienta y cada búsqueda por nombre pasan por `authorize` con el usuario de la sesión MCP; nada salta el permiso.
`appkit.Build` rechaza al arrancar una entrada de `OpenToAgents` que no esté en `App.Modules` o que no ofrezca nada. Respuesta:

## Decisiones por implementar
D1–D4, D7 (registro), D11 (nivel 1) y D12 del índice, más:
| # | Decisión | Dónde se implementa |
|---|---|---|
| D13 (P13) | **`mcp.ToolFor(op, &def)`** arma la herramienta completa (nombre, descripción y JSON Schema desde `Label`/`Help`/`Permitted`/opciones, traducidos; anotaciones D12); la usan el MCP de servidor y `webmcp`; las herramientas dejan de usar el texto `"Read specialty"` de `crud` (que se queda: lo lee el listado de rutas de `server/httpd`). Razón: el formato de herramienta es del protocolo y `mcp` ya arma el esquema (`mcp/tool_schema.go`); `crud` y `model` no cargan un formato que solo usan agentes | fase 2 |
| D17 (P16) | **El agente dice cuál registro con lo que dijo la persona**: argumento `which` («Pediatría», «pe»); se resuelve con la búsqueda de texto de la entidad (`crud.ReadArgs{Search}`): 1 resultado → actúa; 0 o varios → no cambia nada y responde «¿Cuál? …» | fases 2 y 4 |
| D20 (P19) | **Repo nuevo `webtyp/agenttools`** (una entidad vista por un agente: `agenttools.For(op, &def, appModules)`, `tool.Run(input, caller, done)`); no conoce ningún protocolo; `mcp` queda solo protocolo (y en fase 3 deja de importar `crud`); `appkit` lo conecta al MCP de servidor, `webmcp` al navegador. Reemplaza el «dónde» de D13 | fases 2–4 |
| D18 (P17) | **Valores de otra tabla por nombre** (`Options`, `Ref`: «verde» → id de `palette`), con el mismo buscador de D17; si la tabla tiene ≤ 20 filas, la descripción del campo lista los nombres actuales (solo ayuda; un solo camino) | fases 2 y 4 |

## Fases
Cerrado (publicado, sin pendientes): `model v0.2.28` · `definitioncheck v0.0.11` (fase 1) · `agenttools v0.0.2` (fase 2, D20: `For`, `Run`, esquema plano, nombres → ids; repo nuevo con `gonew`) ( publicado sin cascada: cada consumidor toma la versión al tocarse).

| Fase | Repo | Qué | Estado |
|---|---|---|---|
| 0 | `webtyp/docs` | `AGENT_TOOLS_DESIGN.md`: gate de **api-design** (prior art con enlaces, prueba del novato, ledger, dónde va, qué borra) para `OfferedToAgents`, `AgentAsksFirst`, `OpenToAgents`, `mcp.ToolFor`, `webmcp` y los ayudantes de `apptest`; ecosystem search | 🔵 🟢 hecho 2026-12-02: [AGENT_TOOLS_DESIGN.md](AGENT_TOOLS_DESIGN.md) |
| 3 | `appkit`, `mcp` | `appkit.App.OpenToAgents`; el MCP de servidor lee esa lista; se borran `mcp.Tools{Allowed}` y `ToolNameOf` de la app | 🔵 🟡 [Claude] **espera P21** (contrato `mcp.Tool` y `backend.Agents`) · plan: `appkit` arma `mcp.Tool` desde `agenttools.For` + `Run` sobre `crud.LoopbackActingAs` (el usuario de la llamada); `mcp` deja de importar `crud` (sale `HarvestOps`) |
| 4 | `webmcp` (nuevo, `gonew … --owner webtyp`), `view`, `layout/app` (aviso `view.ScreenWatcher`, D19) | al montar una pantalla registra en `document.modelContext` las herramientas abiertas de sus entidades; `execute` llama la operación por el `router.Caller` de la sesión (D3); al salir aborta `signal`; **lado lector** para `agent` (D15; regla 11 de **api-harness**: quien dueña el cable entrega ambos extremos); polyfill copiado y fijado; prueba en navegador | 🔴 tras 3 |
| 5 | `apptest` (`agent_tools.go`) | `CallAgentTool(def, acción, registro)`: ejecuta la herramienta registrada en el Chrome de la historia (nivel 1); regla «historias de IA» en skill **testing** | 🔴 tras 4 |
| 6 | `service_catalog` | `SpecialtyModel`: ofrece las 4 acciones, `AgentAsksFirst: model.Delete`; IA-CATALOG-01…05 **nivel 1** en `stories/`; sección en `docs/TESTS.md` | 🔴 tras 5 |
| I | `mjosefa-cms` | `OpenToAgents: […SpecialtyModel]`; conectar la pieza del asistente con la línea que entregue BROWSER_ASSISTANT; `replace` locales; correr IA-CATALOG-01…05 niveles 1 y 2 | 🔴 tras 6 y fase E de BROWSER_ASSISTANT |
| P | todos | revisión del dueño → publicar de abajo hacia arriba (`mcp` → `appkit` → `webmcp` → `apptest` → `service_catalog` → `mjosefa-cms`), quitar `replace`, cerrar | 🔴 al final |

**Historias de IA de este dominio (nivel 1, sin modelo):** IA-CATALOG-01 cambiar color de Pediatría · 02 agregar
«Kinesiología» (KI) · 03 la herramienta de borrar lleva `consequentialHint` · 04 sin permiso → «sin permiso» ·
05 sin `OpenToAgents` no se registra ninguna herramienta.

## Trabajo local sin commit
Ninguno de esta ola (`mcp` volvió a su estado publicado).
(En `mjosefa-cms`, `components`, `business_calendar` hay trabajo ajeno: ver índice.)

## Bloqueos
- Defecto existente (se corrige en fase 3, con `agenttools`): el MCP de servidor anuncia para crear/cambiar el esquema de la entidad, pero las operaciones esperan `{records}` / `{ids, fields, record}` (`crud/stored_entity.go:156`, `stored_entity_create.go:12`, `stored_entity_update.go:13`).

## Relación con otras olas
- Costura con BROWSER_ASSISTANT: solo el estándar WebMCP y D12 (índice). Repo compartido `apptest`: aquí solo `agent_tools.go`.
