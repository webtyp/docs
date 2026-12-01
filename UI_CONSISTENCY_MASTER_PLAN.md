# Consistencia visual entre módulos — master plan
> **Status:** CLOSED · 2026-11-29 · U1–U4 publicados (versiones abajo, en «Publicación»); el dueño puede borrar este master y su fila en `MASTER_PLANS.md`

Para retomar: skills **ui-consistency**, **widget-styling**, **api-design**, **webtyp-app** (corroborar en vivo por MCP). Reglas ya cerradas y publicadas: skill **ui-consistency** y [UI_CONSISTENCY_DESIGN.md](UI_CONSISTENCY_DESIGN.md).

## Preguntas abiertas

Ninguna. (Última numeración usada: P27 / D27; siguientes: P28 / D28.)

## Decisiones por implementar

| # | Decisión | Dónde se implementa |
|---|---|---|
| D5 / D8 | **Paso de paciente en reserva con `form.New` y registro en línea**: borrar `textField` y `PartFlow*` de `appointment_booking/ui/step_patient.go` y `booking_flow.go` | `appointment_booking` |
| D24 (P24) | **Afordancia visible de cierre en el toast** (sin cambiar el comportamiento de cierre al tocar ni la persistencia de errores) | `layout/platformd` (`platformd.go:922`) |
| D26 (P26) | **Indicador estándar de overflow horizontal por contrato (opción B)**: en `widget/style`, `ScrollRow` + `PagesInView(n)` reserva *peek* en CSS puro (`:has(> :nth-child(n+1))`) cuando hay `> n` hijos (100 % si `≤ n`), y `ScrollRow` libre emite *edge fade*; en `components`, componente opcional de puntos de posición (`● ○`) para 3+ páginas | `widget/style`, `components` |
| D27 (P27) | **Contrato único de vistas de 1 y 2 paneles con nombres de rol (opción B)**: renombrar en `view.Screen` `Main` → `PrimaryCard`, `Aside` → `SecondaryCard`, `Focus.ShowPrimary()` / `ShowSecondary()`, y en `widget/style` `MasterDetail` → `TwoCardStrip`; migrar `room_layout` a `PrimaryCard` (plantas) + `SecondaryCard` (alertas/detalle) + `Focus.ShowPrimary()`, borrando su `PartColumns`/`Split` propio | `view`, `widget/style`, `layout/platformd`, `room_layout` |

## Fases

**Cerrado (publicado, sin pendientes):** `webtyp/widget v0.6.43` · `webtyp/form v0.4.43` · `webtyp/components v0.8.34` · `webtyp/layout v0.3.51` · olas 1b–3 de módulos (`appointment_booking`, `staff_manager`, `patient_directory`, `business_calendar`, `device_manager`, `editorial`, `service_catalog`, `chat_room`, `payment_manager`).

| Fase | Repo | Qué | Estado |
|---|---|---|---|
| U1 | `webtyp/widget`, `webtyp/components` | D26 (`ScrollRow`/`PagesInView` peek + edge fade + `pagedots`), D27 (`MasterDetail` → `TwoCardStrip`) y borrados `PartRadioChecked`/`PartRadioUnchecked` (`gotest` ✅) | 🟢 local |
| U2 | `webtyp/view`, `webtyp/layout` | D27 (`PrimaryCard`/`SecondaryCard`/`ShowPrimary`/`ShowSecondary`, `TwoCardStrip`), D24 (`×` en todo toast), `crudview.autoSaveAction` valida antes de guardar (`go test` ✅) | 🟢 local |
| U3 | `room_layout` (y consumidores de `view.Screen`) | D27 completo en local: `PrimaryCard`/`SecondaryCard`/`Focus` + `TwoCardStripPrimary` en `room_layout` (`PartColumns`/`Split` borrados), consumidores actualizados (`access`, `appointment_booking`, `chat_room`, `clinical_encounter`); verificado en vivo en móvil (`375×658`: arranca en `Piso 1` con *peek* de `Piso 2`, sin panel apilado abajo, 0 errores JS) | 🟢 local |
| U4 | `appointment_booking` | D5 / D8 hecho en local: `step_patient.go` migrado a `form.New` sobre `OnlineReservation` (`textField` borrado de `booking_flow.go`; `definition_gen.go` regenerado; `go test ./ui/... ./tests/...` ✅) | 🟢 local |

## Bloqueos

Ninguno.

**Publicación (2026-11-29, [Claude]):** el dueño detuvo al agente anterior y pidió terminar y publicar todo. Orden: `widget` → `components` → `view` (+ D18 de BROWSER_OUTPUT) → `layout` → `access` → `auth` → `appkit` → módulos (`room_layout`, `appointment_booking`, `chat_room`, `clinical_encounter`, `payment_manager`, …) → `apptest` → `mjosefa-cms`. Cada uno con `gotest` antes de `gopush`; el avance se marca aquí. **Publicado:** `widget` v0.6.54 · `components` v0.8.81 · `view` v0.6.97 · `layout` v0.3.140 · `access` v0.0.78 · `auth` v0.0.136 · `appkit` v0.2.53 · `icons` v0.0.45 · `rbac` v0.0.53 · `apptest` v0.0.4 · `room_layout` v0.3.97 · `appointment_booking` v0.3.106 · `payment_manager` v0.4.65 · `staff_manager` v0.1.221 · `chat_room` v0.2.151 · `clinical_encounter` v0.2.86 · `service_catalog` v0.6.73 · `business_calendar` v0.5.67 · `client_directory` v0.1.129. `mjosefa-cms` verificado en vivo con todo lo publicado (9 pantallas, 0 errores JS); su publicación espera la decisión sobre los submódulos `stories` (ver BROWSER_OUTPUT).

## Relación con otras olas

- ROOM_MAP: consume D26 (`ScrollRow` peek en móvil) y P27 (eliminar `Split` propio de `room_layout`).
