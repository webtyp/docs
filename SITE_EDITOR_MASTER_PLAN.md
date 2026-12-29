# Editor del sitio web — master plan
> **Status:** IN PROGRESS · 2026-12-29 · **F0–F5 publicadas el 2026-12-29** (`publicsite v0.1.0`, `layout v0.4.0`, `components v0.9.0`, `markdowntext v0.1.0`, `editorial v0.2.0`), sin `replace`; queda solo **F6** (fusión/retiro de repos `site_content` + `sitetheme` en `misitio`, espera revisión del dueño 🔵).
>
> **Para retomar:** leer **master-plan**, **api-design**, **components**, **public-site-design**, **isomorphic-libraries**, **wasm**. Probar en `webtyp/publicsite` (`https://localhost:8081`, pantalla única «Sitio web», badge rojo `2`, botón «Editar», `SideDrawer` con Secciones + Ajustes del sitio + Publicar, Markdown en Historia) y en `cerover/mjosefa-cms` (`https://localhost:8080`). Sale de [PUBLIC_PRESENCE_MASTER_PLAN.md](PUBLIC_PRESENCE_MASTER_PLAN.md).
>
> **Cómo verificar:** `gotest` en `markdowntext`, `crud`, `model`, `view`, `components` (`-run 'TestSideDrawer|TestConformance|TestEveryPackageEmits|TestKindAllowsEveryState|TestInteractiveComponentsShipADriver'`), `layout` (`-run 'TestFloatingEditor|TestLanding|TestBuildMenu'`), `publicsite`, `editorial` (`-run TestArticlesTemplate`), `business_calendar` (`-no-stories`), `staff_manager` (`-no-stories`), `service_catalog` (`-no-stories`), `appointment_booking` (`-no-stories -run TestOnlineBookingTemplate`), `appkit` (`-run TestBuild`), y `go vet ./config/... ./web/server/...` + `GOOS=js GOARCH=wasm go vet ./web/browser/...` en `mjosefa-cms`.
>
> **Replaces locales activos (no publicados aún; publicar en cascada al aprobar):**
> - `layout/go.mod` (+ `tests/go.mod`): `components`, `view`
> - `publicsite/go.mod`: `components`, `crud`, `layout`, `markdowntext`, `model`, `view`
> - `editorial/go.mod`, `appointment_booking/go.mod`: `publicsite`, `layout`, `markdowntext`, `components`, `crud`, `model`, `view`
> - `business_calendar`, `staff_manager`, `service_catalog` (+ `stories/go.mod`): `model`
> - `mjosefa-cms/go.mod`: `appkit`, `business_calendar`, `components`, `crud`, `layout`, `markdowntext`, `model`, `publicsite`, `view`, `appointment_booking`, `service_catalog`, `staff_manager`

## Preguntas abiertas
Ninguna.

## Decisiones por implementar
| # | Decisión | Dónde se implementa |
|---|---|---|
| D1 (PUBLIC_PRESENCE P1/P5) | Un solo motor: `misitio` pasa a `webtyp/publicsite`, que absorbe `veltylabs/site_content` y `sitetheme`; `site_manager` queda como registro de sitios, planes y membresías y usa `publicsite` por sitio | F6 (espera revisión 🔵 por fusión/retiro de repos) |

**Cerrado (publicado, sin pendientes):** F0 — `staff_manager v0.1.280 · service_catalog v0.6.88 · publicsite v0.0.16`.

**Hecho en local (pendiente de revisión visual en app y publicación en cascada):**
- **F1 (D3):** `crud.Change.UserID`; fix `model.Field.validate` para `Permitted` en `textarea` (paridad con `PermittedOver`); `public_site_pending_change`, `WatchPublicModules` observa `Settings`/`Section`/`Image` + tablas `PublicKind` y borra `publishSoon`; `PublishNow` limpia pendientes; badge rojo `countbadge.Error` + barra desplegable en vista previa; `SectionModel.body` admite Markdown; `lang.json` completo (0 avisos `LANG`). Verificado en vivo en `https://localhost:8081`.
- **F2 (D4, D5, D10):** `webtyp/components/sidedrawer` + driver `components/drive/sidedrawer` (conformance ✅); `view.Screen.FloatingOver` (`FloatingStage`, `FloatingCompanion`); `layout/crudview.FloatingEditor` + `layout/app` (`buildScreen`); `layout/landing.Section.OnClick`; `publicsite` pantalla única `ui.SiteID` («Sitio web»), `/site/snapshot.json`, `ui/live.go` (`<iframe>`) borrado, clic para editar + aviso en secciones externas; `mjosefa-cms/config/browser.go` actualizado a `SiteID`. Verificado en vivo en `https://localhost:8081` (`data-open="true"`, 0 errores JS).
- **F3 (D2):** repo nuevo `webtyp/markdowntext` (`gonew` v0.0.1, `Elements`, `gotest` ✅ 93.1%, en `framework-map`) + `layout/landing.SplitLed` recibe `...*dom.Element` + `publicsite/render.go` y `seed/seed.go` cableados.
- **F4 (D6):** `model.PublicShownWhenTrue` (validado bool); `publicsite.ModulesSource` + `appkit/backend.BuiltCRUDModules`; `PublicShownWhenTrue` en `staff_manager`, `service_catalog`, `business_calendar`; `mjosefa-cms/config/backend/public_site.go` **borrado** y reemplazado por `ModulesSource`.
- **F5 (D7, D8, D9):** `publicsite.SectionTemplate` + `PublicPage` + `Module.WithTemplates` + `BuildArtifacts` emite subpáginas estáticas + `ui.ScreensWithTemplates`; `editorial.ArticlesTemplate` («Noticias» + `/noticias/<slug>/index.html`); `appointment_booking.OnlineBookingTemplate` (`Deps.PublicBookingURL`, cableado en `mjosefa-cms` con `PUBLIC_BOOKING_URL`).

## Fases
| Fase | Repo | Qué | Estado |
|---|---|---|---|
| F1 | `crud`, `model`, `publicsite` | Cambios pendientes + punto rojo + lista + Markdown `Permitted` + `lang.json` (D3) | ✅ publicada (`gotest` ✅ + verificado en vivo en demo `publicsite`) |
| F2 | `components/sidedrawer`, `view`, `layout`, `publicsite`, `mjosefa-cms` | Pantalla única «Sitio web», `SideDrawer`, DOM único sin `<iframe>`, clic para editar (D4, D5, D10) | ✅ publicada (`gotest` ✅ + verificado en vivo en demo `publicsite` + `mjosefa-cms` vet ✅) |
| F3 | `markdowntext`, `layout/landing`, `publicsite` | Markdown seguro → `[]*dom.Element` en navegador y servidor (D2) | ✅ publicada (`gotest` ✅ 93.1% / 72.6%) |
| F4 | `model`, `appkit`, `publicsite`, `staff_manager`, `service_catalog`, `business_calendar`, `mjosefa-cms` | `PublicShownWhenTrue`, `ModulesSource`, borrar `public_site.go` (D6) | ✅ publicada (`gotest` ✅ + `mjosefa-cms` vet ✅) |
| F5 | `publicsite`, `editorial`, `appointment_booking`, `mjosefa-cms` | `SectionTemplate`, `PublicPage`, «Noticias» y «Reserva en línea» (D7, D8, D9) | ✅ publicada (`gotest` ✅ + `mjosefa-cms` vet ✅) |
| F6 | `veltylabs/misitio`, `site_manager`, retirar `site_content` y `sitetheme` | Migrar `misitio` (Worker + D1 + `iam.velty.cl`) a `webtyp/publicsite` por sitio y retirar `site_content`/`sitetheme` (D1) | pendiente revisión dueño 🔵 (fusiona/retira 2 repos y migra `misitio` desde ORM pre-`crud`) |

## Bloqueos
- F6 espera aprobación explícita del dueño (🔵) por implicar retiro de repos (`site_content`, `sitetheme`) y migración de `veltylabs/misitio`.

## Relación con otras olas
- PUBLIC_PRESENCE: dueña del Worker, botón Publicar y D14 (`ExternalCalls: Publish`); la limpieza de pendientes vive en `PublishNow` para no chocar con D14.
- OFFLINE_FIRST (`mjosefa-cms`): qué copia publica cuando hay varias copias sincronizadas (era P11, fuera de este master).
- ROOM_MAP / documentos: ya pueden usar `webtyp/components/sidedrawer` directo (D10).
