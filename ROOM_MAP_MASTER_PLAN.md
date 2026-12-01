# Mapa de ocupación (`room_layout`): la configuración única del recinto — master plan
> **Status:** IN PROGRESS · 2026-12-01 · R12 y R12b listas en local (D33 + D34 verificadas en vivo y con `gotest`; `webtyp-app` skill actualizado con `browser_get_selected_element`). R13 espera revisión del dueño y publicación en cascada.

Para retomar: skills **app-modules**, **module-layout**, **ui-consistency**, **testing**; diseño vigente en `veltylabs/modules/room_layout/docs/ARCHITECTURE.md` y `README.md` (sin referencias ni capturas antiguas: la base es la app actual). Verificar con `gotest` en `veltylabs/modules/room_layout` y `go test -tags stories -run TestStories ./tests/` en `veltylabs/mjosefa-cms` (o vía MCP de `webtyp`).

## Preguntas abiertas

Ninguna. (Última numeración usada: P23 / D34; siguientes: P24 / D35.)

## Decisiones por implementar

| # | Decisión | Dónde se implementa |
|---|---|---|
| D33 | **Mantener `Desactivar` separado de `Tipo de espacio`** (ejes ortogonales: `room_type` = rol, `is_active` = ciclo de vida) y mostrarlo en «Editar espacio» con separación visual / bloque de acción secundaria (`Desactivar espacio`) en vez de flotando suelto | `room_layout/ui/stage2_espacios.go`, `lang.json` |
| D34 | **Usabilidad de agenda semanal (`weekgrid` + `floatbar`)**: `FloatBar` admite `Info` opcional en reposo (`weekgrid` muestra `Día · HH:MM–HH:MM` de la franja seleccionada sin tener que arrastrar); el riel izquierdo de `weekgrid` agrega las horas no exactas (`m % 60 != 0`) usadas por las franjas sin ensuciar la grilla semanal | `webtyp/components/floatbar`, `webtyp/components/weekgrid` |

## Fases

**Cerrado (publicado, sin pendientes):** `webtyp/widget v0.6.53` · `webtyp/components v0.8.80`.

**Hecho en local (R1–R11, verificado, pendiente de publicar):** `room_layout` (diseño completo D1–D32 consolidado en `docs/ARCHITECTURE.md`, `README.md`, `docs/diagrams/database.md`; `gotest` ✅ 53,7 %), `room_layout/stories` (`H-ROOM-01..05` 🟢 5/5), `staff_manager`, `device_manager`, `appointment_booking`, `service_catalog`, `business_calendar`, `mjosefa-cms` (`replace` locales activos en `mjosefa-cms/go.mod`; tablas viejas `room_equipment` y `room_space_equipment` pendientes de `migrate -drop` en BD).

| Fase | Repo | Qué | Estado |
|---|---|---|---|
| R12 | `room_layout` | D33 (`Desactivar` separado en `ui/stage2_espacios.go` + `css.go`) y D27 (`PrimaryCard`/`SecondaryCard`/`Focus`, borrado `PartColumns`/`Split`) hechos en local y verificados en vivo en móvil (`Piso 1` al frente con *peek* de `Piso 2`, 0 errores JS; `go test ./tests/...` ✅) | 🟢 local |
| R12b | `webtyp/components` | D34: `FloatBar.Info` (`PartInfo` + `Divider(SideEnd)`) + riel izquierdo de `weekgrid` con horas no exactas usadas por franjas (`workingBands`, `hoursNodes`), verificado con `gotest` ✅ (70,3 %) y en vivo en `mjosefa-cms` (0 errores JS) | 🟢 local |
| R13 | `room_layout`, `lang`, `mjosefa-cms` (y módulos con cambios locales) | Revisión final del dueño, publicación en cascada (`gopush`), retirar `replace` locales, quitar línea `STATUS` de `langc/SKILL.md` y cerrar el master | 🔴 espera R12 y revisión |

## Bloqueos

Ninguno.

## Relación con otras olas

- TEST_DOMAIN: cada fase termina con su historia de usuario en verde, todo por pantalla (`H-ROOM-01..05` 🟢).
- UI_CONSISTENCY (D26, D27): overflow horizontal estándar (`ScrollRow` + `PagesInView` en `webtyp/widget/style` + puntos en `components`) y contrato único `PrimaryCard`/`SecondaryCard`/`TwoCardStrip` (`U3` elimina `PartColumns`/`Split` de `room_layout`).
