# Capas de apilado (z-index) del shell — master plan
> **Status:** DONE · 2026-12-02 · D1 publicada (`css v0.4.37`, `widget v0.6.58`, `layout v0.3.149`); sin pendientes: listo para «cierra el master».
> **Para retomar:** skills `master-plan`, `bug-fix-flow`, `widget-styling`, `api-design`, `testing`. Reproducir en `mjosefa-cms` (ventana de escritorio, ~960 px): abrir el menú de usuario.

## Preguntas abiertas
Ninguna. (Última numeración usada: P1 / D1.)

## Decisiones por implementar
| # | Decisión | Dónde se implementa |
|---|---|---|
| D1 (P1) | Nueva capa `--z-chrome` (50) para la estructura fija (barra `ExpandOnHover` en reposo y expandida): sobre el contenido, bajo todo lo que se abre; `ExpandOnHover` pasa por `stackingFor`, y un test falla si aparece `z-index` fuera de `stackingFor`. | `webtyp/css`, `webtyp/widget` |

## Fases
| Fase | Repo | Qué | Estado |
|---|---|---|---|
| 1 | `webtyp/css`, `webtyp/widget` | `--z-chrome` + `stackingFor` + test guardián; verificado en vivo | cerrada `css v0.4.37`, `widget v0.6.58` |

**Barrido:** otros z-index a mano (`components/weekgrid`, `yeargrid`, `veltylabs/modules/room_layout/ui`) son capas internas de su cuadrícula, todas < 50: quedan como están.

## Bloqueos
Ninguno.

## Relación con otras olas
- LANGUAGE_SWITCHER: su fase 3 (selector en el menú de usuario) espera esta corrección para verificarse en vivo.
