# Spec: `product.html` (Detalle de producto)

> **Dueño:** Dev 3 · **Rama:** `feature/product-cart` · **Depende de:** componentes base en `main`
> **Última actualización:** 2026-12-25

## Head
- `<title>`: `Abrigo largo de lana merino | Atelier Sable`
- `<meta name="description">`: "Abrigo largo de lana merino de Atelier Sable: corte clásico, forro de viscosa y tallas de la XS a la XL. 189,00 €."

## Producto de ejemplo
| Campo | Valor |
|---|---|
| Nombre | Abrigo largo de lana merino |
| Referencia | `REF: AS-2026-014` |
| Precio | `189,00 €` |
| Tallas | XS, S, M, L, XL (XL agotada) |
| Imagen | `https://placehold.co/800x1000` |

## Estructura
1. **Navbar** (componente), ningún enlace activo.
2. **Migas de pan:** Inicio / Catálogo / Abrigo largo de lana merino (enlaces a `index.html` y `catalog.html`).
3. **Dos columnas** (`grid md:grid-cols-2 gap-10`); la imagen ocupa más o menos la mitad del ancho
   - **Izquierda:** imagen grande (`width="800" height="1000"`, `aspect-[4/5] object-cover rounded-lg`, sin `loading="lazy"`).
   - **Derecha:**
     - `h1` con el nombre.
     - Referencia en `text-sm text-stone-400`.
     - Precio en `text-2xl font-bold text-brandDark`.
     - Selector de talla (componente) con las 5 tallas.
     - **Selector de cantidad** (componente): `<label for="cantidad">Cantidad</label>` + `<input id="cantidad" type="number" min="1" max="10" value="1">`.
     - Botón primario "Añadir al carrito" → `cart.html` (`<a>` con estilo de botón).
4. **Materiales y usos** (`<section>` debajo de las columnas)
   - `h2` "Materiales y usos".
   - Lista de materiales: 80 % lana merino, 20 % poliamida; forro 100 % viscosa.
   - Lista de usos y cuidados: uso diario en invierno, oficina y eventos de día; lavar en seco; no usar secadora.
5. **Footer** (componente).

## Schema.org (copiar en el `<head>`)
```html
<script type="application/ld+json">
[
  {
    "@context": "https://schema.org",
    "@type": "Product",
    "name": "Abrigo largo de lana merino",
    "sku": "AS-2026-014",
    "image": "https://placehold.co/800x1000",
    "description": "Abrigo largo de lana merino con forro de viscosa.",
    "material": "80 % lana merino, 20 % poliamida",
    "brand": { "@type": "Brand", "name": "Atelier Sable" },
    "offers": {
      "@type": "Offer",
      "price": "189.00",
      "priceCurrency": "EUR",
      "availability": "https://schema.org/InStock",
      "url": "https://4geeksacademy.github.io/Professional-ColabProject-4Geek/product.html"
    }
  },
  {
    "@context": "https://schema.org",
    "@type": "BreadcrumbList",
    "itemListElement": [
      { "@type": "ListItem", "position": 1, "name": "Inicio", "item": "https://4geeksacademy.github.io/Professional-ColabProject-4Geek/index.html" },
      { "@type": "ListItem", "position": 2, "name": "Catálogo", "item": "https://4geeksacademy.github.io/Professional-ColabProject-4Geek/catalog.html" },
      { "@type": "ListItem", "position": 3, "name": "Abrigo largo de lana merino" }
    ]
  }
]
</script>
```

## Edge cases
1. **Talla agotada (XL):** el radio lleva `disabled`, la caja se ve en `opacity-40 line-through` y no se puede elegir.
2. **Móvil:** las columnas se apilan con la imagen arriba y el botón "Añadir al carrito" a ancho completo. **Tablet:** dos columnas.
3. **Nombre largo:** el `h1` hace salto de línea sin empujar el precio fuera de la columna.
4. **Cantidad:** sin JS, la cantidad elegida no pasa al carrito; el carrito muestra sus datos fijos.

## Criterios de aceptación
- [ ] Dos columnas desde `md` y una en móvil; la imagen ocupa más o menos la mitad.
- [ ] Aparecen nombre, referencia, talla, precio, selector de cantidad y botón "Añadir al carrito".
- [ ] La sección de materiales y usos está debajo de las dos columnas.
- [ ] Las migas de pan funcionan.
- [ ] JSON-LD válido en https://validator.schema.org/ (Product y BreadcrumbList, sin errores).
