# Ver e imprimir documentos — master plan
> **Status:** CLOSED · 2026-12-07 · D1–D5 publicadas; el detalle de cada decisión, en git · Primer consumidor: la ficha clínica (`veltylabs/mjosefa-cms/docs/FICHA_CLINICA_DOCUMENTOS_MASTER_PLAN.md`, D12/D16)

**Qué fue:** un visor único para PDF, imagen y video, e «Imprimir» directo, con el CSP cerrado por defecto.

## Cómo quedó

- **`webtyp/print`** (v0.0.2): `print.PDF(bytes)` e `print.Image(url)`; iframe oculto con `blob:` y diálogo nativo (`--kiosk-printing` / Edge `SilentPrintingEnabled` en los equipos de la clínica); valida `%PDF-` y `application/pdf`, libera con `URL.revokeObjectURL`.
- **`components/mediaviewer`**: `PDF`, `Image`, `Video`, `Show`, `Clear`, `Print`; escritorio con todas las páginas en `<iframe>` y botón Imprimir solo en imprimibles; Android sin visor de PDF e iOS/iPadOS: botón «Abrir PDF» (`target="_blank"`), sin `pdf.js`.
- **CSP:** `router/security.Policy.AllowBlobMedia()` se activa solo cuando un paquete declara `js.Script{BlobMedia: true}` → `sitec` lo escribe en `csp.json` → `server/httpd` lo aplica.
- **Íconos** en `webtyp/icons`: `camera`, `joystick`, `printer`, `paperclip`.

## Lo que queda, y dónde vive

Nada. El uso en la ficha clínica es F4 de FICHA_CLINICA_DOCUMENTOS.
