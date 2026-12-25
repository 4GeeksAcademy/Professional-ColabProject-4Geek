# Spec: `catalog.html` (Catálogo)

> **Dueño:** Dev 2 · **Rama:** `feature/catalog` · **Depende de:** componentes base en `main`
> **Última actualización:** 2026-12-25

## Estructura
1. **Navbar** (componente), enlace "Catálogo" activo.
2. **Encabezado:** `h1` "Catálogo" + texto "20 productos" en `text-slate-700`.
3. **Barra de filtros** (`<form>` sin `action`, solo visual)
   - **Categoría:** `<select>` con opciones Todas, Abrigos, Camisas, Pantalones, Vestidos, Accesorios.
   - **Talla:** selectores de talla (componente) XS, S, M, L, XL, de tipo radio con el mismo `name`.
   - Botón secundario "Limpiar filtros" (`type="reset"`).
4. **Cuadrícula** de **20 tarjetas**: `grid gap-6 grid-cols-1 sm:grid-cols-2 lg:grid-cols-4` (5 filas de 4 en escritorio).
   - Al menos 4 tarjetas en estado "Oferta" y 2 en estado "Nuevo".
   - Nombres variados que cubran las 5 categorías.
5. **Footer** (componente).

## Edge cases
1. **Filtros sin JS:** elegir una categoría o talla no cambia la cuadrícula. Se acepta así (ver `decisions.md`); debajo de la barra va una nota `text-sm text-stone-400`: "Filtros de demostración".
2. **Móvil:** la barra de filtros pasa a una columna; las tallas hacen salto de línea (`flex-wrap`) sin desbordarse.
3. **"Limpiar filtros"** devuelve el `<select>` a "Todas" y desmarca la talla (comportamiento nativo de `reset`).
4. **Llegar desde el buscador** (`catalog.html?q=abrigo`): la página se ve igual que sin búsqueda; la cuadrícula no se filtra (sin JS).

## Criterios de aceptación
- [ ] Exactamente 20 tarjetas, 4 columnas en `lg`.
- [ ] Todas las tarjetas son copias de `components/product-card.html` y enlazan a `product.html`.
- [ ] Cada control de filtro tiene su `<label>`.
- [ ] Sin scroll horizontal a 375 px.
