# Componentes compartidos

> **Resumen:** Spec de los 3 componentes que se diseñan en equipo y se copian idénticos a todas las páginas, más los elementos reutilizables menores. Sin JS: el "contenido variable" de cada componente se llama *slot*.
> **Última actualización:** 2026-12-25 · **Relacionado:** [DESIGN.md](../DESIGN.md), [README](README.md), [BRIEF.md](../BRIEF.md)
> **Dueño:** líder · **Rama:** `feature/base-components` · **Archivo de referencia:** `components/<nombre>.html`

---

## 1. Navbar (`components/navbar.html`)

**Estructura:** `<header>` > `<nav>` dentro de `max-w-7xl mx-auto px-4`, fondo `bg-white`, borde inferior `border-b border-stone-200`.

| Slot | Tipo | Requerido | Contenido |
|---|---|---|---|
| Logo | texto en `<a href="index.html">` | sí | "Atelier Sable", `text-brandDark font-bold text-xl` |
| Enlaces | `<a>` | sí | Inicio → `index.html`, Catálogo → `catalog.html` |
| Buscador | `<form action="catalog.html" method="get" role="search">` | sí | `<label for="q" class="sr-only">Buscar</label>` + `<input id="q" name="q" type="search" placeholder="Buscar prendas…">` con la clase de campo de `DESIGN.md` + botón `type="submit"` con texto `sr-only` "Buscar" |
| Carrito | `<a href="cart.html">` | sí | Texto "Carrito" + insignia `bg-brandAccent text-white` con el número `3` |
| Menú de usuario (demo) | `<details class="relative">` / `<summary>` | sí | Ver tabla "Menú de usuario" |
| Menú móvil | `<details>` / `<summary>` | sí | Por debajo de `md`, enlaces, buscador y "Mi cuenta" van dentro de un `<details>` con `<summary>` "Menú" |

**Menú de usuario (sesión de demostración)**
| Parte | Detalle |
|---|---|
| Disparador | `<summary>` con círculo `w-8 h-8 rounded-full bg-brandDark text-white text-sm` con las iniciales "CM" + texto "Hola, Camille" (`sr-only lg:not-sr-only`: oculto a la vista en tablet, pero siempre con nombre accesible) |
| Panel | `absolute right-0 mt-2 w-56 bg-white border border-stone-200 rounded-md shadow-md p-2 z-10` |
| Opciones | Mi carrito (3) → `cart.html` · Finalizar compra → `checkout.html` · Ver catálogo → `catalog.html` |
| Cerrar sesión | Separador `border-t border-stone-200` + `<span aria-disabled="true" class="text-stone-500 cursor-not-allowed">Cerrar sesión</span>` con etiqueta pequeña "Demo" |
| Móvil | Dentro del menú "Menú", sección "Mi cuenta" con las mismas opciones |

Escritorio, de izquierda a derecha:

```text
Atelier Sable   Inicio  Catálogo   [Buscar prendas…]   Carrito (3)   (CM) Hola, Camille ▾
```

**Variantes de estado**
| Estado | Se ve |
|---|---|
| Escritorio (`md` o más) | Logo a la izquierda; enlaces, buscador, carrito y menú de usuario en una fila |
| Móvil (menos de `md`) | Logo, avatar "CM" y `<summary>` "Menú"; al abrir "Menú": enlaces, buscador y "Mi cuenta" en columna |
| Página actual | Su enlace con `text-brandAccent font-semibold` y `aria-current="page"` (única diferencia permitida entre páginas) |

**Edge cases**
- A 320 px de ancho el logo, el avatar y "Menú" caben en una fila sin cortarse.
- La insignia del carrito no tapa el texto "Carrito" en ningún ancho.
- El panel del menú de usuario no se cierra al pulsar fuera (sin JS no se puede); se cierra pulsando otra vez el avatar. Se acepta.
- El panel abierto queda por encima del contenido (`z-10`) y no tapa el buscador.
- El buscador de escritorio y el del menú móvil usan `id` distintos (`q` y `q-movil`) para no repetir `id` en la página.
- Buscar envía a `catalog.html?q=<texto>`; la cuadrícula no cambia (ver `catalog.md`).

---

## 2. Footer (`components/footer.html`)

**Estructura:** `<footer>` con `bg-brandDark text-white`: 5 columnas en `lg`, 2 en `md` (tablet) y 1 en móvil, y la fila de copyright debajo separada por `border-t border-slate-700`.

| Slot | Tipo | Requerido | Contenido |
|---|---|---|---|
| Marca | texto | sí | "Atelier Sable" + una frase: "Ropa francesa hecha para durar." |
| Categorías | lista de `<a>` | sí | Calzado, Camisas, Pantalones, Accesorios, Abrigos → todos a `catalog.html` |
| Navegación | lista de `<a>` | sí | Inicio, Catálogo, Carrito (mismas rutas que el navbar) |
| Contacto | texto | sí | Correo `contacto@ateliersable.example` y "París, Francia" |
| Legal | lista de `<a href="#">` | sí | Términos y condiciones · Política de privacidad · Sobre la marca |
| Copyright | texto | sí | "© 2026 Atelier Sable. Proyecto educativo." en `text-sm text-stone-300`, en una fila debajo de las columnas |

**Edge cases**
- En móvil, las columnas se apilan sin márgenes laterales desiguales; en tablet quedan en 2 columnas.
- El correo largo hace salto de línea (`break-all`) y no genera scroll horizontal.
- Los enlaces legales usan `href="#"`: esas páginas no forman parte de las 5 vistas y quedan fuera de alcance.

---

## 3. Tarjeta de producto (`components/product-card.html`)

**Estructura:** `<article>` con `h-full bg-white rounded-lg shadow-sm hover:shadow-md transition p-4`, todo envuelto en `<a href="product.html" class="block rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-brandAccent">`: toda la tarjeta, incluido el relleno, es clicable.

| Slot | Tipo | Requerido | Contenido / regla |
|---|---|---|---|
| Imagen | `<img>` | sí | `https://placehold.co/400x500`, `alt` = nombre del producto, `width="400" height="500"`, `loading="lazy"`, `w-full aspect-[4/5] object-cover rounded-md` |
| Etiqueta | `<span>` | no | "Oferta" o "Nuevo" con la clase de etiqueta de `DESIGN.md` |
| Nombre | `<h3>` | sí | `text-brandDark font-semibold`, máximo 2 líneas (`line-clamp-2`) |
| Precio | `<p>` | sí | `49,90 €`, `text-slate-700` |
| Precio anterior | `<p>` con `<s>` | solo si hay oferta | Tachado en `text-stone-500`, precio actual en `text-brandAccent` |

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
| Selector de cantidad | `<label for>` + `<input type="number" min="1" max="10" value="1">` con la clase de campo, `w-20` | Producto, carrito |
| Campo de formulario | ver `DESIGN.md` §3 | Checkout |

Los selectores de talla con `peer-checked` funcionan con CSS, sin JS.

## Criterios de aceptación
- [ ] Los 3 archivos existen en `components/` y el equipo los aprobó en el PR de `feature/base-components`.
- [ ] Las 5 páginas tienen navbar y footer idénticos a `components/`, salvo el `aria-current` del navbar.
- [ ] No hay ninguna clase de color fuera de los tokens de `DESIGN.md`.
- [ ] Navbar y footer probados a 375, 768 y 1280 px.
- [ ] Footer con las 3 secciones de `BRIEF.md`: Categorías, Legal y Contacto.
