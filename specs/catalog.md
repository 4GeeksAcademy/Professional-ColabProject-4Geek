# Spec: `catalog.html` (Catálogo)

> **Dueño:** Dev 2 · **Rama:** `feature/catalog` · **Depende de:** componentes base en `main`
> **Última actualización:** 2026-12-25

## Head
- `<title>`: `Catálogo | Atelier Sable`
- `<meta name="description">`: "Explora el catálogo de Atelier Sable: calzado, camisas, pantalones, accesorios y abrigos, con filtros por categoría y talla."

## Estructura
1. **Navbar** (componente), enlace "Catálogo" activo.
2. **Encabezado:** `h1` "Catálogo" + texto "20 productos" en `text-slate-700`.
3. **Barra de filtros** (`<form>` sin `action`, solo visual), antes de la lista
   - **Categoría:** `<select>` con opciones Todas, Calzado, Camisas, Pantalones, Accesorios, Abrigos.
   - **Talla:** selectores de talla (componente) XS, S, M, L, XL, de tipo radio con el mismo `name`.
   - Botón secundario "Limpiar filtros" (`type="reset"`).
4. **Cuadrícula** de **20 tarjetas**: `grid gap-6 grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4` (5 filas de 4 en escritorio).
   - Al menos 4 tarjetas en estado "Oferta" y 2 en estado "Nuevo".
   - Nombres variados que cubran las 5 categorías.
5. **Footer** (componente).

## Schema.org (copiar en el `<head>`)
Un `ListItem` por tarjeta, en el mismo orden que la cuadrícula (20 en total). Los 2 primeros como ejemplo; `name` = el nombre de cada tarjeta:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "ItemList",
  "name": "Catálogo Atelier Sable",
  "numberOfItems": 20,
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "<nombre de la tarjeta 1>", "url": "https://4geeksacademy.github.io/Professional-ColabProject-4Geek/product.html" },
    { "@type": "ListItem", "position": 2, "name": "<nombre de la tarjeta 2>", "url": "https://4geeksacademy.github.io/Professional-ColabProject-4Geek/product.html" }
  ]
}
</script>
```

## Edge cases
1. **Filtros sin JS:** elegir una categoría o talla no cambia la cuadrícula. Se acepta así (ver `decisions.md`); debajo de la barra va una nota `text-sm text-stone-400`: "Filtros de demostración".
2. **Móvil:** la barra de filtros pasa a una columna; las tallas hacen salto de línea (`flex-wrap`) sin desbordarse. **Tablet:** cuadrícula de 3 columnas.
3. **"Limpiar filtros"** devuelve el `<select>` a "Todas" y desmarca la talla (comportamiento nativo de `reset`).
4. **Llegar desde el buscador** (`catalog.html?q=abrigo`): la página se ve igual que sin búsqueda; la cuadrícula no se filtra (sin JS).

## Criterios de aceptación
- [ ] Exactamente 20 tarjetas, 4 columnas en `lg`, 3 en `md`.
- [ ] Todas las tarjetas son copias de `components/product-card.html` y enlazan a `product.html`.
- [ ] Cada control de filtro tiene su `<label>`.
- [ ] JSON-LD `ItemList` con 20 elementos, válido en https://validator.schema.org/ y sin marcadores `<...>`.
- [ ] Sin scroll horizontal a 375 px; probado a 768 y 1280 px.
