# Spec: `index.html` (Inicio)

> **Dueño:** líder · **Rama:** `feature/index` · **Depende de:** componentes base en `main`
> **Última actualización:** 2026-12-25

## Head
- `<title>`: `Atelier Sable | Moda francesa`
- `<meta name="description">`: "Atelier Sable, moda francesa hecha para durar. Descubre los nuevos lanzamientos y los más vendidos de la colección de invierno."

## Estructura (de arriba abajo)
1. **Navbar** (componente), enlace "Inicio" activo.
2. **Hero** (`<section>`)
   - Imagen de fondo o lateral: `https://placehold.co/1600x700`, `alt="Colección de invierno Atelier Sable"`, `width="1600" height="700"`, **sin** `loading="lazy"` (se ve al cargar).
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
- `flex gap-6 overflow-x-auto snap-x`, cada tarjeta `w-64 shrink-0 snap-start`.
- El scroll horizontal ocurre **solo dentro de la fila**, nunca en la página.

## Schema.org (copiar en el `<head>`)
```html
<script type="application/ld+json">
[
  {
    "@context": "https://schema.org",
    "@type": "Organization",
    "name": "Atelier Sable",
    "url": "https://4geeksacademy.github.io/Professional-ColabProject-4Geek/",
    "email": "contacto@ateliersable.example",
    "address": { "@type": "PostalAddress", "addressLocality": "París", "addressCountry": "FR" }
  },
  {
    "@context": "https://schema.org",
    "@type": "WebSite",
    "name": "Atelier Sable",
    "url": "https://4geeksacademy.github.io/Professional-ColabProject-4Geek/",
    "potentialAction": {
      "@type": "SearchAction",
      "target": "https://4geeksacademy.github.io/Professional-ColabProject-4Geek/catalog.html?q={search_term_string}",
      "query-input": "required name=search_term_string"
    }
  }
]
</script>
```

## Edge cases
1. **Móvil (375 px):** el hero apila texto sobre imagen; los botones ocupan el ancho completo (`w-full sm:w-auto`).
2. **Tablet (768 px):** el hero muestra texto e imagen lado a lado o apilados sin cortar el `h1`; las filas muestran unas 2,5 tarjetas.
3. **Fila con más tarjetas que el ancho:** la última tarjeta visible se corta a la mitad para indicar que se puede desplazar.

## Criterios de aceptación
- [ ] Un solo `h1`; `title` y `meta description` de esta spec.
- [ ] 12 tarjetas en total, todas copiadas de `components/product-card.html` y con enlace a `product.html`.
- [ ] "Ver catálogo" lleva a `catalog.html`; "Más vendidos" baja a la sección.
- [ ] JSON-LD válido en https://validator.schema.org/ (Organization y WebSite, sin errores).
- [ ] Sin scroll horizontal de página a 375 px; probado a 768 y 1280 px.
