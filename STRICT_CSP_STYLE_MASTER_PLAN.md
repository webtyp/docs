# Strict CSP Style Enforcement — Master Plan

## Objetivo
Eliminar de forma determinista el uso de `Attr("style", ...)` y `BindAttr("style", ...)` en todo el ecosistema `webtyp`, evitando que el error aparezca recién en tiempo de ejecución en el navegador (`panic: dom: inline style attribute is forbidden under strict CSP`).

---

## Recomendaciones

### 1. Paridad en `elementStub` (`webtyp/dom`)
- **Qué:** Hacer que `elementStub.Attr("style", ...)` y `elementStub.BindAttr("style", ...)` disparen el mismo `panic` que `elementWasm`.
- **Por qué:** Actualmente `go test` en stdlib/servidor puede pasar en verde porque el stub acepta `"style"`, ocultando el fallo hasta que se abre la app en WASM.
- **Esfuerzo:** Muy bajo (1–2 líneas en `dom`).

### 2. Analizador estático `no-inline-style` en `gotest` (`webtyp/devflow` / `gotest`)
- **Qué:** Agregar una pasada `go/analysis` que detecte llamadas a `.Attr("style", ...)` y `.BindAttr("style", ...)` con el literal `"style"` y las reporte como error en `gotest` / CI.
- **Por qué:** Es 100% determinista: detecta el uso incluso en ramas de `Render()` que no tienen cobertura de tests unitarios, antes de compilar WASM.
- **Esfuerzo:** Bajo.

### 3. Regla de estilo en componentes (`webtyp/components` + `widgetstyle`)
- **Qué:** Reservar `Element.StyleProp` / `BindStyleProp` exclusivamente para valores dinámicos calculados en runtime (ej. coordenadas o porcentajes) y mover estilos estáticos (`width: 100%`, `border: none`) a `buildassets/css.go` usando `widgetstyle`.
- **Por qué:** Mantiene el CSS declarativo, cacheable y alineado con el sistema de temas de `widgetstyle`.

---

## Preguntas abiertas para decisión
1. ¿Aplicamos la paridad en `elementStub` de inmediato?
2. ¿Dónde conviene vivir el analizador `no-inline-style` (en `gotest` como gate obligatorio o como regla de `vet`)?
