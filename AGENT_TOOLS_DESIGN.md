# Herramientas para agentes — diseño (gate de api-design)

Fase 0 de [AGENT_TOOLS_MASTER_PLAN.md](AGENT_TOOLS_MASTER_PLAN.md). Estado: **por revisar (🔵 del dueño)**. Las
preguntas que dejó abiertas: P16 y P17 ya cerradas (D17, D18 del master); P18 cerrada en el índice (D19: contexto del agente y aviso de pantalla). Decisiones que aplica: D1–D4, D7, D11–D13,
D15 del [índice](WEBMCP_FORMS_MASTER_PLAN.md).

## Ecosystem search (2026-12-02)

- `grep -rli 'webmcp\|modelContext'` en `webtyp` y `veltylabs`: sin código; solo `docs/Implementación Web-MCP en Navegador.md`
  (investigación con nombres que la spec actual ya no tiene).
- **Reusar:** `mcp` (formato de herramienta, `tool_schema.go`, `readOnlyHint` en `tools.go`, `HarvestOps`), `model`
  (`Definition`, `Field.Label/Help/Permitted/Options/Ref`, el patrón `MFA` + `definitioncheck`), `crud` (operaciones y sus
  argumentos), `router.Caller` (la llamada del navegador), `appkit.App` (lo que comparten servidor y navegador), `apptest`.
- **Extender:** `model` (2 campos), `definitioncheck` (3 reglas), `appkit` (1 campo). **Nuevo** (D20): `agenttools` (`For`, `Run`): `mcp` es el protocolo y no debe saber de entidades.
- **Nuevo:** `webtyp/webmcp`. Lo más cercano es `mcp` (servidor MCP por HTTP); no sirve porque WebMCP es otro cable
  (`document.modelContext` en la página, no JSON-RPC) y `mcp` corre también en el servidor y en el Worker: meter ahí código
  que solo existe en el navegador mezcla destinos (skill **project-layout**, eje `browser`).

**Defecto hallado (ya existe hoy):** el MCP de servidor anuncia, para crear y cambiar, el esquema de la **entidad**
(`crud/stored_entity.go:156` `rt.Accepts(entity.Model)`), pero las operaciones leen otra forma: crear espera
`{records: [...]}` (`crud/stored_entity_create.go:12`) y cambiar `{ids, fields, record}` (`crud/stored_entity_update.go:13`).
Un agente que obedece el esquema siempre falla. `agenttools.For` lo corrige (abajo, «Argumentos»); se prueba con una historia
de nivel 1 que hoy fallaría.

## 1. Prior art (leído 2026-12-02)

| Referencia | Qué hace | Qué tomamos / en qué difiere |
|---|---|---|
| [MCP — tools](https://modelcontextprotocol.io/specification/2025-06-18/server/tools) y [schema](https://modelcontextprotocol.io/specification/2025-06-18/schema) | Herramienta = `name`, `title`, `description`, `inputSchema`, `annotations` (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`); «SHOULD always be a human in the loop with the ability to deny» | Mismo formato. Borrar lleva `destructiveHint: true`; cambiar y crear `false` |
| [WebMCP](https://webmachinelearning.github.io/webmcp/) | `registerTool(tool, {signal})`; anotaciones `readOnlyHint`, `consequentialHint`, `untrustedContentHint`; nombres de 1–128 caracteres `[A-Za-z0-9_.-]`; la confirmación no está definida | Mismo formato en el navegador. `AgentAsksFirst` → `consequentialHint: true`. Texto de la persona en resultados → `untrustedContentHint: true` |
| [FastAPI-MCP](https://fastapi-mcp.tadata.com/configurations/customization.md) | Expone endpoints como herramientas; la app filtra con `include_operations`/`exclude_operations` (no ambos); nombre = `operation_id` | La app elige (como `OpenToAgents`). Diferencia: allí el **módulo** no puede decir qué vale la pena ni qué es riesgoso; aquí sí (`OfferedToAgents`, `AgentAsksFirst`), y la app solo abre lo ofrecido |
| [Pydantic — JSON Schema](https://pydantic.dev/docs/validation/latest/concepts/json_schema/) | `Field(title, description, examples, min_length, max_length, pattern, ge, le)` → `title`, `description`, `minLength`, `maxLength`, `pattern`, `minimum`, `maximum` | Mismo mapeo desde `Field.Label`, `Help`, `Permitted` |
| [Django admin](https://docs.djangoproject.com/en/5.2/ref/contrib/admin/) | Un modelo aparece en el admin solo si la app lo registra (`admin.site.register`) | Abrir es explícito, en una línea de la app |
| [Vercel AI SDK](https://ai-sdk.dev/docs/ai-sdk-core/tools-and-tool-calling) | `tool({description, inputSchema, execute})`; aprobación de la persona configurada por la app (`toolApproval: {x: 'user-approval'}`) | Diferencia: aquí la confirmación la declara el **módulo** (conoce el riesgo de su dominio) y la app no puede quitarla |

Estándar común: herramienta = nombre + descripción + JSON Schema + marcas de riesgo; abrir es explícito; las acciones
destructivas piden a la persona. Nos apartamos en una cosa: **quién conoce el riesgo es el módulo**, no la app ni el cliente.

## 2. Nombres (prueba del novato)

```go
// model — el módulo ofrece (service_catalog/definition.go)
var SpecialtyModel = model.Definition{
	Name:            "specialty",
	Allow:           model.Create | model.Read | model.Update | model.Delete,
	OfferedToAgents: model.Create | model.Read | model.Update | model.Delete, // «ofrecido a agentes»
	AgentAsksFirst:  model.Delete,                                            // «el agente pregunta antes»
	…
}

// appkit — la app abre (mjosefa-cms/config/app.go); una lista para navegador y servidor (D2)
var App = appkit.App{…, OpenToAgents: []*model.Definition{&servicecatalog.SpecialtyModel}}

// mcp — la herramienta que ve un agente (D13)
tool, err := agenttools.For(op, &servicecatalog.SpecialtyModel, appModules) // op = router.Operation{Module, Entity, Action}
tool.Run(input, caller, done) // nombres → ids (D17, D18) y la llamada crud real

// webmcp — el navegador (app: web/browser/main.go, la pieza llega armada; regla 9 de api-harness)
agentTools := webmcp.New(screens.Browser.Caller, config.App)
browser.Run(config.App, screens.Browser, layoutapp.New(layoutapp.Tools{Screens: devtools.Menu(), ScreenWatchers: []view.ScreenWatcher{agentTools}})) // D19
// view (D19): type ScreenWatcher interface{ ScreenShown(s view.Screen) } — el layout llama al cambiar de pantalla
// lado lector (D15), para webtyp/agent:
tools := agentTools.Available()                 // []llm.ToolDef de la pantalla abierta (D22)
result, err := agentTools.Run(ctx, name, input) // ejecuta por document.modelContext.executeTool

// apptest — historias de IA nivel 1 (D11)
s.CallAgentTool(servicecatalog.SpecialtyModel, model.Update, `{"which":"Pediatría","tone":"verde"}`) // D17, D18: nombres, no ids
```
- `OfferedToAgents`, `AgentAsksFirst`, `OpenToAgents`: verbo + objeto, se leen como frase; siguen el patrón de `MFA`
  (un conjunto de acciones). Descartados: `Agent` (una palabra), `Expose` (jerga), `AIActions` (abreviatura).
- `agenttools.For`: «la herramienta de agente para» esta operación. Descartados `NewTool` (no dice de qué) y `mcp.ToolFor` (D20: el protocolo no es dueño).
- `webmcp.New(...).Available()` / `.Run()`: lo que un agente tiene disponible y ejecutar uno. Descartados `GetTools`/`Exec`.
- `CallAgentTool`: llama una herramienta como lo haría el agente, sin modelo.

## Argumentos de cada herramienta (lo que ve el modelo)

Un modelo pequeño acierta más con argumentos planos y pocos (`llm/docs/EFFICIENT_SLM.md`: un argumento obligatorio
bajó las llamadas de 8–9 a 4–5 de 10). Por eso la herramienta **no** expone la forma de la operación (`records`,
`ids`, `fields`), sino los campos de la entidad, y `webmcp`/`mcp` arman la petición real:

| Acción | Argumentos que ve el modelo | Petición que se arma |
|---|---|---|
| leer | `search` (texto) | `crud.ReadArgs{Search}` |
| crear | campos editables (sin `ServerOnly`, sin `id`) | `{records: [registro]}` |
| cambiar | `which` (D17) + solo los campos a cambiar | `crud.UpdateArgs{IDs, Fields (los presentes), Record}` |
| borrar | `which` (D17) | `crud.DeleteArgs{IDs}` |

Cada campo: `description` = `Help` traducido (o `Label` si no hay `Help`); `Permitted` → `minLength`/`maxLength` y un
`pattern` (solo letras, tildes, espacios, extras); `NotNull` → `required` (en crear). Campos con opciones de otra tabla
(`tone` → `palette.PaletteColorModel`; `Ref`): por nombre (D18). La descripción de la herramienta: «<Acción> <entidad>.» + la ayuda de la
pantalla si existe (`view.WithDescription`), en el idioma de la persona en el navegador y en inglés en el servidor.

## 3. Ledger de complejidad

```
Conceptos que el desarrollador aprende   +3 (OfferedToAgents, AgentAsksFirst, OpenToAgents) / −2 (mcp.Tools{Allowed}, ToolNameOf)
Archivos que toca para abrir algo        módulo: 1 (definition.go) · app: 1 (config/app.go) / −1 (config/services/mcp.go se borra)
Líneas en el punto de uso                +2 en el módulo, +1 en la app, +2 en web/browser / −10 (mcp.go) −1 (Agents en backend.go queda sin lista)
Formas de hacer lo mismo                 0: hoy no hay forma de ofrecer; la lista del servidor (Allowed) se borra y la reemplaza OpenToAgents
```
Lo que empeora: dos campos más en `model.Definition` (que ya tiene 8). Lo que no se puede hacer mal: ofrecer algo que la
entidad no permite, ofrecer algo con MFA, ofrecer borrar sin «preguntar antes», abrir algo no ofrecido: todo falla al
arrancar (`definitioncheck` y `appkit.Build`), nunca en silencio.

## 4. Dónde va (acoplamiento · DRY · cero deuda)

- **`model`**: qué ofrece una entidad es un dato de la entidad, igual que `Allow` y `MFA`; sin código de agentes.
- **`definitioncheck`**: `OfferedToAgents ⊆ Allow`; `AgentAsksFirst ⊆ OfferedToAgents`; `OfferedToAgents ∩ MFA = 0` (un
  agente no tiene segundo factor; hoy `HarvestOps` ya lo prohíbe en tiempo de ejecución, aquí pasa a compilar el chequeo);
  si se ofrece borrar, `Delete ⊆ AgentAsksFirst` (dueño: borrar solo con confirmación; cerrado por defecto).
- **`appkit`**: qué abre la app está en `App`, que comparten servidor y navegador; `Build` rechaza una entrada que no esté
  en `App.Modules` o que no ofrezca nada. El módulo dueño de cada entidad se toma de `App.Modules` (los nombres de entidad
  son nombres de tabla, únicos en la base de la app).
- **`agenttools`** (D20, repo nuevo): `For` arma nombre (`op.String()`, válido en WebMCP), descripción, esquema, anotaciones y la
  conversión argumentos → petición. La usan el MCP de servidor (`HarvestOps` deja de recibir `expose` y recibe lo abierto)
  y `webmcp`; traduce con `lang`. `mcp` queda solo protocolo.
- **`view`** + **`layout/app`** (D19): `ScreenWatcher` vive en `view` (el contrato entre layout y app); `layout/app` lo llama al cambiar de pantalla; ninguno conoce `webmcp`.
- **`webmcp`** (nuevo, solo destino `browser`): implementa `ScreenWatcher`; registra/quita según la pantalla (recurso = `Screen.Permission`), ejecuta por `router.Caller` (D3) y entrega
  el lado lector (D15). No importa `appkit` más que el tipo `App`. Sin campo `nil`: si la app no lo arma, no está en el bundle.
- **`crud`** mantiene su `Describe("Read specialty")`: lo lee el listado de rutas de `server/httpd` (`adapter.go:271`) y del
  Worker; las herramientas dejan de usarlo. Ajuste a D13: «crud borra su texto» pasa a «las herramientas ya no lo usan».

## 5. Qué borra

- `mjosefa-cms/config/services/mcp.go` entero y `Allowed: MCPTools()` en `config/services/backend.go:32`.
- `mcp.Tools.Allowed` y el parámetro `expose` de `mcp.HarvestOps`; `mcp.ToolNameOf` si no queda otro uso.
- `mcp/tool_schema.go` `inputSchemaOf` (lo reemplaza `agenttools.For`) y el esquema equivocado de crear/cambiar (defecto de arriba).
- `docs/Implementación Web-MCP en Navegador.md`: se borra al cerrar la ola (nombres obsoletos); lo vigente queda en este
  diseño y en los README.
