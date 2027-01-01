# Progress

> **Resumen:** Estado actual y próximos pasos. Entradas cortas y fechadas.
> **Última actualización:** 2027-01-01

## Estado actual
- Repo del equipo: `4GeeksAcademy/Professional-ColabProject-4Geek` (plantilla `html-hello`).
- Contexto, `BRIEF.md` y specs fusionados en `main` (PR #2, 2026-12-31).
- `main` está protegida: PR con 1 aprobación, sin bypass.
- Equipo activo: Alberto, Isaac y Jesus. Andry ausente; `checkout.html` pasó a Alberto.

## Próximos pasos
1. Alberto: `feature/base-components` (navbar, footer, tarjeta, `components/preview.html`) y merge en `main`. Bloquea a todos.
2. Cada dev actualiza o crea su rama desde `main` (Isaac ya tiene `feature/catalog`: `git pull origin main`) y construye su página según `specs/` (incluido su Schema.org).
3. Alberto: `feature/checkout` y `feature/index`.
4. Revisión cruzada de PR y merge.
5. Alberto: activar GitHub Pages desde `main`.
6. Alberto: PR `perf/tailwind-build` (CSS compilado), medir PageSpeed en las 5 páginas y subir `pagespeed-result.png`.
7. Limpieza: quitar el archivo de prueba `hola` de `main` en un PR `chore`.

## Historial
- 2027-01-01: checkout.html implementado en `feature/checkout`; formulario de 3 pasos, resumen del carrito y autocomplete documentados en la spec.
- 2027-01-01: ajustes de Isaac en PR #3 (tarjeta clicable completa, nombre accesible del menú de usuario, contraste del placeholder).
- 2027-01-01: la protección de `main` pasa a 1 aprobación; PR #3 (componentes base) abierto.
- 2027-01-01: PR #2 de contexto fusionado; `checkout.html` reasignado a Alberto.
- 2026-12-25: README oficial guardado como `BRIEF.md`; specs alineadas (categorías, legales, cantidad, Schema.org, PageSpeed, SEO, tablet).
- 2026-12-25: Andry ausente; revisión entre los 3 activos y checkout de respaldo para Alberto.
- 2026-12-25: navbar y footer ampliados con las propuestas de Isaac (buscador, menú de usuario demo, categorías y legales).
- 2026-12-18: contexto y specs iniciales redactados.
