# Mejoras de arquitectura — master plan
> **Status:** CLOSED · 2026-12-07 · D1–D85 entregadas y verificadas en el código; D86–D88 decididas, sin construir, en el plan de su repo; el detalle de cada decisión, en git · Diagrama: [diagrams/TRANSPORT_CRUD_ARCHITECTURE.md](diagrams/TRANSPORT_CRUD_ARCHITECTURE.md) · Diseño vigente: [CRUD_BY_DECLARATION_DESIGN.md](CRUD_BY_DECLARATION_DESIGN.md)

**Qué fue:** corregir defectos de diseño entre librerías. Resultado: `crud` por declaración (`definition.go` → `definitionc` → reglas `rule_<entidad>_<acción>.go` que responden `crud.RuleAnswer`), REST estándar en el cable, llamadas externas en `externalcalls`, transacciones y revisión en `crud`, conformancia por contrato (`storage`, `crud`), módulos sin `appkit` ni otros módulos, ingreso por modos de `auth`, y los 18 módulos migrados.

## Lo que queda, y dónde vive

| Trabajo | Dónde |
|---|---|
| D86: `router.FileSender` (el navegador sube archivos) y el widget de subida de `form` | [`router/docs/PLAN_FILES_AND_COOKIES.md`](https://github.com/webtyp/router/blob/main/docs/PLAN_FILES_AND_COOKIES.md) |
| D88: cookies fuera de `router.Context` (`router/backend.Cookies`) | mismo plan de `router` |
| D87: plazo de vida de todo archivo subido | [`crud/docs/PLAN_FILE_RETENTION.md`](https://github.com/webtyp/crud/blob/main/docs/PLAN_FILE_RETENTION.md) |
| A6.12: `misitio` sube por una entidad `crud` con archivo, sin SVG | `misitio/docs/PLAN_CRUD_FILES.md` |
| `access`: demo `seed.Demo`, 4 pruebas, 12 traducciones | [`access/docs/PLAN.md`](https://github.com/webtyp/access/blob/main/docs/PLAN.md) |
| `alert_manager` parte 2: pantalla, demo, pruebas, 65 traducciones | `alert_manager/docs/PLAN.md` |
| `appointment_booking`: 73 traducciones, 1 aviso de `langc` | `appointment_booking/docs/PLAN.md` |
| `payment_manager` (3 avisos) y `clinical_encounter` (4 avisos) de reutilización de `langc` | su `docs/PLAN.md`; esperan la decisión del dueño sobre errores constantes tipados |
| Daemon de `app` que a veces no restaura proyectos tras actualizarse | [`app/docs/BUG.md`](https://github.com/webtyp/app/blob/main/docs/BUG.md) |

Cerrados al cerrar: `pharmacy_manager` v0.1.87 (`TestTenant_EmptyTenantRefused`), `transbank` v0.2.77 y `tuu` v0.2.80 sobre `payment_manager` v0.4.83, `network_manager` v0.1.129, `alert_manager` v0.1.52, `crud` v0.0.26 (`ErrNoList`), `ddl` v0.0.62 (`ddl.Capture` en 15 repos), `sitec` v0.2.122, `rpc` v0.2.39, `service_catalog` v0.6.80; `gopush` publica submódulos anidados (`stories/vX`).
