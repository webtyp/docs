# «Usuarios y roles» exige segundo factor — master plan
> **Status:** IN PROGRESS · 2026-12-15 · Publicados: `view` v0.6.127, `rpc` v0.2.57, `base64` v0.0.7, `apptest` v0.0.15, `webauthn` v0.1.34 (y F1 `auth` v0.0.125). P9 respondida (A → D11): falta F4b (passkeys por `Browser.Device`, planes escritos, ejecución local en orden) y después F6 (publicar).

**Para retomar:** skills `sign-in-and-permissions`, `project-layout`, `api-design`, `api-harness`, `zero-debt`, `testing`. Prueba en `veltylabs/mjosefa-cms`.

## Preguntas abiertas
Ninguna.

## Decisiones por implementar (ejecutadas, pendientes de cascada final)
| # | Decisión | Dónde se implementa |
|---|---|---|
| D2 (P1), D6 (P4=B) | Segundo factor obligatorio en `access`; `mjosefa-cms` habilita `passkey.Mode` (step-up al abrir `#access.*` + `passkeyentry.Screen`) | `mjosefa-cms` (`config/backend/backend.go`, `config/browser.go`) |
| D4, D9 (P7=A) | Invitación de 10 dígitos (7 reglas), sin `freshLoginWindow`, limitador IP en `verifyOptions` anónimo, `remove`/`revoke` cierran 2FA; setup unificado en `trusted_ip`; `passkey/wire` | `webtyp/auth` |
| D10 (P8=A) | `SecondFactorIdle` (15 min) y `SecondFactorMax` (2 h) dependientes de la sesión normal; login con passkey emite ambas | `webtyp/auth/authority` |
| D1, D5 (P3=B), D7 (P5=B) | `rpc.Error.Challenge` ✅, `view.SecondFactor` ✅, tarjeta 401 MFA + menú de usuario e invitar/revocar | `webtyp/layout`, `access`, `appkit` |
| D11 (P9=A) | Las ceremonias de passkey llegan como valor por el equipo: `webauthn.Ceremonies` y `webauthn.PasskeyDevice` (raíz) ← `webauthn/frontend.Ceremonies{}` ← `appkit/frontend.Device.Passkeys()`; `view.BrowserDeps.Device` (tipo `view.Device`, solo `WarnOnLeave`) lleva el equipo y `passkeyentry` pide `d.Device.(webauthn.PasskeyDevice)`. `appkit/browser.Device` embebe `view.Device` y `webauthn.PasskeyDevice` (un equipo sin passkeys no compila). `Browser.SecondFactor` pasa a `func(view.BrowserDeps) view.SecondFactor`; el `main` del navegador siempre da `Device`. `view` no depende de `webauthn` | F4b (abajo) |

## Hecho en local (pendiente de publicar)
- **Publicados:** `view` v0.6.127 · `rpc` v0.2.57 · `base64` v0.0.7 · `apptest` v0.0.15 · `webauthn` v0.1.34.
- **F4 parcial + F5:** `webauthn/frontend/` sin etiquetas; `auth/authority/devlogin*.go` con solo `dev`/`!dev`; `lang.json` de `auth`, `layout`, `access`; `auth/docs/ARCHITECTURE.md` y skill `sign-in-and-permissions`.
- **Corrección 2026-12-15:** `auth` **no** está sin etiquetas: quedan `!wasm` en `tests/` (46 archivos) y `stories/` (5). Lo cierra F4b-auth etapa 4.
- **En local con `replace`:** `webtyp/auth` (+ `auth/stories`), `webtyp/layout`, `webtyp/access`, `webtyp/appkit`, `veltylabs/mjosefa-cms`.

## Fases pendientes (en este orden)
| Fase | Repo | Qué | Estado |
|---|---|---|---|
| F4b-webauthn | `webauthn` | `webauthn/docs/PLAN.md`: `Ceremonies` en la raíz, `frontend.Ceremonies{}`; borra `frontend.Create/Get` sueltas | 🟢 local (sin `replace`) |
| F4b-view | `view` | `browser.go`: `type Device interface { WarnOnLeave(pending func() bool) // closing or reloading the page asks first while pending() is true }`, con comentario «what only a browser has (appkit/frontend.Device{}); a screen asks it for a capability with a type assertion: `p, ok := d.Device.(webauthn.PasskeyDevice)`»; campo `Device Device // nil in the server, demos and tests` en `BrowserDeps`; sin dependencia nueva; `gotest` | 🟢 local (sin `replace`) |
| F4b-auth | `auth` (+ `stories`) | `auth/docs/PLAN_PASSKEY_DEVICE.md`: `passkey/entry` sin `webauthn/frontend`, `SecondFactor(d)`, `trusted_ip/entry` pasa `d` a `passkeyentry.Enroll`; quita `!wasm` de tests y stories; mueve `PLAN_STEP_UP.md` a `LAST_PLAN_EXECUTED.md` | 🟢 local (`auth/go.mod` y `auth/tests/go.mod`: `replace` `webtyp.com/view`, `webtyp.com/webauthn`; previo: `gotest` fallaba por `go.sum` desordenado) |
| F4b-keyring | `keyring` | `browser/passkey.go`: `webauthn.Available()` → `webauthnfrontend.Available()`, `webauthn.Create(` → `webauthnfrontend.Ceremonies{}.Create(`, `webauthn.Get(` → `webauthnfrontend.Ceremonies{}.Get(` (import `webauthnfrontend "webtyp.com/webauthn/frontend"`; los tipos y errores siguen en `webauthn`); `replace webtyp.com/webauthn => ../webauthn`; `go mod tidy`; `GOOS=js GOARCH=wasm go vet ./browser/`; `gotest`. La etiqueta `wasm` del paquete es de la ola de lados de `keyring`: no se toca aquí | 🟢 local (`keyring/go.mod`: `replace` `webtyp.com/webauthn`; `vet`/`tests`/`wasm` ✅, `sides ❌` previo de otra ola) |
| F4b-appkit | `appkit` | `appkit/docs/PLAN_PASSKEY_DEVICE.md`: `Device.Passkeys()`, `Browser.SecondFactor` como función, `ErrNoDevice` con sign-in | 🟢 local (`appkit/go.mod`: `replace` `webtyp.com/keyring`, `webtyp.com/view`, `webtyp.com/webauthn`; previo: `gotest` fallaba por `go.mod` desordenado) |
| F4b-mjosefa-cms | `mjosefa-cms` | `go.mod`: agrega `replace webtyp.com/webauthn => ../../webtyp/webauthn`, `replace webtyp.com/view => ../../webtyp/view` y `replace webtyp.com/keyring => ../../webtyp/keyring` (ya tiene los de `appkit`, `auth`, `layout`, `access`); `go mod tidy`. `config/browser.go:57` → `SecondFactor: passkeyentry.SecondFactor,` (sin paréntesis). `tests/menu_test.go`: `testDevice` gana `func (testDevice) Passkeys() webauthn.Ceremonies { return nil }` (import `"webtyp.com/webauthn"`). Los `main` **no** se regeneran: la app trabaja sin conexión y su `web/browser/main.go` ya pone `b.Device = frontend.Device{}`. Verifica: `go build ./...`, `GOOS=js GOARCH=wasm go vet ./web/browser/`, `gotest` | 🟢 local (`go.mod`: `replace` `webtyp.com/webauthn`, `webtyp.com/view`, `webtyp.com/keyring`; `go build ./config/... ./migrate/... ./web/server/...`, `GOOS=js GOARCH=wasm go vet ./web/browser/`, `vet`/`style`/`race`/`tests`/`sitec`/`browser` ✅; `stories ❌` por `H-ENCOUNTER-09` `UseFormForService` nil y `sides ❌` previos de otra ola) |
| F4b-appkitc | `appkitc` | No bloquea a `mjosefa-cms` (solo a apps sin módulos sin conexión, como la fixture). `go.mod`: agrega `replace` a `../appkit`, `../view` y `../keyring` (ya tiene `../auth` y `../webauthn`); `go mod tidy`. `generate.go:52-55`: `data.Browser = "b"` siempre (borra el `if`). `templates.go`: el import `"webtyp.com/appkit/frontend"`, `b := config.Browser` y `b.Device = frontend.Device{}` salen de sus `{{- if .WorksOffline }}` (siempre); `b.Local = …` sigue dentro del `if`. `APPKITC_UPDATE_FIXTURE=1 gotest`, luego `gotest` | 🔴 bloqueado (`appkitc/go.mod`: `replace` `webtyp.com/access`, `webtyp.com/appkit`, `webtyp.com/keyring`, `webtyp.com/view`, `webtyp.com/webauthn`; ver «Bloqueos») |
| F4c-appkitc | `appkitc` | Termina F4b-appkitc (su cambio ya está aplicado). `tests/maingen_test.go:305-306` (`TestGenerateMain_App`): el texto esperado pasa a `browser.Run(config.App, b, layoutapp.New(devtools.Menu()))` (en la condición y en el mensaje de `t.Errorf`), y agrega en el mismo test: `if !strings.Contains(string(browserMain), "b.Device = frontend.Device{}") { t.Errorf("web/browser/main.go must give the browser device:\n%s", browserMain) }`. Sigue comprobando que no contenga `indexdb` ni `webmcp` (líneas 299-304, sin cambio). El `replace webtyp.com/access => ../access` que ya agregaste queda. Verifica: `gotest` | 🟢 local |
| F4c-devflow | `devflow` | `sides` marca por error `web/server/main.go` y `migrate/*.go` de `mjosefa-cms` («the shared root imports …/config/backend»), aunque **project-layout** dice que esos `main` generados importan `config/backend`: son binarios del servidor. Ver fila «D91-sides» de `webtyp/docs/ARCHITECTURE_MASTER_PLAN.md` | 🟢 local |
| F6 | cascada | `gopush` en orden `view`, `webauthn` → `keyring` → `auth` (+ `tests`, `stories`) → `access`, `layout` (con `components/themetoggle`) → `appkit` → `mjosefa-cms` → `appkitc`; 0 `replace` al final. Puerta 🔵 del dueño | espera F4b |

## Bloqueos
- 2026-12-15 · F6 espera F4c. `mjosefa-cms` ya compila (servidor y navegador); `gotest` falla en `sides` (F4c-devflow) y en `stories` por H-ENCOUNTER-09, que es de la ola de la ficha clínica (`veltylabs/mjosefa-cms/docs/FICHA_CLINICA_DOCUMENTOS_MASTER_PLAN.md` P23), no de esta.
- Verificación de `mjosefa-cms`: `go build ./...` no sirve (incluye `web/browser`, que solo compila para el navegador); usar `go build ./config/... ./migrate/... ./web/server/... && GOOS=js GOARCH=wasm go vet ./web/browser/`.

## Relación con otras olas
- `keyring/browser` conserva su etiqueta `wasm` y su nombre (`browser/` en vez de `frontend/`): lo arregla la ola de lados de `keyring`; aquí solo F4b-keyring (cambio de API).
- `veltylabs/iam/modules/panel/passkey.go` (API vieja, v0.1.26): lo borra `iam/docs/PLAN_ADMIN_PANEL.md` etapa 4 (D92); hasta entonces la cascada no debe subir `webauthn` en `iam` (el gate de `gopush` lo revierte si falla).
- `EXECUTION_ORDER_MASTER_PLAN.md`: D17 desbloqueado en local; D91 (`config/backend`) ya aplicado en `mjosefa-cms`.
