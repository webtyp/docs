# Mejoras de arquitectura — master plan
> **Status:** IN PROGRESS · 2026-12-23 · P58–P61 (pools, AGENTS.md viejo, etiquetas viejas en cascadas, `avatar.Check`) esperan respuesta, vienen de los pasos 100b–107 de EXECUTION_ORDER · D97 (P55 A, un solo layout de panel) corregido en skills y docs (P56 A: lo impone el generador) · D96 🟢 local completa · D98 (P57 A: `OffMenu` + `OpenRecord`) 🟢 local · D95 🟢 local en `appointment_booking`, se publica con la cascada de RECEPTION_DESK · D92 bloqueado por prerrequisitos de `iam`

Corrige defectos de diseño entre librerías. Diseño vigente: [CRUD_BY_DECLARATION_DESIGN.md](CRUD_BY_DECLARATION_DESIGN.md) · diagrama: [diagrams/TRANSPORT_CRUD_ARCHITECTURE.md](diagrams/TRANSPORT_CRUD_ARCHITECTURE.md).

**Para retomar:** skills **master-plan**, **api-design**, **api-harness**, **plan-authoring**. Cada fila nombra el plan o el repo donde se construye.

## Preguntas abiertas

**P58 — Los pools de `binary` y `json` chocan con tres reglas a la vez.** Lo que se ve: `binary` y `json` no reciben subidas de versión (`sides ❌`). La causa: cada uno tiene `pool.back.go` (`sync.Pool`) y `pool.front.go` con etiqueta; `binary` en el navegador crea uno nuevo por llamada y `json` usa una pila de slices **que no es segura con varios hilos** (no sirve en el servidor). Reglas en juego: **project-layout** «Sides» (un par se vuelve una implementación, «la liviana del navegador, nunca la de stdlib»), **wasm** (sin asignaciones en un camino que se repite; su STATUS solo reemplaza `fmt`, `encoding/json`, `reflect`, `strconv`, así que `sync` no está prohibido) y seguridad con varios hilos en el servidor. Lo llaman `binary/binary.go:19,59`, `json/encode.go:143`, `json/decode.go:46`.
```go
// A: un pool.go sin etiqueta con sync.Pool en los dos lados
var writerPool = sync.Pool{New: func() any { return &jsonWriter{} }}
// B: un pool.go sin etiqueta y sin pool (la versión del navegador de binary): asigna en cada llamada
func getWriter() *jsonWriter { return &jsonWriter{} }
// C: el main elige: json.UsePool(pool)   // API pública nueva que cada app llama
```
**Recomiendo A**: es la única que cumple a la vez «sin asignaciones repetidas» (wasm) y la seguridad del servidor; `sync` no está en la lista de reemplazos de wasm, así que «nunca la de stdlib» de project-layout no lo alcanza, pero esa frase debe aclararlo para que no se lea al revés. B rompe la regla de memoria; C agrega API a cada `main` para algo que no cambia por plataforma (Acoplamiento). DRY: una implementación en vez de dos por repo. Cero deuda: se borran 4 archivos con etiqueta y la pila insegura de `json`. Respuesta:

**P59 — 92 `AGENTS.md` copian un bloque base viejo que contradice el gate.** Lo que se ve: el bloque copiado en 92 repos (p. ej. `backoff`, `changelog`, `sqlite`, `definitioncheck`) dice «`css.go`, `svg.go`, `js.go`, `html.go` carry `//go:build !wasm`», justo lo que D34 rechaza; la skill **agents-md** ya dice `buildassets/` sin etiqueta. No es la causa de las etiquetas que frenan las cascadas (6 de los 7 archivos son anteriores a D34; solo `pdf/tests/browser/css.go`, 2026-12-21, es posterior), pero un agente en la nube que lea esa copia volverá a escribirlas. Hoy el bloque solo se refresca a mano antes de `codejob dispatch`. Por **bug-fix-flow** («una convención que nadie revisa → la rechaza la herramienta que la lee»), la que lo lee es el despacho.
```text
# A: codejob dispatch reescribe el bloque base si difiere, antes de publicar el árbol
$ codejob dispatch   →  "AGENTS.md: base block refreshed"
# B: gotest falla en style si el bloque difiere   →  bloquea de golpe 92 repos por un texto
# C: devskills reescribe los 92 AGENTS.md en cada sincronización   →  toca repos ajenos a la skill
```
**Recomiendo A**, más un único refresco de las 92 copias: el despacho es el único momento en que alguien lee el archivo (los agentes locales leen las skills), así que nunca sale viejo y no frena publicaciones. Acoplamiento: `codejob` ya escribe en el repo al despachar. DRY: el bloque sigue escrito solo en la skill. Respuesta:

**P60 — Las etiquetas viejas dejan a un repo fuera de toda cascada, mientras la skill dice que esperen a su próximo cambio.** Lo que se ve: unos 15 repos (`binary`, `json`, `money`, `notify`, `devtui`, `avatar`, `artifacts`, `pdf`, `form`…) quedan en versiones viejas de sus dependencias tras cada cascada. La causa: **project-layout** dice «las etiquetas viejas se van con el próximo cambio, no con una ola» y las describe como aviso (`sides ⚠️ N`), pero el gate de la cascada las trata como error (`sides ❌` en archivos que no son tests) y revierte la subida. Un repo sin cambios propios nunca se limpia y nunca sube (fila «Etiquetas viejas»).
```text
# hoy:  📦 money → sides ❌   (la subida de calendar/time se revierte)
# A: en una subida de la cascada, sides de archivos que el cambio no tocó es aviso; el próximo cambio propio del repo los limpia
#    📦 money → updated ✅  (sides ⚠️ 1)
# B: se limpian todos ahora en una ola (se cambia la regla de la skill: «con una ola cuando frenan cascadas»)
# C: se queda así: cada repo atrás hasta su próximo cambio
```
**Recomiendo A**: cumple la regla escrita (limpiar con el próximo cambio) sin dejar repos atrás; las pruebas siguen corriendo en la subida, solo `sides` de lo no tocado baja a aviso. B contradice la skill y mezcla una ola de limpieza con cada cascada; C deja dependencias viejas indefinidamente (riesgo de seguridad). Se implementa en `devflow` (gate de cascada). Respuesta:

**P61 — Dónde vive `avatar.Check`, una herramienta de validación de línea de comandos.** Lo que se ve: `avatar` no recibe subidas (`check.go` con `//go:build !wasm`; usa `os` y `go/format`). Solo la llaman `cmd/avatarc/main.go:22` y `tests/avatarc_test.go:52,77`. **isomorphic-libraries**: «el código que solo corre una herramienta generadora o validadora va en su propia librería»; `backend/` es composición de servidor y edge, no herramientas.
```go
// A: dentro del comando: cmd/avatarc/check.go (package main); el test pasa a correr el comando (os/exec + t.TempDir)
// B: avatar/backend.Check(prefix, svgFile)          // lo que proponía el plan; contradice «backend = servidor»
// C: repo nuevo webtyp.com/avatarcheck              // decisión del dueño (repo nuevo)
```
**Recomiendo A**: es una herramienta de un solo comando; vivir en su `main` la saca de la librería sin inventar un paquete, y el test prueba lo que usa la persona (el comando). Respuesta:

**D87 — ¿Dónde se declara el plazo de vida de un archivo subido?** Contrato público.
A) En `model.Definition`, junto a `Allow`/`Rules` (`FileLifetime: model.DeleteWhenDue(…)` / `ListWhenDue(…)`); `definitionc`/`definitioncheck` exigen que toda entidad con archivo lo tenga.
B) En el constructor del campo (`input.ScanFile(10<<20, input.ListWhenDue(15*model.Year))`): lo exige el compilador, pero la sonda de `definitionc` solo copia expresiones del paquete del constructor.
También queda abierto quién da la fecha de «15 años tras la última atención del paciente», que mira otra entidad. Sin recomendación todavía: el detalle está en [`crud/docs/PLAN_FILE_RETENTION.md`](https://github.com/webtyp/crud/blob/main/docs/PLAN_FILE_RETENTION.md). Respuesta:

**Nombre de `appkit/browser`.** El paquete no lleva el nombre de un lado (raíz, `frontend/`, `backend/`, `buildassets/`). ¿Se renombra (p. ej. `appkit/session`) y se mudan sus consumidores (el `main` que genera `appkitc`, `mjosefa-cms` `config/browser.go` y `tests/menu_test.go`, `misitio`)? Plan: `appkit/docs/PLAN_SIDES.md` (solo queda el renombre). Sin recomendación todavía. Respuesta:

**A6.12 — ¿Qué módulo es dueño de la entidad «recurso del sitio» de `misitio`?** `misitio` no usa `crud` ni `appkit`: tiene rutas a mano, `routes.UploadAsset` con cupo por sitio y el rol `RoleEditor` de `site_manager`.
A) `site_manager`: su `Allow` lee la membresía y el cupo es una `Rule` de `Create`.
B) `misitio`: entidad propia; `site_manager` solo responde `MemberOf`.
También queda abierto cómo llega `r2.Files` sin `appkit` (¿`crud.SetDefaultFiles` en `web/edge/main.go`?). Plan: `veltylabs/misitio/docs/PLAN_CRUD_FILES.md`. Sin recomendación todavía. Respuesta:

## Decisiones por implementar

| # | Decisión | Dónde se implementa |
|---|---|---|
| D98 (P57 A) | **Una pantalla puede existir sin verse en el menú, y otra pantalla puede editar un registro en su formulario oficial.** `appkit.Browser.OffMenu []string`: pantallas construidas que no se dibujan en el menú (sigue fallando fuerte si una no está ni en `Menu` ni en `OffMenu`, o si está en los dos). `view.BrowserDeps.OpenRecord(module, id, onSaved, onCancel)`: el mismo formulario de `OpenForm` con el registro `id` cargado (`view.RecordForm.ID`); se guarda solo, como en su pantalla, y «Listo» devuelve id y nombre. El registro se trae del servidor aunque no esté en la lista: capacidad opcional `view.Fetcher.Fetch(id, done)` (lee con `crud.ReadArgs.ID`) y `crudview.EditID(id, done)`. Precedente: Django admin `has_module_permission` en `False`, react-admin `<Resource>` sin `list` | `view`, `layout`, `appkit`; lo usa RECEPTION_DESK D3/D6 |
| D97 (P55) | **Un solo layout de panel, parte del framework, configurado por datos** (como el panel de WordPress, Django admin o Shopify): la app da nombre, logo, paleta y orden del menú, y no lo reemplaza. Lo impone el generador (P56 A): `appkitc` siempre escribe `browser.Run(config.App, config.Browser, layoutapp.New(devtools.Menu()))`, la firma de `Run` no cambia y `appkit` sigue sin importar `layout`; los temas son solo para el sitio público (PUBLIC_PRESENCE). En contra, aceptado: un cambio de `layout/app` toca a todas las apps a la vez | Corregido en texto: skill **core-principles**, `layout/README.md`, `appkit/docs/ARCHITECTURE.md`, `view/session.go` (comentario). Pendiente: `misitio` y `landing` (Fases) |
| D96 (P51) | **`view.BrowserDeps.OpenForm` abre el formulario de alta oficial de otro módulo** (el de su pantalla del menú), con valores iniciales; al guardar devuelve id y nombre. Se borran los formularios de alta hechos a mano. Cómo (P54 A, como Django admin y react-admin): `view` suma la capacidad opcional `RecordForms`; `layout/app` la cumple con un modo «solo alta» de `crudview` (valores iniciales, «Cancelar», `onSaved` con id y nombre); `appkit/browser` la detecta y llena `OpenForm` con el `Presenter` de la pantalla del módulo; el paso de pacientes abre el alta con su propio campo RUT. Se borran `client_directory/ui/step.go` `registerForm`/`register`, `staff_manager/ui/professional_form.go`, la rama `OpenForm` de `appointment_booking/ui/deskview.go` y el formulario falso de `seed/demo.go`. Va con `docs/PLAN.md` por repo | `view`, `layout`, `appkit`, `client_directory`, `staff_manager`, `appointment_booking`; destraba RECEPTION_DESK D2 (hecho); D3 espera P57 |
| D95 (P50) | **Una entidad con tabla no lleva `model.StructSlice`**: Postgres rechaza el slice (`model/field.go:554`). `reservation_move` pasa a una fila plana por reserva movida; `definitioncheck` lo rechaza (publicado v0.0.19) | 🟢 local en `appointment_booking` (`definition.go`, `rule_reservation_move_create.go`, `ui/deskmove.go`, `tests/reservation_move_test.go`); sale con la cascada de RECEPTION_DESK |
| D92 (P48 A, P49 A) | **El panel de `iam` pasa al chasis común**: administra solo proyectos y su gente, con `appkit/browser` + `layout/app` + `access/ui` y un módulo nuevo `iam/modules/projects`; «quién soy» es la entidad `me`; se borran `modules/panel/`, `/api/admin/*` y los tipos `Admin*`. Antes, una prueba de que una mutación `crud` desde otro `*.velty.cl` se rechaza | `veltylabs/iam/docs/PLAN_ADMIN_PANEL.md` (6 etapas) |

## Fases

Trabajo encontrado sin decisión pendiente; cada fila se hace con el próximo cambio del repo.

| Fase | Repo | Qué | Estado |
|---|---|---|---|
| D98 `OffMenu` + `OpenRecord` | `view`, `layout`, `appkit` | Ejecución local de D98 | 🟢 local. `view`: `browser.go` (`OpenRecord`), `session.go` (`RecordForm.ID`), `view.go` (`Fetcher`, `ErrRecordNotFound`), `presenter.go` (`Fetch` lee con `ReadArgs.ID`), `lang.json`, `tests/fetch_test.go` (2). `layout`: `crudview/crudview.go` `EditID` + `crudview/edit_id_test.go` (2); `app/recordform.go` (con `ID` edita, solo «Listo», el error se muestra), `tests/recordform_test.go` (+2). `appkit`: `browser/browser.go` (`OffMenu`, `ErrOffMenuWithoutMenu`, llena `OpenRecord`), `browser/menu.go` (`groupMenu` con `offMenu`), `browser/openform.go` (`recordOpener` y `open` común), `tests/menu_test.go` (+2), `browser/openform_test.go` (+1), `docs/TESTS.md`, `docs/ARCHITECTURE.md`. Pruebas: `go test` ✅ en los tres; `gotest` de `view` y `appkit` ❌ solo en style por archivos previos (`view/tests/payload_json_test.go`, `appkit/frontend/device.go`). Uso: RECEPTION_DESK F3 |
| D96 `OpenForm` | `view`, `layout`, `appkit`, `client_directory`, `appointment_booking`, `mjosefa-cms`, `staff_manager`, `room_layout` | Ejecución local de D96 | 🟢 local. `view`: `browser.go` (`OpenForm(module, start, onSaved, onCancel)`), `session.go` (`RecordForm`, `RecordForms`). `layout`: `crudview/crudview.go` `NewWith` + `crudview/new_with_test.go`; `app/browser.go` (puntero, guarda `platform`), `app/recordform.go` («Cancelar»/«Listo»), `tests/recordform_test.go`, `lang.json` («Done»), README. `appkit`: `browser/browser.go` (detecta `RecordForms`, `ErrNoCreationForm`), `browser/openform.go`, `browser/openform_test.go`, `docs/TESTS.md`, `docs/ARCHITECTURE.md`. `client_directory`: `ui/step.go` sin formulario propio (`NewPatientStep(d)`, `SetOnCreate(module, start)`), pruebas, `TESTS.md`, `lang.json`, `ARCHITECTURE.md`. `appointment_booking`: `ui/steps.go`, `ui/step_patient.go`, `ui/deskview.go`, `seed/demo.go` (el formulario de la demo **se queda**: la demo no tiene módulo de pacientes), `ARCHITECTURE.md` §5c. `staff_manager`: `ui/browser.go` (el profesional nuevo nace «Activo», `WithNewRecord`); borrados `ui/professional_form.go`, `ui/buildassets/css.go`, `tests/ui_css_test.go` (+ fila de `TESTS.md`, clave «Add professional»). `room_layout`: `ui/browser.go` (`Steps{OccupantModule}` reemplaza a `OccupantForm`), `ui/rootview.go`, `ui/stage4_operacion.go` (el diálogo muestra `d.OpenForm`), README. `mjosefa-cms`: `config/browser.go` (`OpenForm` en la reserva; `Steps{OccupantModule: staffmanager.Definition.Name}` en el mapa). `replace webtyp.com/view` en `layout` (+`tests`), `appkit`, `client_directory` (+`stories`), `appointment_booking` (+`stories`), `room_layout` (+`stories`), `mjosefa-cms`. Pruebas: `gotest` ✅ en `view`, `appkit` (style ❌ previo: `frontend/device.go` importa `syscall/js`), `client_directory`/`appointment_booking`/`room_layout`/`staff_manager` `-no-stories` ✅, `go test ./crudview/ ./tests/` ✅ en `layout`. En vivo ✅ (21:30): RUT 23.456.789-6 sin ficha → «+ Agregar» → formulario oficial con el RUT → «Cancelar» vuelve al comprobante; 0 filas nuevas; Ocupación → sala → «+ Agregar profesional» → formulario oficial de Personal con «Activo» marcado → «Cancelar» cierra el diálogo. |
| Etiquetas viejas | `webmcp`, `components`, `artifacts`, `agentworker`, `server`, `goflare-demo`, `auth`, `auth/stories`, `crypto` | Un repo con etiquetas `wasm`/`!wasm` no recibe la subida de versión de una cascada `gopush`; se limpian con la regla «Sides» de **project-layout** | 🔴 con su próximo cambio |
| Tenant en argumentos | `pharmacy_manager` (`ListExpiringArgs{TenantId}`), `alert_manager` (`module.go:349,458`) | El tenant sale de `Deps.TenantID` y el usuario de `ctx.UserID()` (R7 de MODULE_REVIEW) | 🔴 un plan por módulo |
| Módulos que importan módulos | `appointment_booking` (`ui/*.go`, `seed/seed.go`), `clinical_encounter` (`migrate/migrate.go`) | Contra **module-layout**; diseño primero: qué interfaz pide cada uno y qué pasa a la app (R9 de MODULE_REVIEW) | 🔴 diseño, con capturas si mueve pantallas |
| `dom.Log` callado | `dom` | `Log` no llega a la consola del navegador (ni en la app ni en la demo de `client_directory`); medir dónde se pierde (`dom/afterfunc*` o el `Log` del paquete) | 🔴 sin plan |
| `securityevent` sin campo | `securityevent` | `input_validation_fail` no nombra el campo rechazado | 🔴 sin plan |
| Panel propio de `misitio` | `veltylabs/misitio` | Su panel no usa `appkit` ni `layout/app` (rutas a mano), contra D97. Se pasa al chasis común como `iam` (D92); A6.12 se responde dentro de esa migración | 🔴 plan después de A6.12 |
| `landing` es del sitio público | `layout/landing`, `veltylabs/sitetheme` | Con D97 `layout` es el panel; `landing` es el primer tema del sitio público y se muda cuando PUBLIC_PRESENCE decida su P3 | 🔴 espera PUBLIC_PRESENCE |
| Plan cumplido | `appkitc` | `docs/PLAN_CONFIG_BACKEND.md` (D91) ya está hecho y publicado: se borra con el próximo cambio | 🔴 con su próximo cambio |

**Cerrado (publicado, sin pendientes):** D1–D89 (detalle en git y en los docs de cada repo) · D90 `orm` v0.12.80 (`qb.ReadList`) y `definitionc` sin helpers de `orm` · D91 `appkitc` v0.0.167 (`config/backend`) · D91-sides `devflow` v0.4.271 · D94 `definitionc` v0.1.60 (`generatesAllow`) · D95 (regla) `definitioncheck` v0.0.19.

## Bloqueos

- 2026-12-15 · D92: faltan los `replace` de ACCESS_STEP_UP F2–F3 en `veltylabs/iam/go.mod`. `veltylabs/iam/docs/PLAN_SIDES.md` quedó cumplido (`config/backend/`, sin etiquetas salvo `config/deploy.go` con `deploy`); se borra en el paso 8b de EXECUTION_ORDER.

## Relación con otras olas

- EXECUTION_ORDER (pasos 100b–107): P58, P60 y P61 deciden cómo se desbloquean sus repos; P59 corrige el bloque base de AGENTS.md.

- RECEPTION_DESK: D96 en local cerró su D2; D3 (quitar «Pacientes» del menú) queda libre; D95 sale en su cascada.
- ACCESS_STEP_UP: D92 necesita sus F2–F3.
- PUBLIC_PRESENCE: P55 A deja los temas para el sitio público.
- MODULE_REVIEW (cerrada 2026-12-15): de ahí vienen «Tenant en argumentos» y «Módulos que importan módulos».
