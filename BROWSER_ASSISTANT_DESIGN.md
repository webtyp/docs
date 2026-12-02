# Asistente de IA en el navegador — diseño y gate de API (`api-design`)

> **Estado:** ALINEADO CON D17–D19 · 2026-12-02 · Cubre D5, D6, D8, D9, D10, D11 (nivel 2), D12, D14, D15, D16 y D19 de [WEBMCP_FORMS_MASTER_PLAN.md](WEBMCP_FORMS_MASTER_PLAN.md) y [BROWSER_ASSISTANT_MASTER_PLAN.md](BROWSER_ASSISTANT_MASTER_PLAN.md).
> **Costura con herramientas (D12, D19):** este dominio consume el estándar WebMCP mediante el lado lector de `webtyp/webmcp` (`Available() []llm.ToolDef`, D22 de AGENT_TOOLS, `Run(ctx, name, input)`) y recibe el cambio de pantalla vía `view.ScreenWatcher{ScreenShown(view.Screen)}` (D19, entregado en `layoutapp.Tools.ScreenWatchers`).

---

## 0. Búsqueda en el ecosistema (`api-design` paso 0)

Inspección realizada en `~/Dev/Project/webtyp` y `~/Dev/Project/veltylabs` (2026-12-02):

| Repo / paquete existente | Qué hace hoy | Decisión | Motivo concreto |
|---|---|---|---|
| `webtyp/llm` | Contratos `Client`, `Decider`, `Streamer`, `TokenCounter`, `Request`, `Response`, `Question`, `Decision` | **Extender** | Ya define los contratos exactos de D15/D16. Solo falta un campo opcional `ResponseSchema string` en `llm.Request` para que cualquier `llm.Client` (incluido `wllama`) restrinja argumentos JSON con `json_schema` sin acoplar `agent` a `wllama`. |
| `webtyp/agent` | Arnés del agente: `Run`, `Confirm`, `Decline`, `Reply{Text, Pending}`, `Guard`, `MemMemory`, `MemToolIndex` | **Extender** | Es el arnés oficial (D15). Lee herramientas de pantalla vía `ToolSource` (firma idéntica al lado lector de `webmcp`: `Available()`/`Run()`), junta el contexto del turno (D19), confirma por `consequentialHint` (D12), devuelve cambios aplicados (D14) y compila a ESM con `goesm`. |
| `webtyp/agentcontext` | Compilador puro de contexto (`Compile`, `Compact`, `Input`, `Stamp`) | **Extender** | Escribe el contexto de cada turno en un solo formato probable sin navegador (D19): persona (solo modelo local) y app (`view.Session`), fecha/hora (`Stamp`), pantalla y módulo con su `Help` (`view.Screen`), herramientas (`webmcp`) y conversación. Nunca incluye permisos. |
| `webtyp/agentworker` | Worker TinyGo WASM para pesos `.wtypw` propios (`nn`, `qwen`, `lfm`) y benchmark `MatVecQ8Block32` | **No reutilizar** (en pausa) | Está atado al runtime Go/WASM propio y al formato `.wtypw`. `wllama` ya gestiona su propio Web Worker, WASM SIMD/WebGPU y caché de GGUF. |
| `webtyp/opfs` | Lectura/escritura de archivos grandes en OPFS (`webtyp/files`) | **No reutilizar directo** | `wllama` ya gestiona la caché local del archivo GGUF. Las preferencias por pantalla (D6: qué herramientas activó la persona en este equipo) son pocos bytes de JSON → `localStorage` vía `jsvalue`. |
| `webtyp/js` | Emisión de scripts (`*js.Script`) que `sitec` sirve en `/public/` | **Reutilizar** | `webtyp/wllama` entrega su bundle JS/WASM fijado en versión (D9) a través de `RenderJS() []*js.Script`. |
| `webtyp/jsvalue` y `webtyp/goesm` | Puentes tipados Go↔JS y compilación de Go del cliente a ES Modules | **Reutilizar** | El navegador webtyp compila Go a ESM (`goesm`); `wllama` y `assistantpanel` usan `jsvalue` para hablar con el JS fijado y con `localStorage`. |
| `webtyp/components/bubblethread` | Hilo de conversación (`role="log"`, `aria-live="polite"`, burbujas propias/ajenas, auto-scroll) | **Reutilizar** | Se compone dentro de `assistantpanel` para el historial de mensajes. |
| `webtyp/components/composebar` | Barra de escritura (`Input`, Enter/Enviar, `Disabled *SignalBool`) | **Reutilizar** | Se compone dentro de `assistantpanel` para escribir instrucciones y deshabilitar entrada mientras el modelo piensa. |
| `webtyp/layout/chatview` | Pantalla completa de 2 tarjetas (`inboxlist`, `presencelist`, salas, no leídos) | **No reutilizar** | Resuelve chat humano multi-sala (`chat_room`), no un panel lateral no modal acoplado a las herramientas de la pantalla activa. |
| `webtyp/components/targetlist` | Lista seleccionable de filas de `crudview` (`TargetList`, `rowState`) | **Extender** | Recibe `MarkChanged(id string)` para aplicar el estado D14 (`widget.RecentlyChanged`) 1,5 s y desplazar la fila a la vista. |
| `webtyp/widget` | Estados de widget (`Selected`, `Disabled`, `Busy`, `Open`, `Receded`…) | **Extender** | Agrega un estado tipado `RecentlyChanged` (`data-recently-changed="true"`) para D14, consumido por `dom` y `widget/style`. |
| `webtyp/layout` (`platformd`, `crudview`, `app`) | Chasis con encabezado `(i)`, vista CRUD y fábrica de menú (`layout/app`) | **Extender** | `layout` declara la interfaz `Assistant`; `platformd` coloca el botón junto a `(i)` y el panel junto al `stage`; `crudview` detecta cambios externos en `Reload` y marca la fila; `layout/app` acepta `WithAssistant(...)` sin importar ninguna implementación concreta. |
| `webtyp/apptest` | Pruebas de historias de usuario en Chrome real (`Session`, `RunningApp`) | **Extender** | Nuevo archivo `assistant.go` (sin tocar `agent_tools.go` de AGENT_TOOLS) con `AskAssistant` y `ExpectAgentCalled` + soporte de nivel 2 (N=10, pasa con ≥9/10). |
| `webtyp/wllama` | — (no existe) | **Nuevo** (`gonew wllama … --owner webtyp`) | Ningún repo envuelve `wllama` (llama.cpp GGUF en navegador con WebGPU + CPU WASM). |
| `webtyp/components/assistantpanel` | — (no existe) | **Nuevo** (subpaquete en `webtyp/components`) | Ningún componente combina botón «✦ IA», paso de configuración por pantalla, conversación, confirmación `consequentialHint` y tarjeta de resultado D14. |

---

## 1. Prior art (referencias oficiales leídas el 2026-12-02)

### 1.1 Inferencia de modelos pequeños en el navegador
- **[wllama](https://github.com/ngxson/wllama)** ([ejemplo `createSystemOne`](https://github.com/ngxson/wllama/blob/master/examples/decision/index.html), [tipos TS](https://raw.githubusercontent.com/ngxson/wllama/refs/heads/master/src/types/types.ts)): bindings de llama.cpp para navegador sobre GGUF. Selecciona WebGPU si existe y cae automáticamente a CPU (WASM SIMD); soporta `createSystemOne({state, questions})` para probabilidades cerradas por opción, `response_format: json_schema` / `grammar` y control de `reasoning`/`chat_template_kwargs`.
- **[WebLLM (`@mlc-ai/web-llm`)](https://webllm.mlc.ai/docs)** ([repo](https://github.com/mlc-ai/web-llm)): motor OpenAI-compatible en Web Worker acelerado por WebGPU con caché en CacheStorage. **Por qué diferimos:** requiere pesos compilados en formato MLC y depende principalmente de WebGPU; los PCs sin GPU de oficina (D8) quedan fuera o degradados.
- **[Transformers.js (`@huggingface/transformers`)](https://huggingface.co/docs/transformers.js)** ([guía WebGPU](https://huggingface.co/docs/transformers.js/guides/webgpu)): corre modelos ONNX vía ONNX Runtime Web con `device: "webgpu"` o fallback `"wasm"`. **Por qué diferimos:** exige conversión a ONNX y no expone primitiva directa tipo `createSystemOne` ni gramáticas GBNF/JSON Schema nativas de llama.cpp sobre GGUF estándar.

**Conclusión (D8, D16):** `wllama` es el único que corre GGUF estándar con WebGPU + fallback CPU WASM SIMD y ofrece en la misma librería `createSystemOne` (`llm.Decider`) y `json_schema` (`llm.Client`). Su comportamiento real en Chrome/CPU se valida al abrir fase 1 y se mide en fase L.

### 1.2 Panel lateral de asistente de IA no modal
- **[Shopify Sidekick](https://help.shopify.com/en/manual/shopify-admin/sidekick)** ([Sidekick Launch API](https://shopify.dev/docs/api/app-home/sidekick-launch)): panel lateral no modal integrado en el admin que permite conversar y ejecutar acciones contextuales mientras la persona sigue viendo e interactuando con la pantalla actual.
- **[Microsoft Fluent UI / Copilot UX](https://developer.microsoft.com/en-us/fluentui)** ([guía de diseño Copilot](https://github.com/pnp/sp-dev-docs/blob/main/docs/spfx/copilot/theme-and-design.md)): panel lateral acoplado sin bloquear ni volver inerte el contenido de fondo, adaptado a los tokens de tema del host.
- **[IBM Carbon Design System — Carbon for AI](https://carbondesignsystem.com/guidelines/ai/ai-label)**: etiqueta/botón estandarizado de IA en la barra superior y contenedor lateral semántico (`<aside>`) separado del formulario principal.

**Por qué encaja en webtyp (D5, D14):** igual que Sidekick, Copilot y Carbon for AI, el panel es no modal y vive fuera del formulario; añadimos el paso inicial de permisos por pantalla guardado en el equipo (D6) y prohibimos escribir en campos del formulario para no pisar borradores sin guardar (D14).

### 1.3 Costura de herramientas y accesibilidad de cambios
- **[W3C WebMCP](https://webmachinelearning.github.io/webmcp/)** ([README](https://github.com/webmachinelearning/webmcp), [estado](https://github.com/webmachinelearning/webmcp/blob/main/implementation-status.md)): `document.modelContext.getTools()`, `executeTool(tool, input)`, evento `toolchange`, `annotations.readOnlyHint` y `annotations.consequentialHint`. Como la spec no define UI de confirmación, `assistantpanel` + `agent` la proveen.
- **[MDN `prefers-reduced-motion`](https://developer.mozilla.org/docs/Web/CSS/@media/prefers-reduced-motion)** y **[W3C WAI-ARIA `aria-live`](https://www.w3.org/TR/wai-aria-1.2/#aria-live)** ([MDN](https://developer.mozilla.org/docs/Web/Accessibility/ARIA/Attributes/aria-live)): el resaltado D14 de 1,5 s usa animación suave por defecto y solo contorno estático bajo `prefers-reduced-motion: reduce`; el hilo de conversación usa `role="log"` + `aria-live="polite"`.

---

## 2. Prueba del novato (todos los símbolos exportados nuevos o cambiados)

Cada nombre se lee en voz alta sin contexto; ningún parámetro booleano anónimo, ninguna abreviatura opaca, ningún `any`.

### 2.1 `webtyp/llm` (extensión mínima en `request.go`)
```go
type Request struct {
	System          string
	Messages        []Message
	Tools           []ToolDef
	ResponseSchema  string // opcional: JSON Schema que restringe Response.Text (vacío = texto libre)
	MaxOutputTokens int
}
```
- `ResponseSchema`: sustantivo concreto de dos palabras; un junior entiende de inmediato que es el esquema JSON que restringe la respuesta.

### 2.2 `webtyp/wllama` (repo nuevo)
Nombre del repo: `wllama` (nombre propio de la librería que envuelve, como `sqlite`, `postgres`, `indexdb`).

```go
package wllama

// ModelSource identifica qué archivo GGUF descargar y en qué clave de caché guardarlo.
type ModelSource struct {
	URL      string // URL del archivo GGUF (Hugging Face en dev/lab; ruta de la app en producción, D9)
	CacheKey string // nombre estable en la caché local del equipo
}

// DownloadProgress informa el avance de la descarga única del modelo.
type DownloadProgress struct {
	LoadedBytes int64
	TotalBytes  int64
}

// Config configura el motor local en el navegador.
type Config struct {
	Model      ModelSource
	OnProgress func(DownloadProgress) // opcional: notifica avance mientras baja el modelo
}

// Engine corre un único modelo GGUF en el navegador (WebGPU si existe, CPU WASM si no)
// e implementa llm.Decider, llm.Client y llm.TokenCounter (D16).
type Engine struct { /* campos no exportados */ }

func NewEngine(cfg Config) (*Engine, error)
func (e *Engine) Load(ctx *context.Context) error
func (e *Engine) Ready() bool
func (e *Engine) Close() error
func (e *Engine) Decide(ctx *context.Context, q llm.Question) (llm.Decision, error)
func (e *Engine) Generate(ctx *context.Context, req llm.Request) (llm.Response, error)
func (e *Engine) CountTokens(text string) int

// Scripts entrega los archivos JS/WASM de wllama fijados en versión para que sitec los sirva (D9).
func Scripts() []*js.Script
```
- Verificación novato: `NewEngine`, `ModelSource`, `DownloadProgress`, `Load`, `Ready`, `Close`, `Scripts`. Cero siglas raras, cero `any`, cero booleanos de modo (WebGPU vs CPU es automático según D8).

### 2.3 `webtyp/agent` y `webtyp/agentcontext` (arnés en el cliente D15 y contexto de turno D19)
```go
package agent

// ToolSource lee y ejecuta las herramientas activas de la pantalla.
// Firma idéntica al lado lector de webtyp/webmcp (D15, regla 11 de api-harness):
// cero adaptador en producción y trivial de doblar en pruebas nativas.
type ToolSource interface {
	Available() []llm.ToolDef
	Run(ctx *context.Context, name, inputJSON string) (string, error)
}

// AppliedChange resume un cambio ejecutado por una herramienta para la tarjeta de resultado (D14).
type AppliedChange struct {
	Entity   string         // p. ej. "specialty"
	RecordID string         // id del registro para el botón «Ver»
	Label    string         // p. ej. "Pediatría"
	Diffs    []fmt.KeyValue // p. ej. Key: "color", Value: "azul → verde"
}
```
```go
package agentcontext

// SessionContext aporta quién usa qué app (D19, desde view.Session).
// Regla de privacidad (D19): UserName se incluye solo cuando LocalModel es true;
// los permisos nunca viajan al modelo.
type SessionContext struct {
	AppName    string
	UserName   string
	LocalModel bool
}

// ScreenContext describe la pantalla abierta (D19, desde view.Screen vía view.ScreenWatcher).
type ScreenContext struct {
	ID     string
	Module string
	Label  string
	Help   string
}
```
- En `agentcontext.Input`: se agregan `Session SessionContext` y `Screen ScreenContext` (un solo formato determinista en `Compile`, probable sin navegador). La fecha y hora ya se escriben por turno con `Stamp(turn.CreatedAt, in.UTCOffsetMinutes)`.
- En `agent.Config`: se agregan `ScreenTools ToolSource` (opcional: si existe, cada turno consulta `Available()` y filtra por las habilitadas por la persona) y `Session agentcontext.SessionContext`; el agente expone `ScreenShown(s view.Screen)` (implementa `view.ScreenWatcher`, D19) para actualizar `ScreenContext` al cambiar de pantalla.
- En `agent.Reply`: se agrega `Changes []AppliedChange` junto a `Text` y `Pending`.
- Confirmación (D12): si `tool.Annotations.ConsequentialHint` es `true`, `Run` **nunca** ejecuta la herramienta; guarda la llamada en `Pending` y devuelve `Reply{Text: ..., Pending: [...]}` hasta que la persona llame `Confirm` o `Decline`.
- Argumentos por nombre y desambiguación (D17, D18): el agente pasa los argumentos planos del esquema (`which`, campos por nombre); si la herramienta devuelve «¿Cuál? …», el turno lo muestra tal cual en la conversación para que la persona elija.

#### Firmas futuras aprobadas en diseño (D15 — NO se escriben como interfaces vacías en código todavía)
Quedan documentadas aquí para validar que el arnés no se cierra a ellas; se agregarán al código recién cuando exista su primer consumidor real:
```go
// AppGuide (futuro, D15): lo que cada módulo explica sobre sí mismo (vocabulario de dominio,
// reglas de negocio resumidas) para orientar al agente sin repetir texto por app.
type AppGuide interface {
	ModuleGuidance(moduleName string) string
}

// UserPreferences (futuro, D15): preferencias de la persona (tono, idioma, atajos frecuentes)
// guardadas en su perfil o equipo para personalizar las respuestas del agente.
type UserPreferences interface {
	PreferredLanguage() string
	ResponseStyle() string
}
```

### 2.4 `webtyp/components/assistantpanel` (componente nuevo)
Cumple la regla de dos palabras de `components` (`assistantpanel`, `NameAssistantPanel = widget.Name("assistantpanel")`).

```go
package assistantpanel

const NameAssistantPanel = widget.Name("assistantpanel")

// Partes estilables con widget/style:
const (
	PartTrigger     = widget.Part("trigger")      // botón «✦ IA» en el encabezado
	PartPanel       = widget.Part("panel")        // contenedor lateral no modal (<aside>)
	PartHeader      = widget.Part("header")       // título + engranaje + botón cerrar
	PartSetup       = widget.Part("setup")        // paso de configuración inicial por pantalla
	PartToolOption  = widget.Part("tool-option")  // cada checkbox de herramienta
	PartAskNote     = widget.Part("ask-note")     // «(siempre te pregunta antes)»
	PartDownload    = widget.Part("download")     // barra/texto de descarga única del modelo
	PartThread      = widget.Part("thread")       // envuelve bubblethread
	PartThinking    = widget.Part("thinking")     // indicador de tres puntos (D14)
	PartConfirmCard = widget.Part("confirm-card") // tarjeta «¿Confirmas?» con «Sí, ...» / «No»
	PartResultCard  = widget.Part("result-card")  // tarjeta D14 «Pediatría · color: azul → verde» + «Ver»
	PartCompose     = widget.Part("compose")      // envuelve composebar
)

// AssistantSession es el contrato estrecho que el panel necesita del arnés (agent).
// Mantiene components/assistantpanel desacoplado de agent y de wllama.
type AssistantSession interface {
	ScreenKey() string                                            // clave estable de la pantalla para guardar permisos locales (D6)
	AvailableTools() []ToolChoice                                 // herramientas actuales de la pantalla
	OnToolsChanged(fn func())                                     // suscribe al evento toolchange
	EnsureModelReady(onProgress func(loaded, total int64)) error  // dispara descarga/carga única
	SendMessage(text string, enabledTools []string, done func(TurnResult, error))
	ConfirmPending(done func(TurnResult, error))
	DeclinePending(done func(TurnResult, error))
}

type ToolChoice struct {
	Name        string
	Label       string
	AskFirst    bool // true → desmarcada por defecto y muestra «(siempre te pregunta antes)»
}

type TurnResult struct {
	Text        string
	PendingText string // no vacío → muestra tarjeta de confirmación
	ConfirmVerb string // p. ej. «Sí, borrar»
	Changes     []ChangeSummary
}

type ChangeSummary struct {
	Entity   string
	RecordID string
	Summary  string // p. ej. «Pediatría · color: azul → verde»
}

type AssistantPanel struct {
	Element
	Session      AssistantSession
	OnOpenRecord func(entity, recordID string) // botón «Ver» de D14
	/* estado interno con señales */
}

func New(session AssistantSession) *AssistantPanel
func (p *AssistantPanel) Trigger() Component // implementa layout.Assistant
func (p *AssistantPanel) Panel() Component   // implementa layout.Assistant
func (p *AssistantPanel) BindOpenRecord(open func(entity, recordID string))
```
- Cumple D5: `Trigger()` se oculta automáticamente (`widget.Hidden`) cuando `len(AvailableTools()) == 0`; el texto aprobado («Un asistente de IA puede usar esta pantalla por ti, con tus mismos permisos. Corre en este equipo: lo que escribes no sale a internet.») vive en `lang.Text` traducible (`langc`).
- Cumple D6: los checkboxes por `ScreenKey()` se guardan en `localStorage` bajo una constante nombrada (`storageKeyPrefix = "webtyp.assistant.screen."`).
- Cumple `components`: se registra en `components/conformance_test.go`, usa `widget/style` con tokens permitidos, sin colores literales.

### 2.5 `webtyp/widget`, `webtyp/components/targetlist` y `webtyp/layout/crudview` (D14)
- En `webtyp/widget/state.go`:
  ```go
  RecentlyChanged // fila modificada fuera de esta sesión o por el asistente (D14)
  // Attr(): StateAttr{key: "data-recently-changed", value: "true"}
  ```
- En `webtyp/components/targetlist`:
  ```go
  // MarkChanged desplaza la fila a la vista y aplica widget.RecentlyChanged durante 1,5 s.
  // Bajo @media (prefers-reduced-motion: reduce), el CSS muestra solo contorno estático.
  func (t *TargetList) MarkChanged(id string)
  ```
- En `webtyp/layout/crudview`:
  - `ListView` agrega `MarkChanged(id string)` (implementado por `targetlist` y `targetdate`).
  - `CrudView` expone `SelectID(id string)` para que el botón «Ver» (D14) abra el registro en el formulario.
  - Cuando `Reload` llega por cambio externo (`Notices` / `EntityChangedTopic`, no por el `save()` local de esta persona), `CrudView` detecta los IDs nuevos o con `Label`/`Description`/`Tone` cambiado y llama `list.MarkChanged(id)`. Vale automáticamente para otra sesión **y** para el asistente.

### 2.6 `webtyp/layout`, `webtyp/layout/platformd` y `webtyp/layout/app` (entrega armada — regla 9 de `api-harness`)
- En `webtyp/layout/assistant.go`:
  ```go
  package layout

  import "webtyp.com/dom"

  // Assistant es un asistente de IA entregado ya armado al chasis.
  // layout nunca importa wllama, agent ni assistantpanel: sin esta opción en web/browser/main.go
  // no queda ningún byte del asistente en el bundle.
  type Assistant interface {
  	Trigger() dom.Component
  	Panel() dom.Component
  	BindOpenRecord(open func(entity, recordID string))
  }
  ```
- En `webtyp/layout/platformd/platformd.go`:
  - Nuevo campo opcional `Assistant layout.Assistant` en `platformd.Platform`.
  - En el encabezado (`Render()`), `p.Assistant.Trigger()` se coloca **inmediatamente a la izquierda de `clsHelpSlot` (`(i)`)**.
  - En `root`, `p.Assistant.Panel()` se monta junto al `stage` como panel lateral no modal.
- En `webtyp/layout/app/menu.go` y `browser.go`:
  - `layoutapp.Tools` suma `Assistant layout.Assistant` (junto a `Screens []layout.DevScreen` y `ScreenWatchers []view.ScreenWatcher` de D19). No se inventa un tipo `Option` paralelo: toda pieza opcional del chasis entra por `layoutapp.Tools`.
  - Cuando `tools.Assistant != nil`, `layout/app` lo entrega a `platformd.Platform.Assistant`, conecta `BindOpenRecord(...)` con el `leafView` correspondiente (`leaf.view.SelectID(recordID)`) y, si `tools.Assistant` implementa `view.ScreenWatcher`, también recibe `ScreenShown(s)` al cambiar de pantalla.

#### Cómo queda en la app (`web/browser/main.go`) — prueba de regla 9 (alineado con D19 y `AGENT_TOOLS_DESIGN.md`)
```go
// Sin asistente (hoy — 0 bytes de wllama, agent ni assistantpanel):
browser.Run(config.App, screens.Browser, layoutapp.New(devtools.Menu()))

// Con asistente (una línea para armarlo + campo en Tools; borrarla quita 100 % del asistente del bundle):
tools := devtools.Menu()
agentTools := webmcp.New(screens.Browser.Caller, config.App)
assistant := browserassistant.New(agentTools, wllama.ModelSource{URL: modelURL, CacheKey: modelKey})
tools.ScreenWatchers = []view.ScreenWatcher{agentTools, assistant}
tools.Assistant = assistant
browser.Run(config.App, screens.Browser, layoutapp.New(tools))
```
Nota: `layout/app` y `platformd` nunca importan `wllama`, `agent` ni `assistantpanel` (ni siquiera detrás de un `if`). La única referencia concreta vive en el punto de composición de la app.

### 2.7 `webtyp/apptest` (`assistant.go`) y `webtyp/devflow` (`gotest`)
```go
package apptest

// AskAssistant abre el panel del asistente en la pantalla actual, habilita las herramientas
// indicadas si es la primera vez, envía text y espera la respuesta del modelo.
func (s *Session) AskAssistant(text string) *AssistantReply

// ExpectAgentCalled verifica que el asistente haya invocado la acción esperada del modelo.
func (r *AssistantReply) ExpectAgentCalled(def model.Definition, action model.Action) *AssistantReply
func (r *AssistantReply) Confirm() *AssistantReply
func (r *AssistantReply) Decline() *AssistantReply
```
- Nivel 2 (D11): corre la historia `N = 10` veces con el modelo real y pasa con **≥ 9/10** aciertos; solo se ejecuta cuando se pasa la bandera explícita de `gotest` (`-assistant-level2` o `-ia-model`, a fijar en fase 4) para no frenar el ciclo normal de `gotest -stories`.

---

## 3. Ledger de complejidad (`api-design` paso 3)

| Métrica | Delta | Detalle |
|---|---|---|
| Conceptos que el desarrollador de una app debe aprender | **+1 / −0** | `layoutapp.Tools.Assistant` (reutiliza `layoutapp.Tools` y `view.ScreenWatcher` de D19); el estado `widget.RecentlyChanged` es automático en `crudview`. |
| Archivos que la app debe tocar para activar/desactivar el asistente | **+1 / −0** | Solo `web/browser/main.go` (borrar las líneas quita todo del bundle). |
| Líneas en el sitio de llamada de la app | **+2 / −0** | Armar el asistente y asignarlo en `tools.Assistant` + `tools.ScreenWatchers`. |
| Formas de hacer lo mismo | **+0 / −0** | **0 caminos paralelos**: un único motor (`wllama`), un único arnés (`agent`), un único botón/panel (`assistantpanel`), un único mecanismo de resaltado D14 (`widget.RecentlyChanged` para agente y otras sesiones). |

---

## 4. Dónde va cada pieza (`api-design` paso 4)

### Evaluación en los tres ejes (Acoplamiento · DRY · Cero deuda)
- **Acoplamiento:** `layout` y `components/assistantpanel` dependen solo de interfaces estrechas (`layout.Assistant`, `assistantpanel.AssistantSession`); `agent` depende solo de `llm.Decider`, `llm.Client` y `agent.ToolSource`. Ninguna pieza inferior importa una pieza superior ni un motor concreto.
- **DRY:** `assistantpanel` reutiliza `bubblethread` y `composebar`; el resaltado D14 se implementa una vez en `widget` + `targetlist` + `crudview` y sirve tanto para el agente como para cualquier cambio en tiempo real de otra sesión; `wllama` se envuelve una sola vez y expone los contratos estándar de `llm`.
- **Cero deuda:** cambiar el motor de inferencia en el futuro (p. ej. de `wllama` a otro runtime WebGPU/WebNN) toca **1 solo repo** (el nuevo implementador de `llm.Decider` + `llm.Client`), sin tocar `agent`, `assistantpanel`, `layout` ni los módulos. No hay fallbacks silenciosos, no hay campo `nil` que arrastre bytes muertos al bundle.

### Diagrama de ubicación y dependencias

Contexto: muestra qué repo importa a cuál y dónde corre cada pieza del dominio del asistente. Se verifica al cerrar cada fase contra los `go.mod` reales (`grep -l`).

```mermaid
flowchart TD
    App["app web/browser/main.go<br/>(composition root · navegador)"]
    LayoutApp["layout/app<br/>(navegador)"]
    Platformd["layout/platformd<br/>(navegador)"]
    CrudView["layout/crudview<br/>(navegador)"]
    Layout["layout<br/>(contrato Assistant · navegador)"]
    AssistantPanel["components/assistantpanel<br/>(botón, panel, config D6, D14 · navegador)"]
    BubbleCompose["components/bubblethread + composebar<br/>(reutilizados · navegador)"]
    TargetList["components/targetlist<br/>(MarkChanged · navegador)"]
    Widget["widget<br/>(RecentlyChanged · isomorfo)"]
    Agent["agent<br/>(arnés D15 · isomorfo / goesm)"]
    AgentContext["agentcontext<br/>(contexto D19 · isomorfo)"]
    LLM["llm<br/>(contratos Decider, Client · isomorfo)"]
    Wllama["wllama<br/>(GGUF WebGPU/CPU · navegador)"]
    WebMCP["webmcp (lado lector)<br/>(propiedad de AGENT_TOOLS · navegador)"]

    App --> LayoutApp
    App --> AssistantPanel
    App --> Agent
    App --> Wllama
    App --> WebMCP
    LayoutApp --> Platformd
    LayoutApp --> CrudView
    LayoutApp --> Layout
    Platformd --> Layout
    CrudView --> TargetList
    CrudView --> Widget
    TargetList --> Widget
    AssistantPanel --> BubbleCompose
    AssistantPanel --> Widget
    Agent --> AgentContext
    Agent --> LLM
    AgentContext --> LLM
    Wllama --> LLM
```

Recorrido:
1. `web/browser/main.go` (punto de composición) ensambla `wllama.Engine`, `webmcp` (lector), `agent.Agent` y `assistantpanel.AssistantPanel`, y lo entrega a `layoutapp.New(..., layoutapp.WithAssistant(...))`.
2. `layout`, `layout/app` y `layout/platformd` conocen solo la interfaz `layout.Assistant`: nunca importan `wllama`, `agent` ni `assistantpanel`.
3. `components/assistantpanel` compone `bubblethread` y `composebar`, y habla con `agent` a través de `AssistantSession`.
4. `agent` habla con el modelo solo a través de `llm.Decider` + `llm.Client` y con las herramientas de pantalla solo a través de `agent.ToolSource`.
5. `crudview` y `targetlist` usan `widget.RecentlyChanged` ante cualquier cambio externo (otra sesión o el asistente).

---

## 5. Qué borra este cambio (`api-design` paso 5)

Esta ola introduce una **capacidad genuinamente nueva** (asistente de IA en el navegador conectado por WebMCP); no reemplaza código productivo previo en `layout` ni en `components`, por lo que no borra símbolos existentes en esos repos. En relación con el ecosistema previo:
- Deja en pausa (sin tocar en esta ola, D10/D15) el camino de inferencia Go propia (`agentworker`, `decoder`, `qwen`, `lfm`, `weights`, `weightsc`), evitando mantener dos runtimes de inferencia activos a la vez.
- Evita cualquier glue manual de JS/DOM o handlers por pantalla en las apps consumidoras: la única integración en la app es una línea en `web/browser/main.go`.

---

## 6. Plan de verificación por fase

- **Fase 1 (`wllama`):** prueba en navegador real (demo propia con herramientas falsas `service_catalog.specialty.create|read|update|delete`) validando carga WebGPU/CPU, caché local con `DownloadProgress`, `Decide` (`createSystemOne`) y `Generate` (`ResponseSchema`).
- **Fase L (`wllama/docs/PERFORMANCE.md`):** medir Qwen3.5-2B y Qwen3.5-4B sobre las 36 preguntas de `agenteval/testdata/slm` (meta ≥ 32/36) + frases IA-CATALOG-01…03 en máquina con WebGPU y en VM solo CPU (tamaño de descarga, memoria de pestaña, tiempo por respuesta).
- **Fase 1b (`llm`, `agent`):** `gotest` nativo con dobles de `llm.Decider`/`llm.Client`/`agent.ToolSource` + compilación `goesm` del arnés.
- **Fase 2 (`components/assistantpanel`):** `components/conformance_test.go` + pruebas de comportamiento (ocultar botón sin herramientas, configuración guardada por pantalla, confirmación `consequentialHint`, tarjeta D14 + «Ver»).
- **Fase 3 (`widget`, `components/targetlist`, `layout`):** pruebas de encabezado en `platformd` y de resaltado + `prefers-reduced-motion` en `crudview`/`targetlist`.
- **Fase 4 (`apptest`, `devflow`):** pruebas de `AskAssistant`/`ExpectAgentCalled` y runner de nivel 2 (N=10, pasa con ≥ 9/10).
