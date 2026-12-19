# Specs

> **Resumen:** Índice de las specs del sitio de Atelier Sable. Cada página tiene dueño, rama, estructura, al menos 2 edge cases y criterios de aceptación.
> **Fuente de verdad (inmutable):** [enunciado 09-git-collaborative.md](https://github.com/rosinni/AI-engineer/blob/main/possible-project-solutions/09-git-collaborative.md) · **Diseño:** [DESIGN.md](../DESIGN.md)
> **Última actualización:** 2026-12-18

## Mapa de páginas y enlaces

```text
index.html ──"Ver catálogo"──▶ catalog.html ──tarjeta──▶ product.html ──"Añadir al carrito"──▶ cart.html ──"Finalizar compra"──▶ checkout.html
     └──tarjeta──▶ product.html            navbar en todas: Inicio · Catálogo · Carrito
```

## Índice
| Spec | Dueño | Rama | Componentes que usa | Edge cases clave |
|---|---|---|---|---|
| [components.md](components.md) | Líder | `feature/base-components` | — | Nombre largo en la tarjeta; navbar a 320 px |
| [index.md](index.md) | Líder | `feature/index` | Navbar, footer, tarjeta ×12 | Hero en móvil; filas con scroll solo interno |
| [catalog.md](catalog.md) | Dev 2 | `feature/catalog` | Navbar, footer, tarjeta ×20, tallas | Filtros solo visuales; barra en móvil |
| [product.md](product.md) | Dev 3 | `feature/product-cart` | Navbar, footer, tallas | Talla agotada; columnas en móvil |
| [cart.md](cart.md) | Dev 3 | `feature/product-cart` | Navbar, footer | Cantidades sin recálculo; carrito vacío documentado |
| [checkout.md](checkout.md) | Dev 4 | `feature/checkout` | Navbar, footer, campos | Validación nativa; pasos en móvil |

## Datos compartidos entre specs
- Los 3 productos y los totales del carrito (`343,80 €`) están definidos en `cart.md` y se repiten tal cual en `checkout.md`.
- El producto de `product.md` (Abrigo largo de lana merino, `189,00 €`) es el primer artículo del carrito.

## Revisión de specs antes de construir (gap analysis)
Cada dev pega este prompt en su agente antes de empezar su página:

```text
Actúa como el desarrollador que implementará <PÁGINA>. Lee AGENTS.md, DESIGN.md,
specs/components.md y specs/<pagina>.md. No implementes nada.
1. Lista los requisitos del enunciado (fuente de verdad) que la spec NO cubre.
2. Lista las preguntas, ambigüedades y contradicciones que te impedirían construir
   la página sin consultarme.
Para cada punto, propone una solución. Nunca propongas cambiar el enunciado.
```

Las respuestas se comentan en el PR de specs; si cambian algo, actualiza la spec el líder.

## Verificación rápida (desde la raíz del repo)
```bash
grep -L "cdn.tailwindcss.com" *.html        # no debe listar nada
grep -L "brandAccent" *.html                # no debe listar nada
grep -c "<script" *.html                    # 2 en cada página (CDN + config), nada más
grep -c "<h1" *.html                        # 1 en cada página
```
