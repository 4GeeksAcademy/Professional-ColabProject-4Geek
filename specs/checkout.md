# Spec: `checkout.html` (Pago)

> **Dueño:** líder (reasignado desde Dev 4) · **Rama:** `feature/checkout` · **Depende de:** componentes base en `main`
> **Última actualización:** 2026-12-25

## Head
- `<title>`: `Finalizar compra | Atelier Sable`
- `<meta name="description">`: "Finaliza tu compra en Atelier Sable en 3 pasos: datos personales, dirección de envío y pago con tarjeta."

## Estructura
1. **Navbar** (componente), ningún enlace activo.
2. `h1` "Finalizar compra".
3. **Indicador de pasos:** 3 círculos numerados unidos por una línea (1 Datos personales · 2 Envío · 3 Pago). Cada círculo es un enlace a su sección (`#paso-1`, `#paso-2`, `#paso-3`).
4. **Dos columnas** en `lg`: formulario (`lg:col-span-2`) y resumen del pedido.
5. **Formulario** (`<form action="#">`), un solo formulario con 3 `<fieldset>` visibles en orden:

   **Paso 1 · Datos personales** (`<fieldset id="paso-1">`, `<legend>`)
   | Campo | Input | Validación nativa |
   |---|---|---|
   | Nombre | `text` | `required`, `autocomplete="given-name"` |
   | Apellidos | `text` | `required`, `autocomplete="family-name"` |
   | Correo | `email` | `required`, `autocomplete="email"` |
   | Teléfono | `tel` | `required`, `pattern="\+?(?:[0-9] ?){8,14}[0-9]"` (9-15 dígitos, `+` opcional al inicio), `autocomplete="tel"` |

   **Paso 2 · Dirección de envío** (`<fieldset id="paso-2">`)
   | Campo | Input | Validación nativa |
   |---|---|---|
   | Dirección | `text` | `required`, `autocomplete="street-address"` |
   | Ciudad | `text` | `required`, `autocomplete="address-level2"` |
   | Código postal | `text` | `required`, `pattern="[0-9]{5}"`, `inputmode="numeric"`, `autocomplete="postal-code"` |
   | País | `<select>` | Francia (preseleccionado), España, Bélgica, México; `autocomplete="country-name"` |

   **Paso 3 · Pago con tarjeta** (`<fieldset id="paso-3">`)
   | Campo | Input | Validación nativa |
   |---|---|---|
   | Titular | `text` | `required`, `autocomplete="cc-name"` |
   | Número de tarjeta | `text` | `required`, `inputmode="numeric"`, `pattern="(?:[0-9] ?){12,18}[0-9]"` (13-19 dígitos, espacios simples opcionales), `autocomplete="cc-number"` |
   | Caducidad | `text` | `required`, `placeholder="MM/AA"`, `pattern="(0[1-9]|1[0-2])/[0-9]{2}"`, `autocomplete="cc-exp"` |
   | CVC | `text` | `required`, `inputmode="numeric"`, `pattern="[0-9]{3,4}"`, `autocomplete="cc-csc"` |

   Debajo, una nota en `text-sm text-stone-500`: "Prototipo educativo: no introduzcas datos reales." Al final, botón primario "Pagar 343,80 €" (`type="submit"`).

6. **Resumen del pedido:** los 3 productos del carrito (nombre, cantidad e importe) y los mismos totales que `cart.md`, más un enlace "Editar carrito" → `cart.html`.
7. **Footer** (componente).

## Edge cases
1. **Campo vacío o con formato incorrecto:** el navegador bloquea el envío y muestra su mensaje nativo. Además, el campo lleva `[&:user-invalid]:border-red-500` (token de error de `DESIGN.md`), así que se marca en rojo solo después de que el usuario lo toca, no al cargar la página.
2. **Envío correcto:** `action="#"` recarga la página. No hay página de confirmación; queda fuera de alcance. Los campos del formulario de pago **no llevan `name`**, para que los datos (tarjeta, CVC) nunca se añadan a la URL.
3. **Móvil:** el indicador de pasos muestra solo los números (las etiquetas se ocultan con `hidden sm:inline`). **Móvil y tablet:** el resumen del pedido pasa debajo del formulario; a partir de `lg`, al lado.

## Criterios de aceptación
- [ ] 3 pasos claramente numerados, en orden: datos personales, envío, pago.
- [ ] Cada input tiene su `<label for>` y el tipo y la validación de las tablas.
- [ ] Los totales coinciden con `cart.md`.
- [ ] Sin JavaScript.
- [ ] `title` y `meta description` de esta spec; probado a 375, 768 y 1280 px.
