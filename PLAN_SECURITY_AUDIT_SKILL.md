# Plan — Integrar `webtyp/security-audit-skill` al flujo de seguridad y `devskills` (P5, D4)

> Léase `AGENTS.md` de cada repo antes de tocarlo.
> **Termina solo:** no pidas permiso ni reportes avances intermedios; cuando las verificaciones pasen, haz commit. Ejecución local (sin publicar ni abrir PR).

## Por qué

`webtyp/security-audit-skill` (fork de Cloudflare) aporta la metodología de auditoría (*Diff review*, *Unit review* incremental con baseline, *lifecycle pass* y contenedor endurecido en `containers/run.sh`) y un mecanismo oficial de contexto de organización (`org-context.cjs`: `--org-context <archivo>` o `.security-audit/context.md`) que no requiere modificar el núcleo del fork.
Por su tamaño (`SKILL.md` = 288 líneas + scripts `.cjs`), **no** se copia dentro de `webtyp/devskills/skills/` (donde `devskills` rechaza > 150 líneas): se integra mediante un **skill puente delgado** (`security-audit-flow`, ≤ 50 líneas) + un archivo de contexto de invariantes de `webtyp` + enlace del skill de Cloudflare como *vendor skill*.

## Etapas (un commit por repo)

### Etapa 1 — `webtyp/security-audit-skill` (contexto de invariantes de `webtyp`, sin tocar el núcleo upstream)

Crear `webtyp-org-context.md` en la raíz de `webtyp/security-audit-skill/` siguiendo exactamente el formato que valida `skills/security-audit/org-context.cjs` (cada sección `## <Título>` lleva una línea `Signals: w1, w2, ...` con palabras `[a-z0-9_]+` en minúsculas y viñetas concisas; cada bloque ≤ 400 bytes para caber cómodo en el presupuesto de 2048 bytes por paquete):

1. `## Zero Values Deny and Active Flags` — `Signals: is_active, is_retired, activebydefault, create, default`
   - Booleans in `webtyp` models default to `false` (closed by default). Access, network allowlists (`device_manager`), staff sign-in (`staff_manager`), pricing (`service_catalog`), external alerts (`alert_manager`) and booking availability (`appointment_booking`) must stay closed by default; inverting them to open-by-default is a security defect.
2. `## Multi-Tenant Isolation and ServerOnly Fields` — `Signals: tenant_id, tenant, serveronly, crud, search, update`
   - Every tenant-scoped read/write must derive `tenant_id` from the server store (`orm.TenantStore`), never from client filters or payloads (`ErrClientTenant`). Fields marked `ServerOnly: true` (`id`, `tenant_id`, `user_id`, `updated_at`, `RoomShift.is_active`) must never be writable from client `Create`/`Update`.
3. `## Authentication, Sessions, and Step-Up 2FA` — `Signals: dev_autologin, session, cookie, passkey, step_up, role, rbac`
   - `DEV_AUTOLOGIN` must be ignored (401) in production builds (`!dev`). Deactivating a user or revoking a session must immediately invalidate existing cookies (401). Role/permission mutations require step-up 2FA (403 without it).
4. `## Offline Sync and SignOut Cleanup` — `Signals: dbsync, indexdb, signout, logout, preferences, offline`
   - `SignOut` must close `dbsync` and wipe `IndexedDB` tables and `preferences.OfThePerson` before releasing the session so the next user on the same browser cannot read prior records.
5. `## HTTP Headers, CSRF, and RPC Access` — `Signals: httpd, csp, csrf, origin, rpc, seesownrecords`
   - Responses must carry CSP without `unsafe-eval`, session cookies with `HttpOnly` and `SameSite`, and CSRF origin checks on mutations. `SeesOwnRecords` handlers must enforce ownership on both read and write (including attachments/PDFs).

Verificación de Etapa 1:
```bash
node -e '
const fs = require("fs");
const oc = require("./skills/security-audit/org-context.cjs");
const r = oc.parseContext(fs.readFileSync("webtyp-org-context.md", "utf8"));
if (r.skipped.length || r.topics.length < 5) { console.error(r); process.exit(1); }
console.log("OK topics:", r.topics.map(t => t.name));
'
```
Debe imprimir `OK topics:` con los 5 temas y `skipped` vacío.

### Etapa 2 — `webtyp/devskills` (skill puente `security-audit-flow` ≤ 50 líneas + enlaces)

1. Crear `skills/security-audit-flow/SKILL.md` (en inglés por regla de `devskills`, **≤ 50 líneas**):
   - Frontmatter `name: security-audit-flow` y `description` cubriendo auditorías de seguridad, *diff review*, *unit review*, pentesting `S-*` y `google/mantis`.
   - Contenido conciso con las 3 capas del flujo `webtyp`:
     1. **Deterministic gate (`gotest -pentest`):** `webtyp/apptest` (`RunPentest`, `S-*`) + `govulncheck ./...`, registrado en `## Pentesting (S-*)` de `docs/TESTS.md` (**testing**). Obligatorio antes de producción.
     2. **Structured code audit (`webtyp/security-audit-skill`):** correr **Diff review** en cambios sensibles y **Unit review** (`--baseline --stale-only`) antes de releases mayores dentro de `webtyp/security-audit-skill/containers/run.sh`, pasando `--org-context /ruta/a/webtyp-org-context.md`. No copiar el fork en `devskills`; enlazar `skills/security-audit` como *vendor skill*.
     3. **Autonomous PoC sandbox (`webtyp/devflow/mantis/`):** `google/mantis` en Docker aislado (`read_only`, sin red externa ni credenciales del host) bajo demanda sobre hallazgos `needs_validation` o módulos críticos.
     4. **Closing rule (**bug-fix-flow**):** todo hallazgo confirmado se convierte primero en una historia roja `S-<ÁREA>-<NN>` en `apptest` (o en el módulo dueño), luego se corrige y queda verde en `docs/TESTS.md`.
   - Enlazar de vuelta a `[framework-map](../framework-map/SKILL.md)`, **testing**, **bug-fix-flow**, **sign-in-and-permissions** y **secrets**.
2. En `skills/framework-map/SKILL.md`:
   - Enlazar `[security-audit-flow](../security-audit-flow/SKILL.md)` en la fila de `sign-in and permissions` (o `testing`/`build` donde corresponda, sin superar 150 líneas).
3. Verificar con `wc -l`: `skills/security-audit-flow/SKILL.md` ≤ 50 líneas y `skills/framework-map/SKILL.md` ≤ 150 líneas.
4. Recompilar e instalar `devskills`:
   ```bash
   cd /home/cesar/Dev/Project/webtyp/devskills && go install ./cmd/devskills && devskills -f
   ```
   y confirmar que `~/.claude/skills/security-audit-flow/SKILL.md` existe.

### Etapa 3 — Enlace *vendor skill* local (documentado, sin tocar `devskills` Go si no hace falta)

Verificar que el enlace simbólico como *vendor skill* funciona y `devskills -f` lo preserva (regla de `devskills`: *"Vendor skills in those dirs are preserved"*):
```bash
for d in ~/.claude/skills ~/.gemini/config/skills ~/.codex/skills ~/.agents/skills; do
  [ -d "$d" ] && ln -sfn /home/cesar/Dev/Project/webtyp/security-audit-skill/skills/security-audit "$d/security-audit"
done
devskills -f
ls -la ~/.gemini/config/skills/security-audit
```
Confirmar que `devskills -f` termina en verde y preserva el symlink `security-audit`.

## Verificación de entrega

- `node` valida `webtyp-org-context.md` con 5 temas y 0 `skipped`.
- `devskills -f` verde, `security-audit-flow/SKILL.md` ≤ 50 líneas, symlink `security-audit` preservado.
- Actualizar la fila P5 en `/home/cesar/Dev/Project/webtyp/docs/SECURITY_PENTEST_MASTER_PLAN.md` a `✅ local · …`.
