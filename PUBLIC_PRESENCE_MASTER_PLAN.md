# Presencia pública (sitio web y redes) desde los datos del sistema — master plan
> **Status:** IN PROGRESS · 2026-12-24 · El sitio se publica desde la app (botón Publicar, Worker con dominio propio) y sigue los cambios de los módulos públicos. Todo publicado el 2026-12-24 (abajo); P9 publicado en css/widgetstyle, falta llevarlo a `mjosefa-cms` (D15); quedan las fases F7–F9. El editor del sitio pasó a [SITE_EDITOR_MASTER_PLAN.md](SITE_EDITOR_MASTER_PLAN.md).

Toda app necesita mostrarse hacia afuera (sitio web, buscadores, y luego redes) con lo que ya tiene en el sistema. El framework lo arma desde los campos marcados públicos y lo publica como sitio estático, **sin que todos los sitios se vean iguales**.

**Para retomar:** skills **master-plan**, **api-design**, **public-site-design**, **widget-styling**, **codejob** (publicar), **secrets** (tokens). Cómo funciona hoy: [publicsite/README.md](../publicsite/README.md) y [publicsite/docs/ARCHITECTURE.md](../publicsite/docs/ARCHITECTURE.md). Probar en `cerover/mjosefa-cms` (`restart_development`; pantallas «Vista previa», «Sitio público», «Secciones del sitio») y en la demo autónoma `webtyp/publicsite` (`webtyp dev`, `seed.Demo()`). Detalle del despliegue del cliente (dominio, Worker, túnel): solo en el repo privado de la app, nunca aquí.

**Qué funciona hoy (verificado en vivo 2026-12-24):**
- «Sitio público» es un solo formulario ya cargado (sin lista ni «+»), con «Última publicación» bloqueada y el botón **Publicar**: muestra «Publicando el sitio…» con el botón ocupado y luego «Sitio publicado»; si falla, dice por qué y no guarda nada.
- El dominio del cliente y `www` sirven el sitio desde un Worker de Cloudflare (200 en página, hoja, script, ícono y fotos; 0 errores JS). El CMS sigue por el túnel. El Worker de prueba y las entradas viejas del túnel están borrados.
- Un cambio en organización, horarios, Personal o Especialidades vuelve a publicar solo (`WatchPublicModules`). Si eso debe pasar a «cambios pendientes con punto rojo» lo decide SITE_EDITOR P1.
- El aviso de Edge «[Intervention] Images loaded lazily…» no es un error (la primera foto del hero es `eager`, el resto `lazy`).

**Cómo verificar:** `gotest` en cada repo de abajo; en vivo: «Sitio público» → Publicar → la fecha de «Última publicación» cambia y el sitio responde 200 con el contenido nuevo.

## Preguntas abiertas

- Ninguna.

## Decisiones por implementar
| # | Decisión | Dónde se implementa |
|---|---|---|
| D4 (P4) | Etapa 2: **Meta** (Instagram, Facebook, WhatsApp) desde los mismos datos públicos, vía `externalcalls` + `keyring` | módulo Meta nuevo (después del editor) |
| D15 (P9 B, 2026-12-24) | Hover, focus y press salen del tema: **publicado css v0.4.52 y widgetstyle v0.0.17**, verificado en la demo (con `--color-primary` verde, «pressed» pinta verde oscuro). Falta: `components` sigue en css v0.4.50/widgetstyle v0.0.15 (la cascada lo saltó por trabajo en curso de otro agente en `sidedrawer/`); `mjosefa-cms` tiene en local css v0.4.52 + widgetstyle v0.0.17 con `gotest` verde, sin publicar (publicar = Release al servidor) | `components`, `mjosefa-cms` |
| D14 (crud A, 2026-12-24) | Ahora que `crud` devuelve el error de una llamada `WaitForReply`, «Publicar» deja de correr dentro de la regla Update y pasa a `ExternalCalls: {Name: "Publish", Mode: model.WaitForReply}` | `publicsite` (`definition.go`, `rule_public_site_settings_update.go` → `call_public_site_settings_Publish.go`) |

## Fases
| Fase | Repo | Qué | Estado |
|---|---|---|---|
| F7 | `publicsite`, app consumidora | Fuentes Roboto en el sitio estático (hoy sans-serif del sistema); `web/public` fijo en la app (debe venir de una constante compartida); en producción `/style.css` lleva hash y el sitio necesita la URL real; la vista previa no se redibuja al guardar una especialidad; 2 fotos de la demo repetidas | ⬜ |
| F8 | `input`, `router`, `css`, `html`, `app` | Defectos de librería que tocan el sitio: `input.Text` rechaza `¿ ? ¡ !` y `Textarea` rechaza `¡ ¿`; `frame-ancestors 'self' 'self'` (falta en `router/security` una forma de pedir solo el mismo origen); `DocumentOptions.Head` escapa el marcado; en desarrollo `style.css` repite cada hoja de componente (330 KB) y no toma un `components` cambiado hasta reiniciar | ⬜ |
| F9 | dueño | Textos de 15 especialidades sin descripción; permiso para usar el logo de la institución | 🔴 dueño |

**Publicado 2026-12-24 (esta ronda, sin pendientes):** mjosefa-cms v0.0.158 (Release enviado al servidor; trae business_calendar v0.6.2) · app v0.9.65 · devtui v0.4.114 · devflow v0.4.289 · wizard v0.0.47 · tui v0.1.6 · lang v0.1.30 · definitionc v0.1.65 · business_calendar v0.6.2 · editorial v0.1.1 · service_catalog v0.6.88 · staff_manager v0.1.278 · cloudflareapi v0.0.3 · model v0.2.39 · crud v0.0.64 · definitioncheck v0.0.21 · form v0.4.104 · goflare v0.5.198 · view v0.6.144 · layout v0.3.212 · organization v0.0.10 · publicsite v0.0.14.

**Publicado P9 (2026-12-24):** css v0.4.52 · widgetstyle v0.0.17.

**Publicado antes:** css v0.4.50 · html v0.0.43 · input v0.2.23 · widgetstyle v0.0.16 · components v0.8.110 · icons v0.0.68.

## Bloqueos
- Ninguno.

## Relación con otras olas
- SITE_EDITOR: pantalla única «Sitio web», cambios pendientes con punto rojo, markdown, sitio armado desde declaraciones, plantillas abiertas y fusión con `site_content`/`sitetheme` (D1). Aquí queda la publicación.
- SELFHOST_DEPLOY C27 y C28: la cascada de `gopush` no actualiza los `go.mod` anidados, y guarda un corte de red como compuerta fallida (los dos se vieron al publicar esta ola).
- Historia inestable H-ENCOUNTER-08 de `mjosefa-cms`: falla a veces con la suite completa en paralelo y sola pasa; cortó dos cascadas de esta ola. Pertenece a OFFLINE_FIRST/ficha clínica.
- ARCHITECTURE D97: un solo layout de panel; los temas quedan para el sitio público.
