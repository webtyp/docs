# Despliegue continuo en servidor propio — master plan
> **Status:** IN PROGRESS · 2026-12-24 · C8, C13, C14 en vivo; C20 (D40) en vivo. Siguiente: C21 (D41). Luego S4, C15, C16, C19, C10, C12, C18, C4; S5/S7 esperan P5 de SERVER_PROVISIONING; S6 espera al dueño

**Aceptación (dueño, 2026-12-23): en `mjosefa-cms` hago un cambio, corro `gopush`, y el cambio se ve en producción. Nada más.**

**Objetivo:** un cambio publicado con `gopush` llega solo al servidor, y `webtyp/app` (pestaña DEPLOY y MCP) hace o guía todo lo demás. Ningún código ni token se pega a mano después de la instalación. Cada paso manual que quede es un defecto.

**Para retomar:** este archivo es el único plan del despliegue (no está en `EXECUTION_ORDER`); un ejecutor toma una fase `⬜`, pone su marca `[Agente · fecha hora]` en `Estado` y la ejecuta. Reparto y orden: ver `## Fases`. Skills **bug-fix-flow** (cada defecto: test que falla → cerrar el hueco → barrer), **testing**, **secrets**, **local-agents** (ejecutores), **codejob** (`gopush`). App de prueba: la app privada del primer despliegue (su master: `cerover/mjosefa-cms/docs/DEMO_EN_LINEA_MASTER_PLAN.md`, sección «Defectos del framework», con el detalle y los rodeos activos en su servidor).

**Lo que ya existe y funciona** (decisiones D1–D30, implementadas; contrato en `selfupdate/docs/ARCHITECTURE.md`): `gorelease <tag>` construye la imagen, firma el manifiesto y crea el Release; `selfupdate install` baja el Release, verifica la firma, escribe `/opt/<app>/` y levanta `db`, `migrate`, `app`, `cloudflared` y el supervisor; la pestaña DEPLOY de `webtyp/app` ya cablea `Check/Provision/Release` (`app/deploy_tools.go`). Verificado en vivo el 2026-12-23: con los rodeos, la app sirve CMS, sitio, `/health` y certificado por el túnel.

**Servidor de pruebas (dueño, 2026-12-23):** toda prueba de despliegue usa el servidor que ya está instalado para la app privada (mismo servidor y mismo dominio; acceso, rodeos activos y estado en el master de la app) hasta que el flujo funcione solo. No se monta otro servidor ni otro dominio; C8 reinstala limpio sobre ese mismo servidor.

**Ya corregido:** G3 — `sitec` v0.2.161 incluye el diccionario en `ModeRelease` (antes todo salía en inglés en producción); `gorelease` v0.1.111 lo usa.

## Preguntas abiertas

- **P20 (S6):** ¿aplico en la org rulesets que protejan los tags `v*` y bloqueen cambios en `.github/workflows/**`, con excepción solo para administradores? Recomendado: sí; con D40 y D41 quien firme como el repo llega solo a todos los servidores.
- **P19 → se decide como P5 en [SERVER_PROVISIONING](SERVER_PROVISIONING_MASTER_PLAN.md)** (usuarios `admin` y `deploy` con papeles distintos; afecta cómo se arma cada máquina).

## Decisiones por implementar

| # | Decisión | Dónde se implementa |
|---|---|---|
| D41 (P18 = sí, dueño 2026-12-24) | **Los Release de la app se firman en GitHub Actions (keyless, como los binarios), no en la laptop.** `gopush` solo empuja el tag; el workflow construye la imagen, la sube a GHCR y firma el manifiesto; el supervisor verifica la identidad «repo + workflow + tag» (`update.ReleaseOf`) en vez de `update.pub`. La clave local y `gorelease.Local` desaparecen; un solo camino para binarios y apps. Cierra S2 y C10 (build limpio, nunca el `main.go` viejo del disco) | C21 |

D31–D39 publicadas y probadas en vivo (contrato en `selfupdate/docs/ARCHITECTURE.md` y `README.md`, `gorelease/README.md`, `devflow/docs/GOPUSH.md`, `git/README.md`).

## Fases

Publicadas en esta ola: C1 `selfupdate v0.0.70` · C5 `server v0.2.174`, `appkitc v0.0.170` · C2 `keyring v0.2.16`, `gorelease v0.1.112` · C3 `git v0.0.13` · C6 `auth v0.0.253` · C7a `apptest v0.0.31` · C7b + C9 `devflow v0.4.273` · C11 (D38) `git v0.0.14`, `gorelease v0.1.113`, `devflow v0.4.274` (`gopush` instalado publica al servidor y consigue solo el permiso de GitHub) · C14 `selfupdate v0.0.71`, `appkitc v0.0.172`. Cerradas antes: S0, S2 (`gorelease` imagen + Release), S3, S4a–S4f (`selfupdate`), S5, S9/S12 (`update`), S10 (`ddl`), S11 (`env`), S13 (`server`). Pendientes de antes: **S4d** (módulo de actualizaciones de la app) y **S8** (cliente ante reinicio del servidor), sin cambios.

Dos agentes, mitades sin repos ni archivos en común. **Mitad A — Opus** (planificador/revisor y ejecutor; el único que escribe en este archivo): C2, C3, C4, C7b, C9 y C8. **Mitad B — NEON** (ejecutor; trabaja solo con [EXEC_NEON.md](EXEC_NEON.md), lee este archivo pero **no lo escribe**): C1, C5, C6, C7a. Opus revisa cada `✅` de NEON en su EXEC y le escribe `Revisado: publicar`.

| Fase | Repo | Qué | Estado |
|---|---|---|---|
| C4 | `app` | DEPLOY usa `devflow/deployment` (D31, GitHub real) | [Opus · 2026-12-23 19:30] 🟢 local; `replace` devflow, gorelease, keyring, git en `app/go.mod`; se publica con el resto del árbol de `app` (otras olas sin publicar ahí) |
| C10 | `gorelease` (o puerta de `gotest`) | El `web/server/main.go` generado (ignorado por git) solo se regenera cuando alguien corre `webtyp` con un `appkitc` nuevo; `gorelease` construye la imagen con el que haya en disco, aunque sea viejo (así salió S7/S8). Cerrar: el build de la imagen (o `gotest`) falla si el generado no coincide con lo que produce el `appkitc` vigente (skill **bug-fix-flow**) | ⬜ Opus, tras C8 |
| C13 | `selfupdate`, `devflow/deployment`, `env`, `git`, `gorelease` | D39 | [Opus · 2026-12-24 01:20] ✅ en vivo: el dueño corrió `install` v0.0.72 con `sudo` una vez y quedó la regla; desde la laptop, `ssh … sudo -n /usr/local/bin/selfupdate install <owner/repo>` instala sin clave y cada línea se ve; todo lo demás (`selfupdate` sin argumentos, `true`) sigue pidiendo clave. `SERVER_SSH` en el `.env` de la app. Publicado: `selfupdate v0.0.72`, `env v0.1.13`, `git v0.0.15`, `gorelease v0.1.117`, `devflow v0.4.280` |
| C12 | `selfupdate/updates` | En desarrollo (sin supervisor) la tarea `software_update.check` falla cada 5 min y llena el log: «the update service does not answer (times in a row: N)». Sin `SUPERVISOR_URL` alcanzable en dev no debe correr ni avisar | ⬜ tras C8 |
| U4 | `pwa` | `buildassets/sw.go:42`: `sw.register("/sw.js")` con texto plano viola `require-trusted-types-for` (debe pasar un `TrustedScriptURL` por una política, como `dom` y `webmcp`) | ⬜ tras C8, fuera del camino crítico |
| C14 | `selfupdate`, `appkitc` | «Actualizaciones» en producción: «Aplicar» → 500 `relation "software_update_apply" does not exist`, botones sin estilo, textos en inglés. Causas: (a) `updates` sin paquete `migrate`; (b) `appkitc` resolvía el `migrate` de un módulo con `build.Default` (go.mod de la carpeta del proceso, no de la app) y omitía en silencio los que solo están en la caché; (c) `h.Button` crudo en vez de `actionbutton`; (d) traducciones en `updates/lang.json` (subpaquete: el diccionario solo lee la raíz del módulo) | [Opus · 2026-12-23 23:59] ✅ publicado: `updates/migrate` + test en SQLite (la base en memoria escondía la tabla faltante), `ctx.Dir = rootDir` + test, `actionbutton`, traducciones fusionadas en `selfupdate/lang.json`. App regenerada (paso `updates` en `migrations.go`), publicada en `v0.0.147` |
| C15 | `appkit`/`migrate` (o `appkitc`) | Hueco que dejó pasar C14(a): un módulo en `App.Modules` con entidades guardadas y sin migración compila, pasa `gotest` (base en memoria) y solo falla en producción. Cerrar: `migrate.App` (o `backend.Build`) verifica, tras migrar, que cada entidad con clave primaria de `App.Modules` tiene su tabla, y falla nombrando módulo y tabla | ⬜ Opus, tras C8 |
| C16 | `langc` | Hueco de C14(d): un `lang.json` fuera de la raíz del módulo se ignora sin aviso. Cerrar: `langc sync` falla si encuentra uno, y mueve sus claves a la raíz | ⬜ tras C8 |
| C17 | `server`/`sse` (lo atiende el agente de `DEMO_ERRORES_CONSOLA`) | «Reconectando…» permanente en producción: cloudflared registra `stream canceled by remote` en `/notices` y `/api/dbsync/events` cada ~2,5 min | otro agente (commit «SSE heartbeat for Cloudflare 524» en la app); Opus no lo toca |
| C18 | `clinical_encounter` / `dbsync` (a investigar) | Historia intermitente `H-ENCOUNTER-03` de la app privada: con todas las historias en paralelo, guardar una ficha nueva muestra «Could not save: loopback: 404 record not found» y el diagnóstico no aparece; sola pasa (2/2). 3 de 3 `gopush` fallan en una historia de fichas distinta (`-03`, `-08`, `-02`; en `-02` la agenda de hoy sale «0 / 0»). Descartado: zona horaria (todo usa la zona de la app; solas pasan después de 00:00 UTC; reloj del servidor sincronizado, UTC). Descartado también el límite de 4 pedidos (cada historia levanta su propio servidor). Queda: saturación con ~70 apps + navegadores en paralelo (pasos > 30 s) y, aparte, `clinical_encounter/ui/browser.go:101` descarta en silencio el error de la agenda (se ve «0 / 0» en vez del error: defecto zero-debt por sí solo). Test que lo reproduzca bajo carga → causa → hueco (zero-debt: no se reintenta y se olvida) | ⬜ tras C8 |
| C20 | `update`, `selfupdate` | D40 + S1 + S3 | [Opus · 2026-12-24 02:00] ✅ publicado: `update v0.0.19` (`InstallRelease`, movido de `app/update.go`), `selfupdate v0.0.73` (`UpdateSelf` antes de `install`, nunca baja de versión, `RootOnlyWritable`, `RootCommands`). En vivo 2026-12-24: el dueño instaló v0.0.73 (última vez a mano); `ssh … sudo -n … install` pasa S1 y reescribe la regla; el reemplazo automático se verá con el próximo Release de `selfupdate`. Deuda: `app/update.go` debe usar `update.InstallRelease` y borrar `applyRelease` (sale con C4) |
| S1 | `selfupdate` | La regla NOPASSWD vale tanto como la protección del binario: si el usuario de despliegue pudiera escribir `/usr/local/bin/selfupdate` (o su carpeta), la regla sería root. Hoy no se verifica. Cerrar en C20: `install` rechaza escribir la regla si el binario o su carpeta no son de root o son escribibles por otros | ✅ en C20 (`selfupdate v0.0.73`) |
| S2 | `gorelease`, `selfupdate` | La clave que firma los Release de la app vive en la laptop (keyring): quien robe la laptop firma una versión que el supervisor (con `docker.sock`, root de hecho) instala. Mitigación: D41 | ⬜ en C21 |
| S3 | `selfupdate` | Con la autoactualización, un atacante que sirva un Release viejo (firmado pero vulnerable) haría bajar de versión. Cerrar en C20: nunca instalar una versión menor que la actual | ✅ en C20 (`selfupdate v0.0.73`) |
| S4 | `selfupdate` (supervisor) | El contenedor `app` tiene `SUPERVISOR_TOKEN`, y el supervisor acepta con él `/restore`: una falla explotable en la app podría restaurar un respaldo viejo (pérdida de datos). Mitigación: la app solo puede `status`/`check`/`apply`; `restore` pasa a operación tipada de root (`selfupdate restore <app> <archivo>` en la regla, por SSH desde DEPLOY) | ⬜ tras C20 |
| S7 | servidor | Tailscale SSH en modo *check* (hoja 01 de la infraestructura) pide confirmar en el navegador cada ~12 h: pasado ese plazo, la instalación por SSH de `gopush`/DEPLOY falla sin que nadie lo note. Mitigación: P5 de SERVER_PROVISIONING (`deploy` en modo *accept*, limitado a operaciones tipadas) | ⬜ espera P5 |
| S5 | servidor | El usuario de despliegue sigue en el grupo `sudo` (con clave): un keylogger en la laptop da root completo. Mitigación: P19 | ⬜ espera P19 |
| S6 | GitHub (org) | Quien pueda editar `.github/workflows` o empujar tags en `webtyp/selfupdate` firma como él → root en todos los servidores (con D40, automático). Revisado 2026-12-24: releases inmutables **sí**; rulesets **ninguno** (cualquiera con escritura crea tags `v*` y edita workflows). Mitigación sin romper `gopush` (empuja directo a `main` como el dueño): ruleset de tags `v*` y ruleset de push que bloquea cambios en `.github/workflows/**`, ambos con bypass solo para administradores de la org; aplicarlo a todos los repos con binarios | ⬜ decisión del dueño (cambia permisos de la org) |
| C21 | `gorelease`, `selfupdate`, `devflow`, app privada | D41: workflow de Release de la app (desde `gorelease.BinaryRelease` con `Image` o uno hermano para apps privadas: `PrivateModules`), verificación keyless del manifiesto en el supervisor, `gopush` deja de construir localmente; borrar `gorelease.Local`, la clave de firma y `update.pub` (migración: el servidor acepta ambas firmas una versión, luego solo keyless) | ⬜ Opus, siguiente |
| C19 | `selfupdate` | (a) README «Step 1» dice `go install` en el servidor (no tiene Go): debe ser el binario firmado del Release (`checksums.txt`). (b) → D40/C20 | ⬜ tras C13 en vivo |
| C8 | app privada | Aceptación | [Opus · 2026-12-24 00:25] ✅ el cambio de prueba se ve en producción (`v0.0.145`, instalada por el dueño con `sudo selfupdate install`). `v0.0.147` (C14) publicada: la aplica el supervisor sin sesiones abiertas o «Aplicar» |

### C4 · `app` (DEPLOY) — Opus
- `deploy_tools.go:83`: `gorelease.NewCI` recibe el keyring de D31 (hoy `personal`, distinto del CLI → «Signing key ❌», y «Provision» crearía una clave nueva que el servidor rechaza) y un `GitHub` real (hoy nil). Test: con la clave en el keyring viejo, `Check` no la marca faltante.

## Bloqueos

- Ninguno.

## Relación con otras olas

- Consumidor y aceptación en vivo: master de la app privada (`DEMO_EN_LINEA_MASTER_PLAN.md`); sus rodeos se borran en C8.
- Aprovisionar la máquina (sistema, Tailscale, firewall, Cloudflare): [SERVER_PROVISIONING](SERVER_PROVISIONING_MASTER_PLAN.md).
- Extiende DEPLOY_WIZARD (cerrado). OFFLINE_FIRST: S8 depende de su cola. SECURITY_BY_DEFAULT: firma antes de ejecutar, nada en `/health`.
