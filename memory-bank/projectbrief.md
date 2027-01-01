# Project Brief

> **Resumen:** Prototipo web de 5 páginas para Atelier Sable, una marca ficticia de ropa francesa, hecho con HTML y Tailwind por un equipo de 4 personas que practica Git colaborativo.
> **Última actualización:** 2026-12-25 · **Relacionado:** [techContext](techContext.md), [progress](progress.md)

## Producto
- Tienda de ropa ficticia (nombre provisional: **Atelier Sable**). Sin backend ni pagos reales: es un prototipo visual.

## Requisitos del cliente (de `BRIEF.md`)
- SEO sólido: estructura semántica, contenido indexable, buenas prácticas.
- Diseño moderno y consistente.
- Totalmente responsive: móvil, tablet y escritorio.

## Objetivos de aprendizaje
- Estructurar una web real con HTML semántico y Tailwind CSS.
- Trabajar en equipo con Git: ramas, PR y revisiones cruzadas.
- Usar la IA como asistente con reglas comunes, sin perder coherencia visual.

## Entregables
- 5 páginas enlazadas entre sí: `index.html`, `catalog.html`, `product.html`, `cart.html`, `checkout.html`. Detalle en [specs/](../specs/README.md).
- Estilos compartidos: `css/styles.css` (Tailwind compilado).
- Datos estructurados Schema.org en index, catalog y product.
- URL pública (GitHub Pages) con PageSpeed Insights ≥ 80 (ideal ≥ 90) y captura `pagespeed-result.png` en el repo.

## Criterios de evaluación
HTML semántico · Tailwind (responsive, sin otros frameworks) · layout y componentes reutilizados · responsive sin scroll horizontal · Schema.org · flujo Git (ramas, PR, commits) · PageSpeed ≥ 80. Detalle en [BRIEF.md](../BRIEF.md).

## Equipo y reparto
| Persona | Rol | Rama(s) | Páginas |
|---|---|---|---|
| Alberto (@alberto-reichert) | Líder | `feature/base-components`, `feature/index`, `feature/checkout` | Componentes base, `index.html`, `checkout.html` |
| Isaac (@zak7705) | Dev | `feature/catalog` | `catalog.html` |
| Jesus (@jdavidquijada2006-cmd) | Dev | `feature/product-cart` | `product.html`, `cart.html` |
| Andry (@AndrySosa) | Dev (ausente) | — | Sin asignación; `checkout.html` pasó a Alberto |

## Revisión cruzada (1 aprobación por PR)
Cada PR necesita la aprobación de **al menos 1** de las otras personas activas. Se pide revisión a las dos y vale la primera aprobación.

| PR de | Revisa (al menos 1) |
|---|---|
| Alberto | Isaac o Jesus |
| Isaac | Alberto o Jesus |
| Jesus | Alberto o Isaac |

Los componentes base (PR #3) conviene que los revisen los dos, porque todas las páginas los copian. Alberto hace el merge de cada PR cuando tiene la aprobación.

## Fuera de alcance
- JavaScript, frameworks, backend, carrito funcional, filtros funcionales y pagos reales.
