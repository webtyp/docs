# Plan — paso 83a: historias «cerrado por defecto» `H-STAFF-02` y `H-CATALOG-02`

Master: [EXECUTION_ORDER_MASTER_PLAN.md](EXECUTION_ORDER_MASTER_PLAN.md) paso 83. Catálogo: [TEST_DOMAIN_MASTER_PLAN.md](TEST_DOMAIN_MASTER_PLAN.md). Skill **testing**.
Repos: `veltylabs/modules/staff_manager/stories`, `veltylabs/modules/service_catalog/stories`, `veltylabs/mjosefa-cms/tests`.
Lo que se prueba ya existe en el código (`staff_manager/rule_staff_member_create.go:34` `SuspendSignIn`; `service_catalog/errors.go:21` `ErrActiveNeedsPrice`): este plan solo escribe historias. Si una historia sale roja, **no arregles el módulo**: anota `🚫` con el error literal.

Las historias corren con la interfaz en inglés: los mensajes se comparan con la constante del error, nunca con un texto copiado.

## Etapa 1 — `staff_manager/stories`: profesional inactivo no entra hasta activarlo (`H-STAFF-02`)

1. `stories/given.go`:
   - Reemplazar el cuerpo de `AddProfessionalWithSpecialty` por `addProfessional(admin, rut, name, specialty, true)` y crear, debajo, la función privada con el cuerpo de hoy, donde `admin.Check(staffmanager.StaffMember_.IsActive)` pasa a ser `if active { admin.Check(staffmanager.StaffMember_.IsActive) }`:
     ```go
     // addProfessional agrega un profesional en «Personal»; active marca «Activo» (sin marcarla nace inactivo).
     func addProfessional(admin *apptest.Session, rut, name, specialty string, active bool) {
     ```
   - Agregar:
     ```go
     // AddInactiveProfessional agrega un profesional en «Personal» sin marcar «Activo», como cuando el administrador
     // todavía no lo habilita.
     func AddInactiveProfessional(admin *apptest.Session, rut, name, specialty string) {
     	addProfessional(admin, rut, name, specialty, false)
     }

     // ActivateProfessional marca «Activo» al profesional llamado name en «Personal», desde la sesión del administrador.
     func ActivateProfessional(admin *apptest.Session, name string) {
     	admin.OpenScreen(ui.ID)
     	admin.Find(clsRow).WithText(name).Click()
     	admin.FindField(staffmanager.StaffMember_.Name).ExpectValue(name) // la ficha de esa persona quedó abierta
     	admin.Check(staffmanager.StaffMember_.IsActive)
     }
     ```
   - En `Given`, tres campos nuevos al final:
     ```go
     	// GiveRoomWithThisPC le da a la persona name un box en este equipo, para que el equipo no le impida entrar.
     	GiveRoomWithThisPC func(admin *apptest.Session, name string)
     	// ExpectSignInRefused abre una sesión nueva, escribe rut en la entrada y comprueba que no entra.
     	ExpectSignInRefused func(app *apptest.RunningApp, rut string)
     	// ExpectSignInWorks abre una sesión nueva, escribe rut en la entrada y comprueba que entra.
     	ExpectSignInWorks func(app *apptest.RunningApp, rut string)
     ```
   - `All`: agregar `InactiveProfessionalCannotSignIn`.
2. Archivo nuevo `stories/h_staff_02_inactive_cannot_sign_in.go`:
   ```go
   package stories

   import "webtyp.com/apptest"

   // InactiveProfessionalCannotSignIn: un profesional creado sin «Activo» nace con su entrada suspendida; al activarlo
   // entra. Que entre después prueba que lo frenaba estar inactivo y no el equipo.
   var InactiveProfessionalCannotSignIn = apptest.Story[Given]{
   	ID:   "H-STAFF-02",
   	Says: "Crear un profesional sin marcar «Activo» lo deja inactivo y sin poder entrar hasta activarlo",
   	Run: func(app *apptest.RunningApp, g Given) {
   		admin := app.NewSession()
   		g.SetUpAdmin(admin)

   		g.AddSpecialty(admin, "md", "Medicina general")
   		AddInactiveProfessional(admin, "12345678-5", "Dra. Ana Rojas", "Medicina general")
   		g.GiveRoomWithThisPC(admin, "Dra. Ana Rojas")
   		g.ExpectSignInRefused(app, "12345678-5")

   		ActivateProfessional(admin, "Dra. Ana Rojas")
   		g.ExpectSignInWorks(app, "12345678-5")
   	},
   }
   ```
3. `docs/` del módulo de historias (o `README.md` de `stories/`, donde hoy se lista `H-STAFF-01`): agregar la fila `H-STAFF-02`.

## Etapa 1b — corrección tras la primera ejecución (2026-12-16)

`H-STAFF-02` falló en `GiveRoomWithThisPC`: el mapa no ofrece a un profesional inactivo (es lo correcto). Y una entrada rechazada no dice por qué (`auth.WriteIssueError`: una cuenta suspendida recibe el mismo 401 que un equipo no registrado), así que la historia no puede probar la suspensión por la entrada; eso lo prueba `staff_manager/tests/test_staff_sign_in_test.go` `TestStaffSignIn_InactiveSuspendsAccount`. La historia prueba lo que se ve: el inactivo no se ofrece, un activo sí (control: sin él, «no aparece» pasaría siempre), y al activarlo se le da box y entra.

1. `veltylabs/modules/room_layout/stories/given.go`: partir `GiveRoomWithThisPC` (`:107`) en dos funciones nuevas, sin cambiar lo que hace:
   ```go
   // PrepareRoomWithThisPC configura el mapa: un piso, un box y un PC enlazado a este equipo; deja la pantalla en «Operación».
   func PrepareRoomWithThisPC(admin *apptest.Session) {
   	// desde admin.OpenScreen(ui.OccupancyID) hasta admin.FindButton(ui.ButtonBackToSummary).Click(), tal cual
   }

   // AssignRoomShift da a occupantName una franja en el primer box, desde «Ocupación».
   func AssignRoomShift(admin *apptest.Session, occupantName string) {
   	admin.OpenScreen(ui.OccupancyID)
   	openOccupantList(admin)
   	admin.Find(selectsearch.ClsSsOption).WithText(occupantName).Click()
   	admin.FindButton(ui.ButtonRoom(firstRoom)).Click()
   	admin.Find(weekgrid.ClsCanvas).DragThrough(apptest.Point{X: 0.15, Y: 0.05}, apptest.Point{X: 0.15, Y: 0.45})
   	admin.ExpectPageText(occupantName)
   }

   // ExpectOccupantOffered y ExpectOccupantNotOffered abren la lista de ocupantes de «Ocupación» y comprueban si name está.
   func ExpectOccupantOffered(admin *apptest.Session, name string) {
   	admin.OpenScreen(ui.OccupancyID)
   	openOccupantList(admin)
   	admin.Find(selectsearch.ClsSsOption).WithText(name).ExpectVisible()
   }

   func ExpectOccupantNotOffered(admin *apptest.Session, name string) {
   	admin.OpenScreen(ui.OccupancyID)
   	openOccupantList(admin)
   	admin.Find(selectsearch.ClsSsOption).WithText(name).ExpectCount(0)
   }

   // openOccupantList abre la lista de ocupantes: el encabezado la abre (el toggle es una casilla oculta).
   func openOccupantList(admin *apptest.Session) { admin.Find(selectsearch.ClsSsHeader).Click() }
   ```
   `GiveRoomWithThisPC` queda: `PrepareRoomWithThisPC(admin)` y luego las líneas de hoy desde `admin.Find(selectsearch.ClsSsHeader).Click()` (no cambia su comportamiento: la usan otras historias).
2. `staff_manager/stories/given.go`, `Given`: borrar `GiveRoomWithThisPC` y `ExpectSignInRefused`; agregar
   ```go
   	// PrepareRoom deja el mapa con un box y un PC de este equipo (abre antes el día: una instalación nueva no tiene horario).
   	PrepareRoom func(admin *apptest.Session)
   	ExpectOccupantOffered    func(admin *apptest.Session, name string)
   	ExpectOccupantNotOffered func(admin *apptest.Session, name string)
   	AssignRoomShift          func(admin *apptest.Session, name string)
   ```
3. `staff_manager/stories/h_staff_02_inactive_cannot_sign_in.go`: `Says: "Un profesional creado sin «Activo» no se ofrece para darle box ni entrar hasta activarlo"` y `Run`:
   ```go
   		admin := app.NewSession()
   		g.SetUpAdmin(admin)

   		g.AddSpecialty(admin, "md", "Medicina general")
   		AddProfessionalWithSpecialty(admin, "33333333-3", "Dr. Luis Soto", "Medicina general") // RUT sin uso en otras historias (11111111-1 es el del administrador)
   		AddInactiveProfessional(admin, "12345678-5", "Dra. Ana Rojas", "Medicina general")
   		g.PrepareRoom(admin)
   		g.ExpectOccupantOffered(admin, "Dr. Luis Soto") // la lista cargó: sin esto, «no aparece» pasaría siempre
   		g.ExpectOccupantNotOffered(admin, "Dra. Ana Rojas")

   		ActivateProfessional(admin, "Dra. Ana Rojas")
   		g.AssignRoomShift(admin, "Dra. Ana Rojas")
   		g.ExpectSignInWorks(app, "12345678-5")
   ```
4. `mjosefa-cms/tests/stories_test.go`: borrar `giveRoomWithThisPC` y `expectSignInRefused`; agregar
   ```go
   // prepareRoom abre el día y deja el mapa con un box y un PC de este equipo.
   func prepareRoom(admin *apptest.Session) {
   	calendarstories.OpenDay(admin, 1, "08:00", "18:00") // una instalación nueva no tiene horario: el mapa no ofrecería bloques
   	roomstories.PrepareRoomWithThisPC(admin)
   }
   ```
   y en `staffstories.Given{…}`: `PrepareRoom: prepareRoom, ExpectOccupantOffered: roomstories.ExpectOccupantOffered, ExpectOccupantNotOffered: roomstories.ExpectOccupantNotOffered, AssignRoomShift: roomstories.AssignRoomShift, ExpectSignInWorks: expectSignInWorks,`.
5. Verificación: `gotest` en `room_layout`; `go test -tags stories -run 'TestStories/H-STAFF-02|TestStories/H-ROOM|TestStories/H-ACCESS' ./tests/` en `mjosefa-cms` (las de `H-ROOM` y `H-ACCESS` usan `GiveRoomWithThisPC`: deben seguir como estaban).

## Etapa 2 — `service_catalog/stories`: servicio con precio 0 no se activa (`H-CATALOG-02`)

1. `stories/given.go`: el cuerpo de `AddService` pasa a una función privada; `AddService` queda en una línea, `addService(admin, sku, name, price, true)`:
   ```go
   // addService agrega un servicio en «Servicios»; active marca «Activo» y, si es true, cierra la ficha al final
   // (un servicio inactivo deja su ficha abierta para seguir editándolo).
   func addService(admin *apptest.Session, sku, name, price string, active bool) {
   ```
   Dentro, el cuerpo de hoy con dos cambios: `if active { admin.Check(servicecatalog.Service_.IsActive) }` y la última línea (`admin.FindButton(crudToggle).Click()`) solo `if active`. Agregar:
   ```go
   // AddInactiveService agrega un servicio en «Servicios» sin marcar «Activo» y deja su ficha abierta.
   func AddInactiveService(admin *apptest.Session, sku, name, price string) {
   	addService(admin, sku, name, price, false)
   }
   ```
   `All`: agregar `ServiceWithoutPriceCannotBeActive`.
2. Archivo nuevo `stories/h_catalog_02_without_price_inactive.go` (sin etiqueta `//go:build`):
   ```go
   package stories

   import (
   	servicecatalog "github.com/veltylabs/service_catalog"
   	"webtyp.com/apptest"
   )

   // ServiceWithoutPriceCannotBeActive: un servicio con precio 0 nace inactivo y no se puede activar, porque un
   // servicio activo se reserva y se cobra.
   var ServiceWithoutPriceCannotBeActive = apptest.Story[Given]{
   	ID:   "H-CATALOG-02",
   	Says: "Un servicio con precio 0 nace inactivo; intentar activarlo con precio 0 se rechaza",
   	Run: func(app *apptest.RunningApp, g Given) {
   		admin := app.NewSession()
   		g.SetUpAdmin(admin)

   		AddSpecialty(admin, "md", "Medicina general")
   		AddInactiveService(admin, "MD002", "Evaluación sin costo", "0")
   		admin.Check(servicecatalog.Service_.IsActive)
   		admin.ExpectPageText(string(servicecatalog.ErrActiveNeedsPrice))
   	},
   }
   ```
3. `README.md` de `stories/`: fila `H-CATALOG-02`.

## Etapa 3 — `mjosefa-cms/tests/stories_test.go`: conectar

1. Junto a `addProfessionalWithRoom` (`:259`), agregar:
   ```go
   // fieldRUT es el campo donde la persona escribe su RUT para entrar (auth.RUTLoginData).
   const fieldRUT = "code"

   // giveRoomWithThisPC abre el día y le da a name un box en este equipo: así el equipo no le impide entrar.
   func giveRoomWithThisPC(admin *apptest.Session, name string) {
   	calendarstories.OpenDay(admin, 1, "08:00", "18:00") // una instalación nueva no tiene horario: el mapa no ofrecería bloques
   	roomstories.GiveRoomWithThisPC(admin, name)
   }

   // expectSignInRefused intenta entrar con rut en una sesión nueva y comprueba que la entrada responde y sigue ahí.
   func expectSignInRefused(app *apptest.RunningApp, rut string) {
   	ses := app.NewSession().OpenHome()
   	ses.FillField(fieldRUT, rut).Submit()
   	ses.Find(login.ClsMessage).ExpectSomeText()
   	ses.FindField(fieldRUT).ExpectVisible()
   }

   // expectSignInWorks entra con rut en una sesión nueva y comprueba que la entrada se fue.
   func expectSignInWorks(app *apptest.RunningApp, rut string) {
   	app.NewSession().OpenHome().FillField(fieldRUT, rut).Submit().FindField(fieldRUT).ExpectGone()
   }
   ```
2. En `staffstories.Given{…}` (`:65`) agregar: `GiveRoomWithThisPC: giveRoomWithThisPC, ExpectSignInRefused: expectSignInRefused, ExpectSignInWorks: expectSignInWorks,`.
3. `catalogstories` no necesita campos nuevos.

## Verificación

1. `gotest` en `staff_manager` y `service_catalog`; `go vet ./...` en cada `stories/`.
2. En `mjosefa-cms`: `go test -tags stories -run 'TestStories/H-STAFF-02|TestStories/H-CATALOG-02' ./tests/` → las dos pasan. Si una sale roja, `🚫` con el error literal y **sin** tocar el módulo.
3. En [TEST_DOMAIN_MASTER_PLAN.md](TEST_DOMAIN_MASTER_PLAN.md), las filas `H-STAFF-02` y `H-CATALOG-02` pasan a `🟢 lista (<repo>/stories, <segundos> s; 2026-12-16)`.
