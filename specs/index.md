# Spec: `index.html` (Inicio)

> **Dueño:** líder · **Rama:** `feature/index` · **Depende de:** componentes base en `main`
> **Última actualización:** 2026-12-18

## Estructura (de arriba abajo)
1. **Navbar** (componente), enlace "Inicio" activo.
2. **Hero** (`<section>`)
   - Imagen de fondo o lateral: `https://placehold.co/1600x700`, `alt="Colección de invierno Atelier Sable"`.
   - `h1`: "Colección Invierno 2026".
   - Subtítulo (1 frase) en `text-slate-700`.
   - Botón primario "Ver catálogo" → `catalog.html`. Botón secundario "Más vendidos" → `#mas-vendidos`.
3. **Nuevos lanzamientos** (`<section id="nuevos">`)
   - `h2` "Nuevos lanzamientos".
   - Fila horizontal de **6 tarjetas** de producto con etiqueta "Nuevo".
4. **Más vendidos** (`<section id="mas-vendidos">`)
   - `h2` "Más vendidos".
   - Fila horizontal de **6 tarjetas**, al menos 2 con estado "Oferta".
5. **Footer** (componente).

## Comportamiento de las filas horizontales
- Escritorio: `flex gap-6 overflow-x-auto snap-x`, cada tarjeta `w-64 shrink-0 snap-start`.
- El scroll horizontal ocurre **solo dentro de la fila**, nunca en la página.

## Edge cases
1. **Móvil (375 px):** el hero apila texto sobre imagen; los botones ocupan el ancho completo (`w-full sm:w-auto`).
2. **Fila con más tarjetas que el ancho:** la última tarjeta visible se corta a la mitad para indicar que se puede desplazar.

## Criterios de aceptación
- [ ] Un solo `h1`.
- [ ] 12 tarjetas en total, todas copiadas de `components/product-card.html` y con enlace a `product.html`.
- [ ] "Ver catálogo" lleva a `catalog.html`; "Más vendidos" baja a la sección.
- [ ] Sin scroll horizontal de página a 375 px.
