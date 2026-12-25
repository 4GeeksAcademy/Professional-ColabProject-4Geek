# Spec: `cart.html` (Carrito)

> **Dueño:** Dev 3 · **Rama:** `feature/product-cart` · **Depende de:** componentes base en `main`
> **Última actualización:** 2026-12-25

## Head
- `<title>`: `Tu carrito | Atelier Sable`
- `<meta name="description">`: "Revisa los productos de tu carrito en Atelier Sable: precios, cantidades, impuestos y total antes de comprar."

## Datos de ejemplo (fijos, ya calculados)
| Producto | Talla | Precio unitario | Cantidad | Importe |
|---|---|---|---|---|
| Abrigo largo de lana merino | M | 189,00 € | 1 | 189,00 € |
| Camisa de lino blanca | S | 59,90 € | 2 | 119,80 € |
| Pañuelo de seda estampado | Única | 35,00 € | 1 | 35,00 € |

**Resumen:** subtotal `343,80 €` · impuestos: IVA (20 %, incluido en el precio) `57,30 €` · envío `Gratis` · **total `343,80 €`**.

Los precios incluyen IVA, como es habitual en Francia. El IVA incluido se calcula como 343,80 − 343,80 / 1,2 = 57,30 €.

## Estructura
1. **Navbar** (componente), enlace "Carrito" activo.
2. `h1` "Tu carrito" + "3 productos". Es una página completa, no un panel lateral.
3. **Dos columnas** en `lg` (`grid lg:grid-cols-3 gap-8`)
   - **Lista** (`lg:col-span-2`): una fila por producto con miniatura (`https://placehold.co/120x150`, `width="120" height="150"`), nombre, talla, precio unitario, cantidad (selector de cantidad del componente, con su valor de la tabla), total por producto y un enlace "Eliminar" (sin acción).
   - **Caja de totales** (`bg-white rounded-lg shadow-sm p-6`, `lg:sticky lg:top-6`): subtotal, impuestos (IVA incluido), envío, total en negrita, botón primario **"Comprar"** → `checkout.html`, botón secundario "Seguir comprando" → `catalog.html`.
4. **Footer** (componente).

## Edge cases
1. **Cantidades sin JS:** cambiar la cantidad no recalcula importes ni totales. Se acepta; los valores mostrados son los de la tabla de arriba.
2. **Carrito vacío:** no se construye como página aparte. Se deja en la página un bloque comentado `<!-- Estado vacío: "Tu carrito está vacío" + botón "Ir al catálogo" -->` para documentarlo.
3. **Móvil y tablet:** cada producto se muestra como tarjeta apilada (miniatura a la izquierda y datos a la derecha), y la caja de resumen queda debajo de la lista; a partir de `lg`, al lado.

## Criterios de aceptación
- [ ] 3 productos con miniatura, precio unitario, cantidad y total por producto.
- [ ] Los totales coinciden exactamente con la tabla de esta spec.
- [ ] Resumen con subtotal, impuestos y total; "Comprar" lleva a `checkout.html`.
- [ ] Todos los precios usan el formato `0,00 €`.
- [ ] `title` y `meta description` de esta spec; probado a 375, 768 y 1280 px.
