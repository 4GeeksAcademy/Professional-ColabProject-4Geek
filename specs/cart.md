# Spec: `cart.html` (Carrito)

> **Dueño:** Dev 3 · **Rama:** `feature/product-cart` · **Depende de:** componentes base en `main`
> **Última actualización:** 2026-12-18

## Datos de ejemplo (fijos, ya calculados)
| Producto | Talla | Precio unitario | Cantidad | Importe |
|---|---|---|---|---|
| Abrigo largo de lana merino | M | 189,00 € | 1 | 189,00 € |
| Camisa de lino blanca | S | 59,90 € | 2 | 119,80 € |
| Pañuelo de seda estampado | Única | 35,00 € | 1 | 35,00 € |

**Totales:** subtotal `343,80 €` · IVA (20 %, incluido en el precio) `57,30 €` · envío `Gratis` · **total `343,80 €`**.

Los precios incluyen IVA, como es habitual en Francia. El IVA incluido se calcula como 343,80 − 343,80 / 1,2 = 57,30 €.

## Estructura
1. **Navbar** (componente), enlace "Carrito" activo.
2. `h1` "Tu carrito" + "3 productos".
3. **Dos columnas** en `lg` (`grid lg:grid-cols-3 gap-8`)
   - **Lista** (`lg:col-span-2`): una fila por producto con miniatura (`https://placehold.co/120x150`), nombre, talla, precio unitario, cantidad (`<input type="number" min="1" max="10">`), importe y un enlace "Eliminar" (sin acción).
   - **Caja de totales** (`bg-white rounded-lg shadow-sm p-6`, `lg:sticky lg:top-6`): subtotal, IVA incluido, envío, total en negrita, botón primario "Finalizar compra" → `checkout.html`, botón secundario "Seguir comprando" → `catalog.html`.
4. **Footer** (componente).

## Edge cases
1. **Cantidades sin JS:** cambiar la cantidad no recalcula importes ni totales. Se acepta; los valores mostrados son los de la tabla de arriba.
2. **Carrito vacío:** no se construye como página aparte. Se deja en la página un bloque comentado `<!-- Estado vacío: "Tu carrito está vacío" + botón "Ir al catálogo" -->` para documentarlo.
3. **Móvil:** cada producto se muestra como tarjeta apilada (miniatura a la izquierda y datos a la derecha), y la caja de totales queda debajo de la lista.

## Criterios de aceptación
- [ ] 3 productos con miniatura, precio y cantidad.
- [ ] Los totales coinciden exactamente con la tabla de esta spec.
- [ ] "Finalizar compra" lleva a `checkout.html`.
- [ ] Todos los precios usan el formato `0,00 €`.
