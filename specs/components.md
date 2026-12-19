# Componentes compartidos

> **Resumen:** Spec de los 3 componentes que se diseñan en equipo y se copian idénticos a todas las páginas, más los elementos reutilizables menores. Sin JS: el "contenido variable" de cada componente se llama *slot*.
> **Última actualización:** 2026-12-18 · **Relacionado:** [DESIGN.md](../DESIGN.md), [README](README.md)
> **Dueño:** líder · **Rama:** `feature/base-components` · **Archivo de referencia:** `components/<nombre>.html`

---

## 1. Navbar (`components/navbar.html`)

**Estructura:** `<header>` > `<nav>` dentro de `max-w-7xl mx-auto px-4`, fondo `bg-white`, borde inferior `border-b border-stone-200`.

| Slot | Tipo | Requerido | Contenido |
|---|---|---|---|
| Logo | texto en `<a href="index.html">` | sí | "Atelier Sable", `text-brandDark font-bold text-xl` |
| Enlaces | `<a>` | sí | Inicio → `index.html`, Catálogo → `catalog.html` |
| Carrito | `<a href="cart.html">` | sí | Texto "Carrito" + insignia `bg-brandAccent text-white` con el número `3` |
| Menú móvil | `<details>` / `<summary>` | sí | Por debajo de `md`, los enlaces se muestran dentro de un `<details>` con `<summary>` "Menú" |

**Variantes de estado**
| Estado | Se ve |
|---|---|
| Escritorio (`md` o más) | Logo a la izquierda, enlaces y carrito a la derecha en una fila |
| Móvil (menos de `md`) | Logo y `<summary>` "Menú"; al abrirlo, enlaces en columna |
| Página actual | Su enlace con `text-brandAccent font-semibold` y `aria-current="page"` (única diferencia permitida entre páginas) |

**Edge cases**
- A 320 px de ancho el logo y "Menú" caben en una fila sin cortarse.
- La insignia del carrito no tapa el texto "Carrito" en ningún ancho.

---

## 2. Footer (`components/footer.html`)

**Estructura:** `<footer>` con `bg-brandDark text-white`, 3 columnas en `md` y 1 en móvil.

| Slot | Tipo | Requerido | Contenido |
|---|---|---|---|
| Marca | texto | sí | "Atelier Sable" + una frase: "Ropa francesa hecha para durar." |
| Navegación | lista de `<a>` | sí | Inicio, Catálogo, Carrito (mismas rutas que el navbar) |
| Contacto | texto | sí | Correo `contacto@ateliersable.example` y "París, Francia" |
| Legal | texto | sí | "© 2026 Atelier Sable. Proyecto educativo." en `text-sm text-stone-300` |

**Edge cases**
- En móvil, las columnas se apilan sin márgenes laterales desiguales.
- El correo largo hace salto de línea (`break-all`) y no genera scroll horizontal.

---

## 3. Tarjeta de producto (`components/product-card.html`)

**Estructura:** `<article>` con `bg-white rounded-lg shadow-sm hover:shadow-md transition p-4`, todo envuelto en `<a href="product.html">`.

| Slot | Tipo | Requerido | Contenido / regla |
|---|---|---|---|
| Imagen | `<img>` | sí | `https://placehold.co/400x500`, `alt` = nombre del producto, `w-full aspect-[4/5] object-cover rounded-md` |
| Etiqueta | `<span>` | no | "Oferta" o "Nuevo" con la clase de etiqueta de `DESIGN.md` |
| Nombre | `<h3>` | sí | `text-brandDark font-semibold`, máximo 2 líneas (`line-clamp-2`) |
| Precio | `<p>` | sí | `49,90 €`, `text-slate-700` |
| Precio anterior | `<p>` con `<s>` | solo si hay oferta | Tachado en `text-stone-400`, precio actual en `text-brandAccent` |

**Variantes de estado**
| Estado | Se ve |
|---|---|
| Normal | Imagen, nombre y precio |
| Oferta | Etiqueta "Oferta", precio anterior tachado y precio actual en `brandAccent` |
| Nuevo | Etiqueta "Nuevo" |

**Edge cases**
- Un nombre largo ("Abrigo largo de lana merino con cinturón") se corta a 2 líneas y todas las tarjetas de una fila mantienen la misma altura.
- Si la imagen no carga, el `alt` se lee y la tarjeta conserva su proporción 4:5.

---

## 4. Elementos reutilizables menores
| Elemento | Clases | Dónde |
|---|---|---|
| Botón primario | ver `DESIGN.md` §3 | Hero, producto, carrito, checkout |
| Botón secundario | ver `DESIGN.md` §3 | Hero, carrito ("Seguir comprando") |
| Selector de talla | `<label>` con `<input type="radio" class="sr-only peer">` y caja `border border-stone-200 px-3 py-2 rounded-md peer-checked:bg-brandDark peer-checked:text-white` | Catálogo, producto |
| Campo de formulario | ver `DESIGN.md` §3 | Checkout |

Los selectores de talla con `peer-checked` funcionan con CSS, sin JS.

## Criterios de aceptación
- [ ] Los 3 archivos existen en `components/` y el equipo los aprobó en el PR de `feature/base-components`.
- [ ] Las 5 páginas tienen navbar y footer idénticos a `components/`, salvo el `aria-current` del navbar.
- [ ] No hay ninguna clase de color fuera de los tokens de `DESIGN.md`.
