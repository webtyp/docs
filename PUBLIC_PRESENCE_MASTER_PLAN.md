# Presencia pública (sitio web y redes) desde los datos del sistema — master plan
> **Status:** IN PROGRESS · 2026-12-23 · F1–F3 🟢 en local (`gotest` / `go test` ✅ en `css`, `widgetstyle`, `icons`, `model`, `definitioncheck`, `organization`, `business_calendar`, `editorial`, `components`, `layout`, `publicsite`); demo visual verificada en vivo en `https://localhost:8081/`; F5 (pulido visual D5) y F6 (secciones dinámicas D6) 🟢 en local; faltan 2 fotos de la demo; espera y luego revisión para publicar en cascada

Toda app necesita mostrarse hacia afuera (sitio web, buscadores, y luego redes) con lo que ya tiene en el sistema: servicios, profesionales, horarios, feriados, dirección. El framework lo genera y mantiene al día, **sin que todos los sitios se vean iguales**.

**Para retomar:** skills **master-plan**, **api-design**, **framework-map**, **widget-styling**, **public-site-design**, **ui-icons**. Demo autónoma en `~/Dev/Project/webtyp/publicsite` (`webtyp dev` / `seed.Demo()`, `https://localhost:8081/`). Fuentes ya publicadas en `webtyp`: `organization`, `palette`, `business_calendar` v0.6.0, `editorial` v0.1.0, `alert_manager` v0.2.0, `chat_room` v0.3.0, `email` v0.2.0, `whatsapp` v0.1.0.

**Hecho en local (pendiente de publicar, 100% `widgetstyle` tipado, cero CSS crudo):**
- `webtyp/website-design-skill` (fork de `google-gemini/demolab` con `webtyp-org-context.md`, publicado en `main`) + skill `public-site-design` en `webtyp/devskills` (`devskills -f` ✅) y sección `Pre-built modules` en `framework-map`.
- `webtyp/css`: token `TextHero` (`--text-hero: clamp(2.5rem, 5.5vw, 4.5rem)`). `go test ./...` ✅.
- `webtyp/widgetstyle`: `TextHero`, `HorizonVeil()`, `SurfaceMotion()`, `Lift()`, `Zoom()`, `TextCenter()`, `Readable` responsivo (`min(100%, var(--max-w-readable))`), y fix de crossfade continuo en `AutoRotate()` (`isolation: isolate` + solape 16.67%–20% sin hueco gris, con test `TestAutoRotateOverlapsCrossfadeWithoutBlankGap`). `go test ./...` ✅.
- `webtyp/icons`: glifo `icons/globe` (IcoMoon `earth`, `buildassets/svg.go`, `icons_test.go`). `gotest` ✅ (100%).
- `webtyp/model`: `public.go` (`PublicKind`, `PublicRole`, `ValidatePublic` + bloqueo `EncryptedOnDevice` + `PublicRole`), `Definition.PublicKind`, `Field.PublicRole` (cero = privado), `tests/public_test.go`. `gotest` ✅ (89.7%).
- `webtyp/definitioncheck` (`replace` a `../model`): `CheckRules` exige `model.ValidatePublic(def)`; `tests/public_test.go`. `gotest` ✅ (96.3%).
- Módulos horizontales con marcas `PublicKind`/`PublicRole` (`replace` a `../model`): `organization` (`ProfileModel`, `LogoModel`), `business_calendar` (`BusinessHoursModel`, `HolidayModel`), `editorial` (`PostModel`). Todos `gotest` ✅.
- `webtyp/components` + `webtyp/layout`: `herobanner` (`HorizonVeil`, `TextHero`, `PartContent` `Stack` + `Width(Readable)` + `TextCenter`, CTAs píldora centrados con `SurfaceMotion`/`Lift`), `contentcard` (16:9 `KeepSize` con `Zoom` y `Lift` en hover/focus + `FillAndGrow`), `sitenav` (`PartBrandName` + `Hover`/`Focus` `AccentWash`), `layout/landing` (`FillAndGrow` en raíz, `KeepSize` en secciones/footer, `partCardTitle`, `partFooterNav`/`partFooterLink`, `partMedia` `RadiusLg`, `partSplit`/`partHours` tarjetas elevadas). Conformance + unit tests ✅.
- `webtyp/publicsite` (`gonew` v0.0.1; `replace` locales): `SettingsModel`, `SectionModel`, `Snapshot`/`Source`, `RenderLanding`, `SiteHTML`, `JSONLD`, `LLMsTxt`, `MountPublicSite`, `BuildArtifacts`, `SitePublisher`, `PublishNow`, `WatchPublicModules`, `backend.GitPublisher` (`sitepub`), `buildassets/site_css.go`, `image.go` + 4 fotografías clínicas en `img/`, `migrate/`, `ui/` (**Vista previa** con `FillAndGrow`, **Sitio público**, **Secciones del sitio** con `icons/globe`), `seed/demo.go` + `seed/seed.go`, `tests/{publicsite,publish}_test.go`. `gotest` ✅ (53.8%, `sides` ✅) + verificado en vivo en `https://localhost:8081/` (0 errores JS/CSP, sin overflow horizontal).
- `webtyp/app`: `demo_module.go` genera `ssr_deps.go` (`!wasm`) con `css`/`widgetstyle` para que `go mod tidy` en demos no bloquee `ASSETS`/`sitec` (reinstalado `/home/cesar/go/bin/webtyp`).

## Preguntas abiertas

Ninguna.

## Decisiones por implementar

| # | Decisión | Dónde se implementa |
|---|---|---|
| D1 (P1, P5) | `misitio` pasa a `webtyp/publicsite` (`publicsite.Definition` en `config.App.Modules`), absorbiendo `site_content` y `sitetheme` | `webtyp/publicsite` (🟢 local) |
| D2 (P2, P6) | Privado por defecto; visibilidad por campo vía `PublicKind` y `PublicRole` (`webtyp/model/public.go`) | `webtyp/model` + `definitioncheck` + `organization`/`business_calendar`/`editorial` (🟢 local) |
| D3 (P3) | Tema = paquete Go sobre `layout/landing` + `widgetstyle` tipado (nunca CSS crudo), configurado con datos desde el panel | `webtyp/css`, `webtyp/widgetstyle`, `webtyp/components`, `webtyp/layout/landing`, `webtyp/publicsite` (🟢 local) |
| D4 (P4) | Etapa 1: **solo sitio web** (estático + Open Graph, JSON-LD, `llms.txt`). Etapa 2: **Meta** (IG, FB, WA) vía `externalcalls` + `keyring` | Etapa 1: 🟢 local · Etapa 2: módulo Meta después |
| D5 (P7, opción C) | Pulido visual de la demo: recetas `widgetstyle.AppearOnScroll()` (entrada al hacer scroll), `StickyGlass()` (encabezado fijo translúcido) y `ParallaxOnScroll()` (foto del hero al bajar), todas CSS puro (`animation-timeline` en `@supports`, apagadas con `prefers-reduced-motion`); `sitenav` fijo, `landing` con fondos alternos y equipo en grilla de 3; demo sin etiquetas y una foto única por tarjeta (+2 fotos) | `widgetstyle`, `components/sitenav`, `layout/landing`, `publicsite` (F5) |
| D6 (P8, opción A) | La landing se dibuja recorriendo `public_site_section` por `position`; `kind` es un `input.Select` con la lista cerrada de plantillas de `publicsite` (`SectionKind`), cada una llama a su constructor de `landing`; imágenes en la entidad hija `public_site_image` (`input.ImageFile`, `ShownInParentForm`); el texto del hero pasa de «Sitio público» a la sección `hero`; datos de otros módulos siguen por `Source` | `publicsite` (F6) |

## Fases

| Fase | Repo | Qué | Estado |
|---|---|---|---|
| F0 | — | Responder P1–P6 | cerrada |
| F1 | `css`, `widgetstyle`, `icons`, `model`, `components`, `layout`, `publicsite`, `app`, `website-design-skill`, `devskills` | Skill de diseño web, recetas `widgetstyle` (`TextHero`, `HorizonVeil`, `SurfaceMotion`, `Lift`, `Zoom`, `TextCenter`, fix `AutoRotate`), glifo `globe`, `PublicKind`/`PublicRole`, módulo `webtyp/publicsite` con demo visual y fix `demo_module.go` | 🟢 local |
| F2 | `definitioncheck`, `organization`, `business_calendar`, `editorial` | `model.ValidatePublic` en `definitioncheck` (incl. bloqueo `EncryptedOnDevice`) y marcas explícitas `PublicKind`/`PublicRole` | 🟢 local |
| F3 | `publicsite` (`backend/`, `buildassets/`, `publish.go`) | Generación estática (`BuildArtifacts`), escucha automática de cambios públicos (`WatchPublicModules`), adaptador `sitepub` (`backend.GitPublisher`) y tests | 🟢 local |
| F5 | `widgetstyle`, `components`, `layout`, `publicsite` | Pulido visual D5. Hecho en local: `widgetstyle` (`AppearOnScroll`, `ParallaxOnScroll`, `StickyGlass` en `except_visual.go` + `emit_scrollmotion.go`, `docs/PLAN.md`, `scrolldriven_test.go`); `components` (`sitenav` fijo con vidrio y menú a la derecha, `herobanner` parallax, `contentcard` entrada); `layout/landing` (sección `section-tinted` alterna, `grid-compact` para tarjetas sin foto, `Header` sin envoltorio, entrada en títulos/split/horarios, `Space12`); `publicsite` sin `Badge`, y la vista previa se redibuja al confirmarse un guardado de «Sitio público» o «Secciones» (`ui/browser.go` suscribe `PreviewView.Activate` a `OnChange`; antes leía solo al abrirse y mostraba el texto viejo; `tests/preview_test.go`). Para que todo `gotest` pase: `replace` locales de `widgetstyle`/`css` en `components/tests/browser/go.mod` y `layout/tests/go.mod`; `layout`: `syscall/js` → `webtyp.com/js` en 19 archivos, fixtures `chartList`/`chartCaller` movidos a `crudview/children_wasm_test.go`, 3 avisos `staticcheck` en `crudview`. `gotest` ✅ en `widgetstyle`, `components` (incl. navegador), `layout`, `publicsite`; verificado en vivo (escritorio 763 px y iPhone 14, 0 errores JS). Capturas: `publicsite/docs/img/pulido-despues-*.png` | 🟢 local · falta: 2 fotos nuevas para «Medicina General» y «Atención Integral» (hoy repiten `about-care.jpg` y `hero-clinic.jpg`) |
| F6 | `publicsite`, `definitioncheck`, `organization` | D6: secciones dinámicas con plantillas e imágenes | 🟢 local: `definition.go` (6 plantillas cerradas: hero, about, services, team, hours, custom; `kind` select con nombres en `ui/module.go`; `position` numérico; sin titular/subtítulo en Settings; entidad hija `public_site_image` con regla `Search` que filtra por sección; no se borra una sección con fotos, `ErrSectionHasImages`); `render.go` recorre las secciones por `position`, cada una con su plantilla y sus fotos; fotos servidas en `/site/img?id=` y publicadas como `img/<id>`; vista previa con fotos (blob) que se redibuja al guardar fotos o secciones; `seed` con 5 secciones y 3 fotos incrustadas (generadas, sin datos reales); `lang.json` en español. `gotest` ✅ (cobertura 80,9 %, 4 tests nuevos en `tests/sections_test.go`); verificado en vivo (select, 5 secciones editables, fotos por sección 2/1/0, vista previa, 0 errores JS). Fotos subidas sin variantes S/M/L (img simple). Hueco cerrado: crud solo filtra una hija por su padre a través de `Search`, así que una hija `ShownInParentForm` sin regla de lectura mostraba en cada padre las filas de todos, sin error; `definitioncheck.CheckRules` ahora la rechaza (`checkChildRead`, test + `lang.json` en 8 idiomas) y `organization_logo` recibió su `Search` por `profile_id` (test). Publicado en cascada (2026-12-23): `definitionc` v0.1.61 (`checkResolved` juzga solo los `DB` declarados; fixture `UserWithCompositionModel` sin tabla), `model` v0.2.38, `organization` v0.0.4, `definitioncheck` v0.0.20 → `crud`, `definitionc` y `organization` actualizados. `publicsite` NO publicado (el dueño: aún no funcional); solo su `go.mod` subió en local |
| F4 | todos | Revisión manual del dueño y publicación en cascada (`css` → `widgetstyle` → `icons` → `model` → `definitioncheck` → `components` → `layout` → `organization`/`business_calendar`/`editorial` → `publicsite` → `app` → `devskills`), quitando `replace` locales | 🔴 dueño |

## Bloqueos

Ninguno.

## Relación con otras olas

- EXECUTION_ORDER (pasos 100b–107): repara los repos que las cascadas de F6 dejaron atrás.

- ARCHITECTURE D97: un solo layout de panel, fijo; los temas quedan para el sitio público, y `layout/landing` se muda aquí como primer tema (D3).
- APP_USABILITY: el panel interno.
