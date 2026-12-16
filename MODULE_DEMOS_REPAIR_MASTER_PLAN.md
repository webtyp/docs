# Demos de módulos que no abren — master plan
> **Status:** IN PROGRESS · 2026-12-09 · 20 de 20 demos abren con `demotest.EveryCase` y F2 (barrido de traducciones en 17 repos) completado en local (sin publicar). **Espera al dueño:** revisión visual/aprobación para publicar en cascada (junto a las copias locales compartidas con Recepción).

**Para retomar:** leer las skills `master-plan`, `testing`, `app-modules`, `langc`, `components`. Cada demo se prueba sola: `gotest` en la raíz del módulo (la prueba `TestDemo_EveryCaseOpens` abre cada caso en el navegador) y `webtyp` en la raíz para verla.

**Origen (2026-12-08):** `layout/app/demotest.EveryCase(t, seed.Demo)` abre la demo como la persona; la prueba antigua `TestDemo_Valid` solo llamaba a `Screens` y no la abría. Al pasar las 20 semillas, 8 no abrían (defectos anteriores). El dueño eligió arreglarlas (2026-12-09) y luego separarlas en este master para no mezclar temas.

## Preguntas abiertas
Ninguna.

## Decisiones por implementar
Ninguna (D1 y D2 implementadas en local, pendientes de publicar).

## Fases
**Hecho en local (sin publicar; salen con las demás copias locales):**
- **F1 (D1, D2 — 20/20 demos abren con `demotest.EveryCase`):**
  - `webtyp/view` (`action.go`, `view.go`, `presenter.go`, `caller_lister.go`, `tests/chosen_button_test.go`, `lang.json`): `PeopleDoNotCreate()`, `ChosenButton`, `WithButtonForChosen`, `ChosenActioner` (`gotest` ✅, `langc sync` 0 sin traducir).
  - `webtyp/layout/crudview` (`chosen.go`, `chosen_test.go`, `crud.go`, `crudview.go`, `closed_edit.go`, `css.go`, `consumer_stylesheet_test.go`): detalle de solo lectura del elegido + campos con widget sin auto-guardado + barra de botones del elegido + sin `+`/`✏` en pantallas de solo elegido (`gotest` ✅).
  - `veltylabs/modules/agreement_manager` (`definition.go`, `definition_gen.go`, `errors.go`, `view.go`, `ui/browser.go`, `seed/demo.go`, `tests/demo_test.go`, `docs/TESTS.md`, `go.mod`, `lang.json`): `fee_receipt_number` → `input.Text()` con ayuda, `PeopleDoNotCreate` + `WithButtonForChosen(settleAccrualButton)`, claves de errores y títulos en inglés, `replace` locales temporales, `TestDemo_EveryCaseOpens` ✅ (`gotest` ✅, `langc sync` 0 sin traducir).
  - `veltylabs/modules/alert_manager` (`view.go`, `ui/browser.go`, `tests/demo_test.go`, `docs/TESTS.md`, `go.mod`, `lang.json`): Bandeja con `resolveAlertButton` y Envíos con `markSeenButton`, `PeopleDoNotCreate`, `replace` locales temporales, `TestDemo_EveryCaseOpens` ✅ (`gotest` ✅, `langc sync` 0 sin traducir).
  - Anteriores: `payment_manager`, `webtyp/crud`, `editorial`, `webtyp/lang` (regla 9 `langc`), `work_schedule`, `webtyp/model`, `network_manager`, `service_catalog`, `webtyp/access`, `webtyp/devflow` (`gotest` tests index).
- **F2 (barrido de traducciones — 0 claves sin traducir en `langc sync`):**
  - `veltylabs/modules/`: `agreement_manager`, `alert_manager`, `appointment_booking`, `business_calendar` (`Label`/`Tab*` a inglés; `gotest` ✅), `cash_manager` (`Label` a inglés; `gotest` ✅), `client_directory`, `pharmacy_manager`, `room_layout`, `service_catalog` (`errors.go`, `ui/module.go` y tests a inglés; `gotest` ✅), `work_schedule`.
  - `webtyp/`: `auth`, `ddl`, `devbrowser`, `github`, `jwt`, `wllama`, `view`.

| Fase | Repo | Qué | Estado |
|---|---|---|---|
| Publicación | `webtyp/*` → `veltylabs/modules/*` | Quitar `replace` locales y publicar en cascada (`gopush`) una vez revisado por el dueño | 🔴 espera aprobación del dueño |

## Bloqueos
Ninguno.

## Relación con otras olas
- Salió de la ola de la ficha clínica (casos de demo `view.Demo.Cases` y `demotest`, en la app privada); comparten las copias locales de `view`, `layout`, `model`, `crud`, que se publican juntas con la ola de Recepción (app privada).
