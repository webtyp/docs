# Mitigación de la auditoría de seguridad — master plan
> **Status:** IN PROGRESS · 2026-12-29 · «dominios solo por HTTPS» 🟢 local, sin publicar; además espera al dueño: **renovar el token de Cloudflare de `iam`** (ver Bloqueos). Publicado lo primero y hecho lo segundo, se cierra.

**Qué es:** cerrar lo que encontró la auditoría de seguridad de webtyp del 2026-11-30. `webtyp/docs` no está en git.

**Para retomar:** skills **master-plan**, **secrets**, **goflare** vía **app-rest-edge**. Se prueba en `veltylabs/iam` (Cloudflare).

## Preguntas abiertas

Ninguna.

## Decisiones por implementar

Ninguna. Las decisiones implementadas viven en los docs de cada repo y en los skills **sign-in-and-permissions**, **webtyp-app**, **dev-autologin**, **module-layout**, **binary-release**, **webtyp-install**.

## Fases

Cerrado (publicado, sin pendientes), 2026-11-30 / 12-01:
- **Acceso y sesiones:** `auth` v0.0.140 · `appkit` v0.2.58 · `staff_manager` v0.1.223 · `apptest` v0.0.6 · `jwt` v0.1.48 · `iam` v0.0.130.
- **Transporte:** `router` v0.5.12 · `server` v0.2.148 · `cloudflare` v0.0.97 · `mcp` v0.3.37 · `definitionc` v0.1.51.
- **Datos:** `crud` v0.0.22 · `orm` v0.12.45 · `clinical_encounter` v0.2.87 · `payment_manager` v0.4.66.
- **Herramientas y releases firmados:** `app` v0.8.88 (daemon solo local con token; actualización firmada) · `update` v0.0.14 · `gorelease` v0.1.39 · `installer` v0.0.53 · `goflare` v0.5.97 · `selfupdate` v0.0.24 · `devflow` v0.4.226; releases inmutables en `app`, `installer`, `gorelease`, `goflare`, `selfupdate`; paquete `ghcr.io/webtyp/selfupdate` público.

Cómo verificar: `gotest` en cada repo. Releases: `gh release view <tag> --repo webtyp/<repo> --json isImmutable,assets` (trae `checksums.txt.sigstore.json`).

**Dominios solo por HTTPS** · 🟢 local, 2026-12-29, sin publicar. Cloudflare deja cada dominio nuevo abierto por `http://` y con
TLS 1.0, y nuestro despliegue no lo cerraba. Ahora `cloudflareapi.AttachDomain` enciende «Always Use HTTPS» y exige TLS 1.2
antes de conectar el dominio; si no puede, responde `ErrHTTPSNotEnforced` y no lo conecta. Cubre a `goflare` y a la publicación
de sitios (`publicsite`).
- Archivos: `cloudflareapi` (`https.go`, `domain.go`, pruebas, docs) · `goflare` (`cloudflare.go`, `target_check.go`,
  `site_token.go`, pruebas, docs; `replace webtyp.com/cloudflareapi => ../cloudflareapi`) · `publicsite`
  (solo `tests/worker_publisher_test.go`; sus demás cambios son de otra ola).
- **Al publicar:** los tokens ya creados no tienen el permiso «Zone → Zone Settings → Edit». Hay que renovar el de
  `CLOUDFLARE_SITE_TOKEN` de mjosefa-cms y los de las Actions que despliegan con dominio, o ese despliegue se detiene.
- Falta: probar un despliegue real con un token nuevo.

## Bloqueos
- 2026-11-30 · **iam no llega a producción.** El paso de deploy responde `GET /accounts/…/d1/database → HTTP 401`: el token de Cloudflare guardado en las Actions de `veltylabs/iam` está vencido o sin permiso de D1. **Dueño:** renovarlo (GitHub → `veltylabs/iam` → Settings → Secrets, skill **secrets**) y relanzar el último run. Al desplegar, `iam` usará `webtyp/goflare@v1`, que ahora verifica la firma del binario: confirmar que el run pasa ese paso. Hasta entonces producción sigue sin las correcciones de sesión, OAuth y segundo factor.

## Relación con otras olas
- **APP_USABILITY:** U9 (D66) saca el tenant de los `*Args`; `crud` (`ErrClientTenant`) impide que vuelva en los filtros de lectura.
- **ARCHITECTURE:** fallas de cascada viejas anotadas ahí (`idempotency`, `supply_manager`, `pharmacy_manager`, `editorial`, `network_manager`, `wasmbrowsertest`).
