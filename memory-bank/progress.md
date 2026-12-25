# Progress

> **Resumen:** Estado actual y próximos pasos. Entradas cortas y fechadas.
> **Última actualización:** 2026-12-25

## Estado actual
- Repo del equipo: `4GeeksAcademy/Professional-ColabProject-4Geek` (plantilla `html-hello`).
- Contexto (memory-bank, AGENTS.md, DESIGN.md) y specs en `feature/project-context`, con PR abierto en revisión.
- `main` está protegida: PR con 2 aprobaciones, sin bypass.
- Equipo activo: Alberto, Isaac y Jesus. Andry ausente; si no vuelve, Alberto hace `checkout.html`.

## Próximos pasos
1. Isaac y Jesus: aprobar el PR de contexto (2 aprobaciones); Alberto hace merge.
2. Alberto: `feature/base-components` (navbar, footer, tarjeta) y merge en `main`.
3. Cada dev crea su rama desde `main` actualizado y construye su página según `specs/`.
4. Revisión cruzada de PR y merge final.
5. Limpieza: quitar el archivo de prueba `hola` de `main` en un PR `chore`.

## Mejoras opcionales (si hay tiempo, al final)
- Schema.org en JSON-LD: `Organization` + `WebSite` (index), `ItemList` (catalog), `Product` + `Offer` (product), `BreadcrumbList` donde haya migas. Requiere excepción explícita a la regla "sin JS" en `AGENTS.md`.
- PageSpeed Insights: medir cada página (móvil y escritorio) con URL pública y anotar la nota; objetivo ≥ 80, no bloqueante. Si no llega por el CDN de Tailwind, valorar Tailwind CLI.

## Historial
- 2026-12-25: Andry ausente; revisión entre los 3 activos y checkout de respaldo para Alberto.
- 2026-12-25: navbar y footer ampliados con las propuestas de Isaac (buscador, menú de usuario demo, categorías y legales).
- 2026-12-18: contexto y specs iniciales redactados.
