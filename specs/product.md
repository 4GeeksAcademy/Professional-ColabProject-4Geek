# Spec: `product.html` (Detalle de producto)

> **Dueño:** Dev 3 · **Rama:** `feature/product-cart` · **Depende de:** componentes base en `main`
> **Última actualización:** 2026-12-18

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
3. **Dos columnas** (`grid md:grid-cols-2 gap-10`)
   - **Izquierda:** imagen grande (`aspect-[4/5] object-cover rounded-lg`).
   - **Derecha:**
     - `h1` con el nombre.
     - Referencia en `text-sm text-stone-400`.
     - Precio en `text-2xl font-bold text-brandDark`.
     - Selector de talla (componente) con las 5 tallas.
     - Botón primario "Añadir al carrito" → `cart.html` (`<a>` con estilo de botón).
4. **Materiales y usos** (`<section>` debajo de las columnas)
   - `h2` "Materiales y usos".
   - Lista de materiales: 80 % lana merino, 20 % poliamida; forro 100 % viscosa.
   - Lista de usos y cuidados: uso diario en invierno; lavar en seco; no usar secadora.
5. **Footer** (componente).

## Edge cases
1. **Talla agotada (XL):** el radio lleva `disabled`, la caja se ve en `opacity-40 line-through` y no se puede elegir.
2. **Móvil:** las columnas se apilan con la imagen arriba y el botón "Añadir al carrito" a ancho completo.
3. **Nombre largo:** el `h1` hace salto de línea sin empujar el precio fuera de la columna.

## Criterios de aceptación
- [ ] Dos columnas en `md` y una en móvil.
- [ ] Aparecen nombre, referencia, precio, tallas y botón de compra.
- [ ] La sección de materiales y usos está debajo de las dos columnas.
- [ ] Las migas de pan funcionan.
