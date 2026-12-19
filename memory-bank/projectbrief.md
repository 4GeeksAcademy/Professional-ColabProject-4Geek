# Project Brief

> **Resumen:** Prototipo web de 5 páginas para Atelier Sable, una marca ficticia de ropa francesa, hecho con HTML y Tailwind por un equipo de 4 personas que practica Git colaborativo.
> **Última actualización:** 2026-12-18 · **Relacionado:** [techContext](techContext.md), [progress](progress.md)

## Producto
- Tienda de ropa ficticia (nombre provisional: **Atelier Sable**). Sin backend ni pagos reales: es un prototipo visual.

## Objetivos de aprendizaje
- Estructurar una web real con HTML semántico y Tailwind CSS.
- Trabajar en equipo con Git: ramas, PR y revisiones cruzadas.
- Usar la IA como asistente con reglas comunes, sin perder coherencia visual.

## Entregables
5 páginas enlazadas entre sí: `index.html`, `catalog.html`, `product.html`, `cart.html`, `checkout.html`. Detalle en [specs/](../specs/README.md).

## Equipo y reparto
| Persona | Rol | Rama(s) | Páginas |
|---|---|---|---|
| Alberto (@alberto-reichert) | Líder | `feature/base-components`, `feature/index` | Componentes base, `index.html` |
| Isaac (@zak7705) | Dev | `feature/catalog` | `catalog.html` |
| Jesus (@jdavidquijada2006-cmd) | Dev | `feature/product-cart` | `product.html`, `cart.html` |
| Andry (@AndrySosa) | Dev | `feature/checkout` | `checkout.html` |

## Revisión cruzada (2 aprobaciones por PR)
| PR de | 1.ª revisión | 2.ª revisión |
|---|---|---|
| Isaac (catalog) | Andry | Alberto |
| Jesus (product + cart) | Isaac | Alberto |
| Andry (checkout) | Jesus | Alberto |
| Alberto (contexto, componentes base, index) | Dos devs cualesquiera; los componentes base, idealmente los 3 | — |

Alberto hace el merge final de cada PR cuando tiene las 2 aprobaciones.

## Fuera de alcance
- JavaScript, frameworks, backend, carrito funcional, filtros funcionales y pagos reales.
