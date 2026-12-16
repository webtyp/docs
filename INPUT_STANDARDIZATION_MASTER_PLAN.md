# Estandarización de componentes de entrada de usuario — master plan
> **Status:** IN PROGRESS · 2026-12-07 · F1–F4 🟢 en local (`gotest` ✅ en `css`, `widgetstyle`, `components`, `form`; `devskills -f` ✅); espera revisión del dueño para publicar en cascada

**Para retomar:** leer `master-plan` y `ui-consistency`. Probar en vivo en `~/Dev/Project/veltylabs/modules/appointment_booking` (`seed.Demo()`) o `~/Dev/Project/veltylabs/mjosefa-cms` apuntando con `replace` a los repos locales, o publicar en cascada cuando el dueño apruebe.

**Hecho en local (pendiente de publicar):**
- `webtyp/css`: `catalog.go`, `css.go`, `css.reset.go`, `css_test.go` — `--control-height: 2.5rem` / `--control-height-compact: 2.25rem` en escritorio y `@media (max-width: 639.98px), (pointer: coarse)` con `3rem` / `2.75rem`; `select` usa `ControlHeight.Var()`. `gotest` ✅ (88.8%).
- `webtyp/widgetstyle`: `except.go`, `validate.go`, `overlay_test.go` — nueva receta `InputBox()` (`Field` + `RadiusMd` + `ControlBox()`); `Validate()` acepta `On(css.Mobile, part, Veil())` cuando `part` declara `Backdrop(...)`. `gotest` ✅ (87.6%).
- `webtyp/components` (`replace` locales: `css => ../css`, `widgetstyle => ../widgetstyle` en `go.mod`):
  - `selectsearch/{css.go,selectsearch.go,css_test.go,selectsearch_test.go}`: sin `Veil()` en escritorio (`On(css.Mobile, PartBackdrop, Veil())`), `InputBox()` en `PartHeader`/`PartSearch`, teclado WAI-ARIA (`↓`/`↑`/`Enter`/`Esc` conservando selección), `MaxVisible`, `OnCreate` (`+ Add "<term>"`).
  - `searchbar/{css.go,searchbar.go,css_test.go,searchbar_test.go}`: sin `IconCap()`, `InputBox()` en root, `PartGlyph` sutil (`IconSm`, `currentColor`).
  - `calendarslider/{css.go,calendarslider_test.go}`: sin `IconCap()`/`Primary` en `PartCollapsedCap`, `InputBox()` en `PartCollapsed`, flechas `PartPrev`/`PartNext` en `IconMd`/`TextBase`.
  - `agedate/css.go`: `InputBox()` en `PartAge`/`PartDate`.
  - `conformance_test.go`: `PartCreate` en allowlist de filas de lista.
  - `gotest` ✅ (vet, style, race, tests, wasm; 69.4%).
- `webtyp/form` (`replace` locales: `components => ../components`, `css => ../css`, `widgetstyle => ../widgetstyle` en `go.mod`): `css.go` usa `InputBox()` en `PartInput` y `PartCheckOption`. `gotest` ✅ (vet, style, race, tests, wasm; 82.6%).
- `veltylabs/modules/appointment_booking` (prueba en vivo, puerto 8080): `seed/demo.go:202` (`base64.EncodeToString` → `base64.Encode`) y `replace` locales a `css`, `widgetstyle`, `components`, `form` en `go.mod` — `CLIENT ✅ build ok`, 0 errores JS.
- `webtyp/devskills`: `skills/ui-consistency/SKILL.md` actualizado con contrato de entradas (con línea `STATUS` temporal) y sincronizado (`devskills -f`).

**Para publicar (cuando el dueño apruebe):**
1. `webtyp/css` → `gopush`
2. `webtyp/widgetstyle` → `gopush`
3. `webtyp/components` → quitar `replace` de `go.mod` → `gopush`
4. `webtyp/form` → quitar `replace` de `go.mod` → `gopush`
5. `webtyp/devskills` → quitar línea `STATUS` de `ui-consistency/SKILL.md` → `devskills -f` → `gopush`
6. Cerrar y borrar este master + su fila en `MASTER_PLANS.md`.

## Preguntas abiertas
Ninguna.

## Decisiones por implementar
| # | Decisión | Dónde se implementa |
|---|---|---|
| D1 (P1) | Sin `Veil()` en escritorio en `selectsearch`; `On(css.Mobile, PartBackdrop, Veil())` solo en móvil | `webtyp/widgetstyle`, `webtyp/components` (🟢 local) |
| D2 (P2) | `SelectSearch` Combobox WAI-ARIA: abre sin borrar, `Esc`/clic fuera conserva, solo `×` limpia, teclado `↓`/`↑`/`Enter`/`Esc`, `MaxVisible`, `OnCreate` | `webtyp/components` (🟢 local) |
| D3 (P3) | Retirar `IconCap()` de inputs; receta única `widgetstyle.InputBox()` + ícono sutil `IconSm` | `webtyp/widgetstyle`, `webtyp/components`, `webtyp/form` (🟢 local) |
| D4 (P4) | `--control-height` escritorio (`2.5rem`/`2.25rem`) vs móvil/táctil (`3rem`/`2.75rem`) | `webtyp/css` (🟢 local) |
| D5 (P5) | Receta compuesta de contenedor con superficie en `widgetstyle` (superficie + radio + `Pad` simétrico) + guarda en `Validate()` que rechaza `Stack`/`Grid`/`Split` con `As(Panel)`/`As(Inset)`/`As(Secondary)` sin `Pad(...)` ni `EdgeToEdge()` | `webtyp/widgetstyle` (pendiente) |

## Fases
| Fase | Repo | Qué | Estado |
|---|---|---|---|
| F1 | `webtyp/css`, `webtyp/widgetstyle` | D4 + D3 + D1 (`--control-height` 2 escalas, `InputBox()`, `On(Mobile, Veil())`) | 🟢 local (`gotest` ✅; sin publicar) |
| F2 | `webtyp/components` | D1–D3 (`selectsearch`, `searchbar`, `calendarslider`, `agedate`, conformance) | 🟢 local (`gotest` ✅ incl. wasm; `replace` en `go.mod`; sin publicar) |
| F3 | `webtyp/form` | D3–D4 (`InputBox()` en `PartInput`, `PartCheckOption`) | 🟢 local (`gotest` ✅ incl. wasm; `replace` en `go.mod`; sin publicar) |
| F4 | `webtyp/devskills` | Regla de entradas en `ui-consistency` + `devskills -f` | 🟢 local (sin publicar; quitar `STATUS` al cerrar) |

## Bloqueos
- Ninguno.

## Relación con otras olas
- UI_CONSISTENCY (cerrada; reglas en la skill **ui-consistency**): roles de color y layout; esta ola estandariza el comportamiento e interacción de los controles de entrada.
- [mjosefa-cms RECEPCION_VISITAS_MASTER_PLAN](../../veltylabs/mjosefa-cms/docs/RECEPCION_VISITAS_MASTER_PLAN.md): primer consumidor directo de `selectsearch` y `calendarslider` estandarizados.
