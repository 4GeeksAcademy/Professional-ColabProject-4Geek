# Specs

> **Resumen:** Índice de las specs del sitio de Atelier Sable. Cada página tiene dueño, rama, head (title y description), estructura, Schema.org si aplica, edge cases y criterios de aceptación.
> **Fuente de verdad (inmutable):** [BRIEF.md](../BRIEF.md) · **Diseño:** [DESIGN.md](../DESIGN.md)
> **Última actualización:** 2026-12-25

## Mapa de páginas y enlaces

```text
index.html ──"Ver catálogo"──▶ catalog.html ──tarjeta──▶ product.html ──"Añadir al carrito"──▶ cart.html ──"Comprar"──▶ checkout.html
     └──tarjeta──▶ product.html            navbar en todas: Inicio · Catálogo · Buscador · Carrito · Mi cuenta
```

## Índice
| Spec | Dueño | Rama | Componentes que usa | Schema.org | Edge cases clave |
|---|---|---|---|---|---|
| [components.md](components.md) | Líder | `feature/base-components` | — | — | Navbar a 320 px; menú de usuario sin JS |
| [index.md](index.md) | Líder | `feature/index` | Navbar, footer, tarjeta ×12 | `Organization` + `WebSite` | Hero en móvil; filas con scroll solo interno |
| [catalog.md](catalog.md) | Dev 2 | `feature/catalog` | Navbar, footer, tarjeta ×20, tallas | `ItemList` | Filtros solo visuales; llegar desde el buscador |
| [product.md](product.md) | Dev 3 | `feature/product-cart` | Navbar, footer, tallas, cantidad | `Product` + `Offer` + `BreadcrumbList` | Talla agotada; columnas en móvil |
| [cart.md](cart.md) | Dev 3 | `feature/product-cart` | Navbar, footer, cantidad | — | Cantidades sin recálculo; carrito vacío documentado |
| [checkout.md](checkout.md) | Dev 4 | `feature/checkout` | Navbar, footer, campos | — | Validación nativa; pasos en móvil |

Nombres de cada rol: `memory-bank/projectbrief.md`.

## Requisitos para todas las páginas (de `BRIEF.md`)
- **SEO:** estructura de `DESIGN.md` §1 con `lang="es"`, `title` y `meta description` de su spec; un solo `h1`; landmarks semánticos.
- **Responsive:** probada a 375, 768 y 1280 px, sin scroll horizontal.
- **Schema.org:** el JSON-LD de su spec, copiado tal cual y validado en https://validator.schema.org/.
- **Rendimiento:** imágenes con `width`, `height` y `loading="lazy"` cuando no se ven al cargar. PageSpeed ≥ 80 se mide en la URL pública en el PR final (`perf/tailwind-build`).

## Datos compartidos entre specs
- Los 3 productos y los totales del carrito (`343,80 €`) están definidos en `cart.md` y se repiten tal cual en `checkout.md`.
- El producto de `product.md` (Abrigo largo de lana merino, `189,00 €`) es el primer artículo del carrito.
- URL pública para el JSON-LD: `https://4geeksacademy.github.io/Professional-ColabProject-4Geek/` (GitHub Pages).

## Revisión de specs antes de construir (gap analysis)
Cada dev pega este prompt en su agente antes de empezar su página:

```text
Actúa como el desarrollador que implementará <PÁGINA>. Lee BRIEF.md, AGENTS.md, DESIGN.md,
specs/components.md y specs/<pagina>.md. No implementes nada.
1. Lista los requisitos de BRIEF.md que la spec NO cubre.
2. Lista las preguntas, ambigüedades y contradicciones que te impedirían construir
   la página sin consultarme.
Para cada punto, propone una solución. Nunca propongas cambiar BRIEF.md.
```

Las respuestas se comentan en el PR; si cambian algo, actualiza la spec el líder.

## Verificación rápida (desde la raíz del repo)
```bash
grep -L 'lang="es"' *.html                  # no debe listar nada
grep -L 'name="description"' *.html         # no debe listar nada
grep -L "cdn.tailwindcss.com" *.html        # no debe listar nada (hasta el PR final)
grep -c "<h1" *.html                        # 1 en cada página
grep -c "<script" *.html                    # 2 (CDN + config); 3 en index, catalog y product (+ JSON-LD)
grep -L "application/ld+json" index.html catalog.html product.html   # no debe listar nada
grep -n "<img" *.html | grep -v 'width='    # no debe listar nada
```
