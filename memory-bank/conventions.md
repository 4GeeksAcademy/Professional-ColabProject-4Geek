# Conventions

> **Resumen:** Convenciones que siguen todas las personas y agentes del equipo.
> **Última actualización:** 2026-12-25 · **Relacionado:** [AGENTS.md](../AGENTS.md), [DESIGN.md](../DESIGN.md)

## Ramas
- Nunca trabajar en `main` (está protegida: requiere PR y **2 aprobaciones**; la del autor no cuenta).
- Una rama por tarea: `feature/<tarea>` en minúsculas con guiones, sin espacios ni apóstrofes.
- Crear la rama desde `main` actualizado: `git checkout main && git pull && git checkout -b feature/<tarea>`.
- Antes de abrir o actualizar un PR: `git pull origin main` en tu rama.
- Conflictos: se resuelven en equipo (avisa por Slack a quien tocó el mismo archivo). Nunca sobrescribir el trabajo de otra persona sin acordarlo.

## Commits
- Conventional Commits: `type(scope): descripción`. Tipos: `feat`, `fix`, `docs`, `style`, `refactor`, `chore`.
- Scope = la página o el componente; descripción en español: `feat(catalog): agrega filtros de talla`, `fix(navbar): alinea la insignia del carrito`.
- Commits pequeños y frecuentes, **un cambio lógico por commit**. Nunca `git add .`; añadir archivos por nombre.
- Nunca reescribir historia ya subida (`--force`, `amend` de commits subidos).

## Pull Requests
- Título = el commit principal. Descripción: qué contiene, checklist de la spec marcado, capturas a 375, 768 y 1280 px, y resultado del validador de Schema.org si aplica.
- Cada PR necesita 2 aprobaciones (ver "Revisión cruzada" en `projectbrief.md`). Si subes cambios después de una aprobación, avisa a los revisores para que vuelvan a revisar.
- Los revisores comprueban: clases iguales a `DESIGN.md`, navbar y footer idénticos a `components/`, enlaces funcionando.
- Indicar en el PR: "Asistido por IA; revisado y verificado por <nombre>."

## HTML
- Etiquetas semánticas: `header`, `nav`, `main`, `section`, `article`, `form`, `footer`.
- `<html lang="es">`, `<title>` y `<meta name="description">` en cada página (texto en la spec).
- Un solo `h1` por página. Toda imagen con `alt`.
- Indentación de 2 espacios. Atributos en minúsculas.
- Enlaces internos relativos: `href="catalog.html"`.

## Idioma y moneda
- Docs y textos del sitio en español.
- Precios en EUR: `49,90 €` (coma decimal, símbolo al final).
