# Ver e imprimir documentos — master plan
> **Status:** IN PROGRESS · 2026-12-04 · F0–F3 hechas en local (`gotest` ✅ en los 7 repos, con `replace` locales); espera revisión del dueño para publicar en cascada

**Para retomar:** leer `master-plan`, `api-design`, `api-harness`, `components`, `ui-icons`, `wasm`. Primer consumidor: la ficha clínica (`veltylabs/mjosefa-cms/docs/FICHA_CLINICA_DOCUMENTOS_MASTER_PLAN.md`, D12).

**Qué funciona ahora (en local, sin publicar):**
- `webtyp/icons`: `camera`, `joystick`, `printer`, `paperclip` (`gotest` ✅ 100%).
- `webtyp/js` + `webtyp/router` + `webtyp/sitec` + `webtyp/server`: CSP `AllowBlobMedia()` opt-in automático vía `js.Script{BlobMedia: true}` → `csp.json` → `server/httpd` (`gotest` ✅ en los 4 repos).
- `webtyp/print` (creado con `gonew`): `print.PDF(bytes)` y `print.Image(url)` con validación `%PDF-`, `application/pdf`, `URL.revokeObjectURL`, DOM sin `innerHTML`, `lang.json` en español y `Capability.RenderJS()` (`gotest` ✅ 100%, `GOOS=js GOARCH=wasm go build` ✅).
- `webtyp/components/mediaviewer`: visor único (`PDF`, `Image`, `Video`, `New`, `Show`, `Clear`, `Print`), cabecera fiel a `ficha-pestanas.html` en escritorio (iframe multipágina nativo + botón Imprimir), fallback «Abrir PDF» (`target="_blank"`) solo en Android (`!pdfViewerEnabled`) e iOS/iPadOS, registrado en `conformance_test.go`, `lang.json` en español (`gotest` ✅ 69.6%, WASM ✅).

**Trabajo local sin commitear y `replace` activos:**
- `webtyp/icons`: `docs/PLAN.md`, `camera/*`, `joystick/*`, `printer/*`, `paperclip/*`, `icons_test.go`.
- `webtyp/js`: `js.go` (`Script.BlobMedia`).
- `webtyp/router`: `docs/PLAN.md`, `security/security.go`, `security/security_test.go`, `docs/TESTS.md`.
- `webtyp/sitec`: `extract.go`, `pipeline.go`, `emit_core.go`, `emit_ssr_register.go`, `emit_sri.go`, `release.go`, `tests/strict_csp_assets_test.go`; **`go.mod` `replace webtyp.com/js => ../js`**.
- `webtyp/server`: `httpd/csp.go`; **`go.mod` `replace webtyp.com/router => ../router`**.
- `webtyp/print`: repo nuevo (`gonew`, `v0.0.1`), `docs/PLAN.md`, `print.go`, `print_nowasm.go`, `print_wasm.go`, `js.go`, `print_test.go`, `lang.json`, `README.md`; **`go.mod` `replace webtyp.com/js => ../js`**.
- `webtyp/components`: `docs/PLAN.md`, `mediaviewer/*`, `conformance_test.go`, `lang.json`; **`go.mod` `replace webtyp.com/print => ../print`, `webtyp.com/js => ../js`** (ya tenía `media` e `icons`). **De otra ola (no commitear ni revertir):** `assistantpanel/assistantpanel.go`.

**Orden de publicación al aprobar (quitar cada `replace` antes de publicar):**
1. `webtyp/icons` · `webtyp/js` · `webtyp/router`
2. `webtyp/sitec` (quitar `replace js`) · `webtyp/server` (quitar `replace router`) · `webtyp/print` (quitar `replace js`)
3. `webtyp/components` (quitar `replace print`, `js`, `icons` cuando corresponda)

## Preguntas abiertas
Ninguna.

## Decisiones por implementar
| # | Decisión | Dónde se implementa |
|---|---|---|
| D1 (P1) | Imprimir directo: iframe oculto con `blob:` + diálogo nativo (`--kiosk-printing` / Edge `SilentPrintingEnabled` en equipos de la clínica) | F2 (`webtyp/print`) — 🟢 local |
| D2 (P2) | Visor único `components/mediaviewer` (PDF, imagen, video) con cabecera común e ícono de imprimir solo en imprimibles | F3 (`webtyp/components`) — 🟢 local |
| D3 (P3) | Librería `webtyp/print` (`PDF`, `Image`), usada por `mediaviewer` y por módulos que imprimen sin mostrar | F2 (`webtyp/print`) — 🟢 local |
| D4 (P4) | CSP cerrado por defecto: `router/security.Policy.AllowBlobMedia()` activado vía `js.Script{BlobMedia: true}` → `sitec` `csp.json` → `server/httpd`; `application/pdf` + `%PDF-` + `revokeObjectURL` | F2 (`js`, `router`, `sitec`, `server`, `print`), F3 — 🟢 local |
| D5 (P5) | Escritorio: todas las páginas inline en `<iframe>` (fiel a `ficha-pestanas.html`); móviles sin PDF inline (Android/iOS): botón «Abrir PDF» (`target="_blank"`), 0 KB de `pdf.js` | F3 (`webtyp/components`) — 🟢 local |

## Fases
| Fase | Repo | Qué | Estado |
|---|---|---|---|
| F0 | — | Documentación oficial, búsqueda de ecosistema y auditoría CSP | cerrada 2026-12-04 |
| F1 | `webtyp/icons` | `camera`, `joystick`, `printer`, `paperclip` + `docs/PLAN.md` | 🟢 local en la rama `ficha-fotos` (`gotest` ✅ 100%) — falta publicar |
| F2 | `webtyp/js`, `router`, `sitec`, `server`, `print` | D1, D3, D4 + `docs/PLAN.md` en `router` y `print` | 🟢 local (`gotest` ✅ en los 5, `replace` activos) — falta publicar |
| F3 | `webtyp/components` | `mediaviewer` (D2, D5) + `conformance_test.go` + `docs/PLAN.md` | 🟢 local (`gotest` ✅ 69.6%, `replace` activos) — falta publicar |

## Bloqueos
Ninguno.

## Relación con otras olas
- FICHA_CLINICA_DOCUMENTOS (`veltylabs/mjosefa-cms`): primer consumidor; D11/D14 usan F1 y D12/D16 usan F3.
