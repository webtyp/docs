# Despliegue continuo en servidor propio — master plan
> **Status:** IN PROGRESS · 2026-12-29 · C29, C30, C34, C35 y C36 **publicados**. GitHub ya compila la app, pero no puede guardar la imagen: 403 (C32). **Espera al dueño:** dar al repo de la app permiso *Write* en su paquete. Después: relanzar el Release (C21)

**Aceptación (dueño, 2026-12-23): en la app privada hago un cambio, corro `gopush`, y el cambio se ve en producción. Nada más.**
Ampliada el 2026-12-29: a quien tiene la app abierta le aparece el aviso de versión nueva, y al recargar ve el cambio.

**Para retomar:** este archivo es el único plan del camino de publicación (no está en `EXECUTION_ORDER`). Skills:
**bug-fix-flow** (test que falla → cerrar el hueco → barrer), **testing**, **secrets**, **codejob** (`gopush`). La instalación
real, el servidor y sus preguntas están en el master de la app privada:
`cerover/mjosefa-cms/docs/PRUEBA_EN_CLINICA_MASTER_PLAN.md`. El VPS de pruebas anterior ya no existe.

**Lo que ya funciona** (contrato en `selfupdate/docs/ARCHITECTURE.md`; probado en vivo en el VPS hasta `v0.0.147`):
`gopush` sube el tag; `selfupdate install` verifica la firma, escribe `/opt/<app>/` y levanta base, migración, app, túnel y
supervisor; el supervisor copia la base antes de cambiar y vuelve atrás si `/health` falla; `gopush` instala por SSH con una
regla de `sudo` que solo permite ese comando (`SERVER_SSH` en el `.env` de la app); pantalla «Actualizaciones».

**Cerrado (publicado, sin pendientes):** C1–C16, C19, C20, C22, C23, S1–S4, S4d (falta decidir si sobra el contador del menú «Actualizaciones», ahora que sale el aviso), U4, y SERVER_PROVISIONING (`selfupdate host`).
Las versiones están en git.
**2026-12-29:** C29 `keyring v0.2.18` · C30 `pwa v0.3.0`, `layout v0.4.0` · C34, C35, C36 `selfupdate v0.1.0`, `deploy v0.3.0`, `goflare v0.6.0`,
`cloudflareapi v0.1.0`, `devflow v0.5.0`, `app v0.10.0`. Huecos cerrados al publicar: `gopush` y `codejob` rechazan una opción que no conocen
(antes la tomaban como mensaje y publicaban); `git v0.0.17` ya no sube un tag viejo que no está en HEAD; `gorelease v0.1.136` explica el 403.
Falta ver con servicios reales: el aviso (C30), las claves (C34) y la instalación (C36), en la prueba de la app privada.
**P21 cerrada:** `webtyp/gamepad` ya es público, así que C25 se puede publicar.

## Preguntas abiertas

Ninguna.

## Decisiones por implementar

| # | Decisión | Dónde se implementa |
|---|---|---|
| D41 | Los Release de la app se firman en GitHub Actions, no en la laptop. Código publicado; falta el primer Release real | C21 |

## Fases

| Fase | Repo | Qué | Estado |
|---|---|---|---|
| C32 | GitHub (dueño) | **El paquete de la imagen se creó desde una laptop, y el repo de la app no puede escribir en él** (403 confirmado con `v0.1.0`; GitHub lo documenta así y no hay API). El dueño entra una sola vez en `https://github.com/orgs/<org>/packages/container/<app>/settings` → *Manage Actions access* → *Add Repository* → el repo de la app → *Write* | 🔴 dueño |
| C21 | app privada | D41: primer Release firmado por GitHub e instalado en un servidor | ⬜ tras C32: `gh run rerun <id> -R <org>/<app>` del Release de `v0.1.0`, sin publicar otra versión |
| C31 | `selfupdate` (`host.go`) | `selfupdate host` supone una máquina vacía. En una que ya presta otros servicios los corta: escribe un firewall que solo acepta Tailscale (y 443 si se pide), descarta el paso entre redes y apaga la entrada por clave. Cerrar: si encuentra otras reglas de entrada o un puente de red con máquinas virtuales, se detiene y dice qué encontró. Mientras tanto no se corre ahí | ⬜ |
| C33 | `selfupdate`, `deploy` | El `compose.yaml` generado no le entrega a la app su propia configuración ni sus secretos declarados (`Deploy().Secrets`, `deploy.ToRuntime`): solo los del instalador. Una app que publica su sitio web desde el servidor no puede hacerlo. Pasa por **api-design** antes de escribir código | ⬜ después de la salida |
| C25 | `devflow` | `gopush` de un repo público rechaza depender de uno privado. Escrita y probada: `docs/C25_PRIVATE_REQUIREMENT.patch` (`git apply` en `devflow`, publicar, borrar el parche) | ⬜ sin bloqueo |
| C26 | `devflow` (cascada) | `go get` falla si `sum.golang.org` aún no conoce el tag (~30 min); hoy reintenta solo 5 s. Cerrar: test con un servidor falso que niega N veces → distinguir «aún no indexado» y esperar con plazo | ⬜ |
| C27 | `devflow` (cascada) | La cascada no actualiza los `go.mod` anidados con `replace` (`components/tests/browser`, `layout/tests`, `definitionc/tests`): «updates to go.mod needed». Cerrar con un repo de prueba que tenga un módulo anidado | ⬜ |
| C28 | `devflow` (`gate_failure_cache.go`) | Un corte de red al subir queda guardado como prueba fallida, y el reintento responde «cached». Solo debe guardarse un fallo de `gotest` | ⬜ |
| C18 | `clinical_encounter`, `dbsync` | Con todas las historias en paralelo, a veces guardar una ficha da «404 record not found»; sola pasa. El error que se tragaba la agenda ya se muestra. Falta un test que lo reproduzca bajo carga y la causa | ⬜ |
| S8 | `selfupdate`, app | Lo que ve una persona que está escribiendo cuando el servidor se reinicia: nada escrito se pierde. Hoy lo cubre un módulo con `LocalScreens`; los demás muestran un error y conservan el formulario. Se comprueba con C30 en la prueba en vivo | ⬜ |
| S5, S7 | servidor, Tailscale | Usuario `deploy` sin administrador y sin la confirmación por navegador cada ~12 h, que corta `gopush` | ⬜ decidido (D24 del plan de la app); se hace en sus F1 y F2 |
| S6 | GitHub | Revisar que los otros 3 miembros de `veltylabs` no puedan escribir en repos que publican binarios. Los 46 repos privados no admiten la regla de tags en el plan gratuito | ⬜ dueño |

## Bloqueos
- 2026-12-29 · C21 espera el permiso del paquete (C32), que solo puede dar el dueño.

## Relación con otras olas
- **Instalación y prueba en vivo:** `cerover/mjosefa-cms/docs/PRUEBA_EN_CLINICA_MASTER_PLAN.md`. Su F0 espera el primer Release (C21).
- **CLAVES_Y_RESPALDOS** (mismo repo privado): agregará a `selfupdate` la subida cifrada de copias.
- **OFFLINE_FIRST:** S8 usa su cola de cambios sin enviar.
- **EXECUTION_ORDER:** no incluye nada de aquí; este plan va antes.
