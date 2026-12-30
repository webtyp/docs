# Presencia pública: sitio web, su editor, buscadores y redes — master plan
> **Status:** IN PROGRESS · 2026-12-29 · El sitio se edita y se publica desde la app. **F15 (avisos que salen solos, p. ej. un cierre): publicada, conectada en `mjosefa-cms` v0.1.3 y en uso en el sitio real desde el 29-12**.

El framework arma el sitio desde los campos marcados públicos y lo publica como sitio estático, **sin que todos los sitios se vean iguales**.

**Para retomar:** skills **master-plan**, **api-design**, **public-site-design**, **ui-consistency**, **widget-styling**, **codejob** (publicar), **secrets**. Cómo funciona hoy: [publicsite/README.md](../publicsite/README.md) y [ARCHITECTURE.md](../publicsite/docs/ARCHITECTURE.md). Probar los cambios en la demo en memoria `webtyp/publicsite`; en `cerover/mjosefa-cms` (`#publicsite.site`) solo mirar (el puerto de cada una lo da `list_development`: cambia según cuál arranca primero): **«Publicar» ahí publica el sitio real**. Dominio, Worker y datos del cliente: solo en el repo privado de la app, nunca aquí.

**Qué funciona hoy:** una sola pantalla «Sitio web» con el sitio a un lado y el panel al otro (en teléfono lo cubre); el sitio se ve limpio y solo la sección elegida lleva marco y lápiz; «Cambios sin publicar», «Publicar» y, en gris bajo el botón, «Última publicación», al pie. Un cambio en Personal, Especialidades, textos o fotos espera «Publicar». El dominio y `www` salen de un Worker de Cloudflare.

## Preguntas abiertas

Ninguna.

## Decisiones por implementar
| # | Decisión | Dónde se implementa |
|---|---|---|
| D1 (P1/P5) | Un solo motor: `misitio` pasa a `webtyp/publicsite`, que absorbe `veltylabs/site_content` y `sitetheme`; `site_manager` queda como registro de sitios, planes y membresías | F8 |
| D4 (P4) | Etapa 2: **Meta** (Instagram, Facebook, WhatsApp) desde los mismos datos públicos, vía `externalcalls` + `keyring` | módulo Meta nuevo |
| D14 (crud A) | «Publicar» sale de la regla Update y pasa a `ExternalCalls: {Name: "Publish", Mode: model.WaitForReply}` | `publicsite` (`definition.go`, `rule_public_site_settings_update.go` → `call_public_site_settings_Publish.go`) |
| D23 (P16 A, dueño 2026-12-29) | Un dato que es un hecho sale al sitio **al guardarlo**; el módulo lo declara (`PublicTiming: model.PublishedOnSave`): cierres, feriados, horario de atención e institución (teléfono, dirección). Sale sobre lo último publicado, sin arrastrar textos ni fotos pendientes. Lo demás espera «Publicar» (la burbuja con la cantidad en el menú «Sitio web» ya existe). Si el sitio no responde, se reintenta solo | F15 |
| D24 (P17 A, dueño 2026-12-29) | Sale solo si quien guarda puede publicar el sitio; si no, **espera la aprobación** de quien puede, que lo aprueba con un botón, solo ese cambio | F15 |
| D25 (P18 B, dueño 2026-12-29) | El **motivo** del cierre lo lee el público tal como se escribe; es **opcional**: vacío, sale el texto por defecto. La ayuda del campo lo dice. Un solo campo, sin «mensaje para el público» | F15 |
| D26 (dueño, 2026-12-29) | El aviso es una **ventana al entrar al sitio**, lo primero que se ve, no una franja que se pierde. Es una pieza de `landing`, con la marca y los colores del sitio, y sirve para **cualquier aviso de la clínica**, no solo cierres. **Vista aprobada:** [cómo se ve](../publicsite/docs/img/public-notice-proposal.png), [cómo se escribe](../publicsite/docs/img/public-notice-editor-proposal.png): se abre en cada visita (no al pasar de una página a otra), se cierra con «Entendido», ×, Esc o pulsando fuera; queda una línea arriba para releerlo; varios avisos van en la misma ventana. Pestaña «Avisos» en «Editar»: los cierres llegan solos y los propios llevan título, mensaje, desde/hasta y foto opcional. Un cierre se ve desde 7 días antes, y también en «Horario» y para buscadores (dentro de `openingHoursSpecification`, abre y cierra 00:00 con su fecha: la forma que documenta Google); se va al pasar el día o al borrarlo. No tapa toda la pantalla (Google lo castiga en teléfonos) y el contenido queda en la página para el buscador | F15 |
| D16 (dueño, 2026-12-29) | Nadie escribe el orden: la persona mueve con Subir/Bajar y ve la posición. Contrato nuevo `view.WithManualOrder(campo)`, sirve también a `room_layout` y `service_catalog`, que ya guardan `position` | publicado con F10; contrato por revisar 🔵 |

## Fases
| Fase | Repo | Qué | Estado |
|---|---|---|---|
| F15 | `definitionc`, `model`, `crud`, `organization`, `business_calendar`, `view`, `layout`, `publicsite`, `mjosefa-cms` | Avisos que salen solos al sitio (D23–D26) | 🟢 en uso en el sitio real (29-12) |
| F13 | `publicsite`, app consumidora | Fuentes Roboto en el sitio estático (hoy sans-serif del sistema); `web/public` fijo en la app; URL con hash de `/style.css`; la vista previa no se redibuja al guardar una especialidad | ⬜ |
| F14 | `input`, `router`, `html`, `app` | `input.Text` rechaza `¿ ? ¡ !` y `Textarea` rechaza `¡ ¿`; `frame-ancestors` repite `'self'`; `DocumentOptions.Head` escapa el marcado; en desarrollo `style.css` repite cada hoja; en la vista previa, un enlace del menú del sitio cambia la dirección de la app (`#team`) | ⬜ |
| F8 | `veltylabs/misitio`, `site_manager`, retirar `site_content` y `sitetheme` | D1 | 🔵 espera tu aprobación |
| F9 | dueño | Textos de 15 especialidades sin descripción; permiso para usar el logo de la institución | 🔴 dueño |

### F15 — lo que falta
Cómo funciona: [ARCHITECTURE.md](../publicsite/docs/ARCHITECTURE.md). Versiones: `definitionc` v0.1.67, `model` v0.3.2, `crud` v0.1.2, `organization` v0.0.14, `business_calendar` v0.6.7, `view` v0.7.3, `layout` v0.4.4, `publicsite` v0.1.3, `mjosefa-cms` v0.1.3.
- **Cascada sin correr** (se publicó con `--no-cascade` para no cambiar la app antes de tiempo): `gopush --cascade-only` en esos repos, y en `form` v0.4.110, `media` v0.0.64 y `css` v0.4.55 (lo `hidden` no se muestra nunca: el sitio mostraba los avisos de todo el año). `mjosefa-cms` ya usa ese `css` en local, sin publicar.
- **Ojo:** desde v0.1.3, un cierre guardado en la copia que publica (`PUBLIC_SITE_COPY`) sale al público.
- **Quién publica:** un rol que solo lee «Sitio web» no publica: sus cierres **esperan aprobación**.
- **Feriados repetidos:** el año siguiente trae fechas copiadas del anterior junto a las oficiales (Viernes Santo dos veces): el sitio avisaría cierres que no son. Revisar la importación de `business_calendar`.

### Pendiente de F12, al desplegar
- Escribir «Ciudad» en Institución; comprobar que `www` responde 301 (el primer publicado crea el Worker `<sitio>-redirect`; solo probado contra un Cloudflare simulado) y que `robots.txt` lleva la línea `Sitemap`.
- Textos que escribe la persona siguen en el `title` del navegador, que puede salir cortado: `calendarslider` (feriado), `weekgrid` (tramo), `targetlist`, `targethour` y `targetdate` (descripción). Mismo arreglo que `yeargrid`, como pieza común.

## Bloqueos
- F8 espera aprobación explícita (🔵): retira 2 repos y migra `misitio`.

## Relación con otras olas
- SELFHOST_DEPLOY C27 y C28: la cascada de `gopush` no actualiza los `go.mod` anidados, y guarda un corte de red como compuerta fallida.
- OFFLINE_FIRST (`mjosefa-cms`): qué copia publica cuando hay varias sincronizadas; la historia inestable H-ENCOUNTER-08 cortó dos cascadas de esta ola.
- Agenda (`appointment_booking`): al cerrar un día nadie avisa a los pacientes que **ya tienen hora** ese día (ningún módulo escucha `EventCalendarChanged`). Es un aviso a personas, no al público: va por `notify` / `whatsapp`, en el plan de reservas de la app.
- D4 (Instagram, Facebook, WhatsApp): serán canales de los avisos de F15; F15 se diseña para que agregarlos no toque los módulos.
- ROOM_MAP / documentos: usan `components/sidedrawer`, que ahora va al lado y no encima.
- ARCHITECTURE D97: un solo layout de panel; los temas quedan para el sitio público.
