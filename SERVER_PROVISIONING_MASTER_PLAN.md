# Aprovisionar servidores Debian en un solo paso — master plan
> **Status:** IN PROGRESS · 2026-12-24 · D1–D9 cerradas; `webtyp/vm` 🟢 local (`gotest` ✅, Debian 13.8 arranca y responde SSH en 9.4 s); siguiente: H0 (planes H1–H3) y probar H1 en la VM

**Objetivo (dueño, 2026-12-24):** la misma configuración que hoy se arma a mano en el VPS de pruebas se repite en cualquier máquina Debian 13 (otro VPS, o el servidor físico de una oficina tras cambiar Windows por Debian) con la mínima intervención del desarrollador. Sin Terraform ni herramientas genéricas: **webtyp da un solo camino**.

**Para retomar:** skills **binary-release** (autoactualización y operaciones con root tipadas: D39/D40), **secrets** (tokens solo en el keyring o en el destino; `.env` solo configuración), **master-plan**, **api-design** (antes de cualquier comando o paquete nuevo). Pasos manuales de hoy que este master automatiza: repo privado `cerover/claves`, `docs/roadmap/01_VPS_TAILSCALE.md` (sistema, usuarios, SSH, Tailscale, firewall) y `03_CLOUDFLARE.md` (túnel, reglas de borde, R2, tokens). Lo que viene después, por app, ya es automático: `selfupdate install` (`v0.0.73`, master [SELFHOST_DEPLOY](SELFHOST_DEPLOY_MASTER_PLAN.md)). Imagen base descargada y verificada (SHA-512 OK): `/home/cesar/Dev/VM/ISOS/debian-13-generic-amd64.qcow2`.

**Hecho en local (sin publicar):** `webtyp/vm` (creado con `gonew`, `v0.0.1` en remoto; archivos `vm.go`, `image.go`, `qemu.go`, `cloudinit.go`, `ssh.go`, `tests/vm_test.go`, `README.md`): `gotest` ✅ (`vet`, `style`, `race`, `tests`, `TestDebian13BootAndSSH` 9.4 s con QEMU/KVM + overlay CoW + `cloud-init` + SSH `root` + `CopyFile`). `framework-map` actualizado con `webtyp/vm`.

**Búsqueda en el ecosistema (**api-design** paso 0):**
- `selfupdate` (`v0.0.73`): ya tiene `UpdateSelf` (D40), `RootOnlyWritable` (S1), `RootCommands` + `InstallRule` (D39), `Target` (`deploy.Target`) y `ComposeFile` → **extender** con `selfupdate host` y proxy SNI passthrough en Go para `:443`.
- `installer/bootstrap.go`: ya genera `install.sh` con `cosign` fijado por SHA-256 y `update.ReleaseOf(repo).CosignVerify(...)` → **reutilizar** extrayendo el generador parametrizado a `webtyp/update`.
- `goflare`: ya tiene `CfClient`, `findZone`, `r2Exists`, `createNamed` y `replaceAccountToken` sobre `keyring.PersonalService` → **extender** para túnel compartido, hostname público, reglas WAF y tokens de servidor.
- `git`: patrón de referencia para credenciales personales en `keyring.PersonalService`.
- Tailscale API: no existe en `webtyp/*` → **nuevo repo** `webtyp/tailscale` con `gonew` (D8).

## Preguntas abiertas

Ninguna.

## Decisiones por implementar

| # | Decisión | Dónde se implementa |
|---|---|---|
| D1 (P1 A) | `selfupdate host` es un subcomando tipado del mismo binario `selfupdate` (autoactualización D40; operaciones con root del host sumadas a la regla D39) | H0, H1 (`selfupdate`) |
| D2 (P2 A) | Arranque de máquina nueva: Debian 13 instalado a mano + un comando en consola (`install.sh` firmado con `cosign` + `checksums.txt` → instala `/usr/local/bin/selfupdate` y corre `selfupdate host`) | H1 (`update`, `installer`, `selfupdate`) |
| D3 (P3 B) | Entrada a la tailnet sin copiar secretos a mano: `webtyp` crea por API de Tailscale (token en keyring personal, patrón `git`) una llave efímera de un solo uso, la entrega al servidor y desactiva la expiración del equipo | H2 (`tailscale`, `selfupdate`, `devflow`, `app`) |
| D4 (P4 A) | Cloudflare todo por API desde DEPLOY (túnel, hostname público, reglas WAF, bucket R2 y tokens de mínimo permiso entregados directo a `/opt/*/secrets/`) con token de arranque del keyring personal | H3 (`goflare`, `devflow`, `app`) |
| D5 (P5 A) | Dos usuarios en cada servidor: `admin` (`sudo` con clave + Tailscale SSH en modo *check* cada ~12 h) y `deploy` (sin grupo `sudo`, solo operaciones tipadas D39/D40 + Tailscale SSH en modo *accept*). Cierra P19, S5 y S7 de `SELFHOST_DEPLOY` | H1 (`selfupdate`) |
| D6 (P6 B) | Un túnel Cloudflare compartido por máquina (`/opt/host/`) con un hostname por app | H1, H3 (`selfupdate`, `goflare`) |
| D7 (dueño) | Pruebas de aprovisionamiento en máquina virtual Debian 13 (`debian-13-generic-amd64.qcow2` ya descargada en `/home/cesar/Dev/VM/ISOS/`) antes de tocar la máquina física de la oficina | H4 (VM Debian 13 + tests de integración) |
| D8 (P7 A) | Cliente de la API de Tailscale en repo propio `webtyp/tailscale` creado con `gonew` | H2 (`tailscale`) |
| D9 (P8 A) | En `/opt/host/compose.yaml` corre el único `cloudflared` unido a la red Docker externa `webtyp-edge`; ninguna app publica `:443` ni corre `cloudflared`. Para la puerta LAN `:443` en oficina multi-app, el propio `selfupdate` hace **SNI passthrough en Go puro** (~60 líneas stdlib, 0 imágenes externas: lee el `ServerName` del *ClientHello* y reenvía TCP crudo a `<app>:8443`, porque cada app ya termina su propio TLS) | H1 (`selfupdate`) |

## Fases

| Fase | Repo | Qué | Estado |
|---|---|---|---|
| H0 | `selfupdate` | Diseño con **api-design** (comando `selfupdate host`, operaciones tipadas del host, SNI passthrough, borrado de pasos manuales en hojas 01/03) | en curso: D1–D9 cerradas; falta redactar planes H1–H3 |
| H1 | `update`, `installer`, `selfupdate` | `install.sh` compartido (D2) + `selfupdate host` idempotente: parches automáticos, usuarios `admin`/`deploy` (D5), `sshd`, `nftables` con confirmación automática, Docker y stack `/opt/host/` + SNI passthrough `:443` (D6, D9) | ⬜ tras H0 |
| H2 | `tailscale` (D8), `selfupdate`, `devflow`, `app` | Tailscale por API: llave efímera de un uso + desactivar expiración + SSH *check*/*accept* (D3, D5) | ⬜ tras H1 |
| H3 | `goflare`, `selfupdate`, `devflow`, `app` | Cloudflare por API: túnel compartido, hostnames, WAF, R2 y tokens a `/opt/*/secrets/` (D4, D6) | ⬜ tras H1 |
| H4 | `vm`, VM Debian 13 | Entorno VM Debian 13 + comunicación SSH (`webtyp/vm`) para probar H1–H3 y aceptación final (D7): Debian 13 limpio → un comando → apps sanas, sin pasos del panel | base `webtyp/vm` 🟢 local (`gotest` ✅); aceptación tras H1–H3 |

## Bloqueos

- Ninguno.

## Relación con otras olas

- [SELFHOST_DEPLOY](SELFHOST_DEPLOY_MASTER_PLAN.md): D39/D40 (`selfupdate v0.0.73`) son la base; D5 aquí resuelve su P19 y desbloquea S5 y S7.
