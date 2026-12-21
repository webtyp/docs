# Plan — paso 83b: historias de seguridad `H-ACCESS-06`, `H-ACCESS-07`, `H-DEVICE-01`, `H-ENCOUNTER-11`

Master: [EXECUTION_ORDER_MASTER_PLAN.md](EXECUTION_ORDER_MASTER_PLAN.md) paso 83. Catálogo: [TEST_DOMAIN_MASTER_PLAN.md](TEST_DOMAIN_MASTER_PLAN.md). Skill **testing**. Formato: [PLAN_SECURITY_STORIES_A.md](PLAN_SECURITY_STORIES_A.md). Se ejecuta en local (un solo chat).
Lo que se prueba ya existe; si una historia sale roja por el código probado, se aplica **bug-fix-flow** en la librería dueña, no en la historia. Las historias corren en inglés: los mensajes se comparan con la constante, nunca con texto copiado.

## Etapa 1 ✅ — `auth/stories`: el cliente no elige tenant ni escribe campos del servidor (`H-ACCESS-06`)

Qué hay: `crud` rechaza al montar un filtro de lectura con `tenant_id` (`crud/mount.go` `ErrClientTenant`), así que un `tenant_id` en la consulta no es un filtro; en `Create`/`Update` un campo `ServerOnly` con valor responde `ErrServerOnlyField` (`crud/validate.go`).
1. `given.go`: campos nuevos en `Given`:
   ```go
   // TenantCreate es la ruta POST que crea un registro de una entidad con tenant (mjosefa-cms: client_directory/client).
   TenantCreate string
   // TenantRecord es un registro válido para TenantCreate, en JSON, sin tenant_id ni campos del servidor.
   TenantRecord string
   ```
   `All`: agregar `ClientCannotChooseTenant`.
2. `h_access_06_client_cannot_choose_tenant.go`: el administrador entra; `PostStatus(TenantCreate, records con TenantRecord + "tenant_id":"otro-tenant")` → 4xx; lo mismo con `"updated_at":1` → 4xx; el mismo `TenantRecord` limpio → 2xx (prueba que el rechazo era por el campo). Fila en `auth/stories/docs` (o `README`) y en `TEST_DOMAIN`.
3. `mjosefa-cms/tests/stories_test.go`: `TenantCreate: rpc.DefaultPrefix + "/client_directory/client"`, `TenantRecord` con RUT válido.

## Etapa 2 ✅ — `auth/stories` + `apptest`: al salir no quedan datos de la persona en el navegador (`H-ACCESS-07`)

Qué hay: `appkit/browser/offline.go` `signOut` borra la base local (`DestroyLocal`) si no queda nada en cola y `preferences.ForgetPerson()`.
1. `apptest/session.go`: `func (s *Session) ExpectLocalDatabases(n int)` (espera a que `indexedDB.databases()` tenga `n`), `func (s *Session) ExpectNoPersonChoices()` (espera a que la entrada de las elecciones de la persona no exista en `localStorage`; la clave la exporta `preferences` como contrato de inspección: `preferences.PersonEntry`). Tests en `apptest/tests` y filas en su `docs/TESTS.md`.
2. `auth/stories`: `Given.SignOut func(s *apptest.Session)` (mjosefa-cms: el «Cerrar sesión» del menú de `platformd`); historia: la persona entra, `ExpectLocalDatabases(1)` (la app trabaja sin conexión), sale, `ExpectLocalDatabases(0)` y `ExpectNoPersonChoices()`.

## Etapa 3 ✅ — `device_manager/stories` (nuevo): equipo inactivo no se ofrece (`H-DEVICE-01`)

Qué hay: `NetworkHosts.Hosts()` y `DeviceOptions` filtran `ActiveOnly` (`device_manager/network.go`, `queries.go`). `mjosefa-cms` no monta `network_manager`, así que lo observable es que el mapa de boxes no ofrece el equipo (mismo filtro que la lista blanca del router; `tests/network_test.go` ya prueba `Hosts()`).
1. Módulo nuevo `device_manager/stories` (`go.mod`, `given.go` con `Given{SetUpAdmin; PrepareDeviceChoice; OpenDeviceChoice → field; CloseDeviceChoice}`, `All`; la historia usa `ExpectOption`/`ExpectNoOption` sobre el campo), `README.md`, fila en `docs/TESTS.md`.
2. `h_device_01_inactive_not_offered.go`: crear en «Equipos» un equipo sin «Activo» → no ofrecido; marcar «Activo» → ofrecido.
3. `mjosefa-cms`: `room_layout/stories` `PrepareRoomWithThisPC`, `OpenPCDeviceChoice` (elige el PC en «Configurar mapa», `ui.FieldDeviceID`) y `ClosePCDeviceChoice` (vuelve a «Operación»).

## Etapa 4 — `clinical_encounter/stories`: adjuntos solo para quien atiende hoy (`H-ENCOUNTER-11`)

Qué hay: la descarga `attachment_file?id=` pasa por `readVisible` (`crud/stored_entity_file.go:106`), que aplica `Attachment.Search` → `canReadVisit` (`ErrPatientNotInAgenda`).
1. Historia: la Dra. Rojas sube `informe.pdf` a la ficha de su paciente de hoy; recepción cancela la reserva; en la sesión abierta de la doctora, tocar el PDF no abre el visor y muestra el error (nada del archivo llega al navegador).
2. Si el visor abre igual (el archivo quedó en el navegador): hueco de privacidad → **bug-fix-flow** en `crud`/`appkit` y se anota en el master.

## Verificación
`gotest` en `apptest`, `preferences`, `auth/stories`, `device_manager`, `clinical_encounter`; en `mjosefa-cms` `go test -count=1 -tags stories -run TestStories ./tests/` con las 4 nuevas en verde. `TEST_DOMAIN_MASTER_PLAN.md`: las 4 filas a 🟢.
