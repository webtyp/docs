# Plan — Reglas en `devskills` (P2) y sandbox Docker para `google/mantis` (P3) (D2–D3)

> Léase `AGENTS.md` de cada repo antes de cualquier cambio.
> **Termina solo:** no pidas permiso ni reportes avances intermedios; cuando las comprobaciones pasen, haz commit. Ejecución local (sin publicar ni abrir PR).

## Por qué

Complementa P1 (`webtyp/apptest` + `webtyp/devflow`):
- **P2 (`webtyp/devskills`):** fija la regla permanente de que toda brecha de seguridad se cierra primero con una historia de pentesting `S-*` en rojo y se registra en `## Pentesting (S-*)` de `docs/TESTS.md`.
- **P3 (`webtyp/devflow/mantis/`):** provee un contenedor Docker **aislado** para correr `github.com/google/mantis` bajo demanda o antes de releases mayores sobre cualquier repo de `webtyp` o una app con semilla demo, sin exponer el host, la red interna ni credenciales reales.

## Etapas (un commit por repo)

### Etapa 1 (P2) — `webtyp/devskills`

1. En `skills/testing/SKILL.md`:
   - Agregar una subsección breve (≤ 12 líneas, respetando el límite de 150 líneas del skill):
     - **Historias de pentesting (`S-<ÁREA>-<NN>`):** viven en `webtyp/apptest` (`PentestSuite`, ataques estándar del marco) y en `tests/pentest_test.go` (`//go:build pentest`) de cada app consumidora (`apptest.RunPentest`).
     - Se ejecutan con `gotest -pentest` (corre `//go:build pentest` + `govulncheck ./...`) como puerta obligatoria antes de salir a producción.
     - Se indexan en la sección `## Pentesting (S-*)` del `docs/TESTS.md` de cada repo con estado `🟢`/`🔴`.
2. En `skills/bug-fix-flow/SKILL.md`:
   - Agregar 2 líneas: cuando el defecto es una **brecha de seguridad**, la prueba roja obligatoria es una historia `S-<ÁREA>-<NN>` en `apptest` (o en el módulo dueño), de modo que la brecha quede registrada y nunca vuelva a abrirse.
3. Verificar con `wc -l` que ambos `SKILL.md` siguen ≤ 150 líneas y ejecutar `devskills -f` para sincronizar a todos los agentes instalados.

### Etapa 2 (P3) — `webtyp/devflow/mantis/` (Docker aislado para `google/mantis`)

Crear la carpeta `mantis/` dentro de `webtyp/devflow/` (herramienta de desarrollo, nunca importada por apps ni binarios WASM) con 3 archivos:

1. **`mantis/Dockerfile`:**
   - Imagen base Python 3.12 + Go 1.24 + `git` (usuario no-root `mantis`).
   - Clona `https://github.com/google/mantis` en un commit/tag fijado (o instala su paquete) dentro de `/opt/mantis`.
   - `WORKDIR /workspace` (donde se monta el repo a auditar en **solo lectura** `:ro`, copiándolo a `/tmp/audit` dentro del contenedor para que nunca modifique el árbol del host).
2. **`mantis/compose.yaml`:**
   - Servicio `mantis` con:
     - `read_only: true` + `tmpfs: [/tmp:rw,size=2g]`
     - `cap_drop: [ALL]`
     - `security_opt: [no-new-privileges:true]`
     - `volumes`: solo `${TARGET_REPO:?ruta al repo a auditar}:/workspace:ro` y `./reports:/reports:rw` — **prohibido** montar `$HOME`, `~/.gemini`, `~/.ssh`, `.env` ni sockets de Docker.
     - `environment`: únicamente `GEMINI_API_KEY` (leída del keyring/entorno solo para esa sesión; nunca escrita en disco).
     - `mem_limit: 4g`, `cpus: 2`.
3. **`mantis/README.md`** (en inglés por ser repo `webtyp/*`, ≤ 100 líneas):
   - Cómo ejecutar una auditoría aislada sobre una librería de `webtyp` o una app con semilla demo (`TARGET_REPO=/ruta/al/repo docker compose run --rm mantis ...`).
   - Reglas de seguridad: nunca montar datos reales de producción ni credenciales de nube/DB; tratar cualquier salida o parche de Mantis como no confiable hasta revisarlo.
   - Flujo de cierre de brechas: hallazgo confirmado en `reports/` → escribir historia roja `S-<ÁREA>-<NN>` en `apptest` → corregir en el framework/módulo → `gotest -pentest` verde → registrar fila en `docs/TESTS.md`.

## Verificación de entrega

- `devskills -f` sin errores y ambos skills ≤ 150 líneas.
- `docker compose -f webtyp/devflow/mantis/compose.yaml config` válido (sintaxis verificada; no requiere lanzar Mantis en esta etapa).
- `gotest` verde en `webtyp/devflow`.
