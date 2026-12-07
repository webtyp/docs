# Mejoras de arquitectura — master plan
> **Status:** CLOSED · 2026-12-07 · D1–D85 entregadas y verificadas en el código; D86 y D88 construidas; D87, en el plan de su repo; el detalle de cada decisión, en git · Diagrama: [diagrams/TRANSPORT_CRUD_ARCHITECTURE.md](diagrams/TRANSPORT_CRUD_ARCHITECTURE.md) · Diseño vigente: [CRUD_BY_DECLARATION_DESIGN.md](CRUD_BY_DECLARATION_DESIGN.md)

**Qué fue:** corregir defectos de diseño entre librerías. Resultado: `crud` por declaración (`definition.go` → `definitionc` → reglas `rule_<entidad>_<acción>.go` que responden `crud.RuleAnswer`), REST estándar en el cable, llamadas externas en `externalcalls`, transacciones y revisión en `crud`, conformancia por contrato (`storage`, `crud`), módulos sin `appkit` ni otros módulos, ingreso por modos de `auth`, y los 18 módulos migrados.

## Lo que queda, y dónde vive

| Trabajo | Dónde |
|---|---|
| D87: plazo de vida de todo archivo subido | [`crud/docs/PLAN_FILE_RETENTION.md`](https://github.com/webtyp/crud/blob/main/docs/PLAN_FILE_RETENTION.md) |
| A6.12: `misitio` sube por una entidad `crud` con archivo, sin SVG | `misitio/docs/PLAN_CRUD_FILES.md` |
| `access`: demo `seed.Demo`, 4 pruebas, 12 traducciones | [`access/docs/PLAN.md`](https://github.com/webtyp/access/blob/main/docs/PLAN.md) |
| `alert_manager` parte 2: pantalla, demo, pruebas, 65 traducciones | `alert_manager/docs/PLAN.md` |
| `appointment_booking`: 73 traducciones, 1 aviso de `langc` | `appointment_booking/docs/PLAN.md` |
| Daemon de `app` que a veces no restaura proyectos tras actualizarse | [`app/docs/BUG.md`](https://github.com/webtyp/app/blob/main/docs/BUG.md) |

Cerrados al cerrar: D86 completo (pantalla: `form` dibuja todo campo `input.FileKind` como zona de soltar o elegir, `view.FileSaver`, `crudview` lo une; transporte: `router.FileSender`, `rpc.Caller.SendFile`, loopback de `crud`; el `guard` de `rpc` acepta el archivo, antes respondía 415) y D88 (cookies en `router/backend.Cookies`; `httpd`, `edge`, `auth`, `iam/client`); `clinical_encounter` y `payment_manager` con `langc` en 0 avisos (mensajes reescritos sin frases repetidas, claves viejas borradas) y `sides` en 0; `pharmacy_manager` v0.1.87 (`TestTenant_EmptyTenantRefused`), `transbank` v0.2.77 y `tuu` v0.2.80 sobre `payment_manager` v0.4.83, `network_manager` v0.1.129, `alert_manager` v0.1.52, `crud` v0.0.26 (`ErrNoList`), `ddl` v0.0.62 (`ddl.Capture` en 15 repos), `sitec` v0.2.122, `rpc` v0.2.39, `service_catalog` v0.6.80; `gopush` publica submódulos anidados (`stories/vX`).
