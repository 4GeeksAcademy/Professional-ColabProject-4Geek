# Decisions

> **Resumen:** Registro de decisiones del proyecto. La más reciente primero.
> **Última actualización:** 2027-01-01

## 2027-01-01: Ajustes de Isaac en la revisión de Inicio (PR #6)
- **Decisión:** en las filas horizontales, cada tarjeta ocupa 1/1 (móvil), 1/2 (`sm`) o 1/4 (`lg`) del ancho, con `grid` en su contenedor. Se abandona la tarjeta "cortada a la mitad" de la spec original.
- **Motivo:** con `w-64`, al navegar con Tab las tarjetas a medias recibían el foco con solo un 3-25 % visible, porque Chrome no desplaza un elemento que ya está parcialmente visible; y las tarjetas con precio de oferta quedaban 24 px más altas. Medido en Chrome headless: foco 100 % visible y alturas iguales en los 6 anchos probados.
- **Estado:** aceptada.

## 2027-01-01: Ajustes de Isaac en la revisión del checkout (PR #5)
- **Decisión:** los 12 campos del formulario de pago no llevan `name`, para que al enviarlo (GET a `#`) la tarjeta y el CVC no queden en la URL ni en el historial. El teléfono exige 9-15 dígitos con `+` opcional y la tarjeta 13-19 dígitos con espacios simples opcionales.
- **Motivo:** con los patrones anteriores se aceptaban una tarjeta de 13 espacios o un teléfono de nueve `+`; y el GET exponía los datos en la URL.
- **Estado:** aceptada.

## 2027-01-01: Ajustes de Isaac en la revisión del PR #3
- **Decisión:** el enlace envuelve toda la tarjeta (`<a>` fuera de `<article>`), así que todo es clicable; el menú de usuario mantiene el nombre accesible "Hola, Camille" en tablet (`sr-only lg:not-sr-only`); los placeholders usan `placeholder:text-stone-500` para contraste AA; el `<article>` lleva `h-full` para que todas las tarjetas de una fila tengan la misma altura (diferencias de hasta 48 px a 768 y 1024 px).
- **Motivo:** pruebas de compatibilidad de Isaac con los 20 productos del catálogo.
- **Estado:** aceptada.

## 2027-01-01: 1 aprobación para fusionar en `main`
- **Decisión:** la protección de `main` pasa a exigir 1 aprobación por PR (sigue sin bypass). Se pide revisión a las dos personas activas y vale la primera.
- **Motivo:** con 3 personas activas, 2 aprobaciones bloqueaban el trabajo cuando alguien no estaba disponible (riesgo ya anotado en la decisión del equipo de 3).
- **Reemplaza:** "2 aprobaciones para fusionar en `main`" y la parte de aprobaciones de "Equipo activo de 3".
- **Estado:** aceptada.

## 2027-01-01: Colores con contraste AA (accesibilidad y PageSpeed)
- **Decisión:** `brandAccent` pasa de amber-600 (`#d97706`, 3,2:1 sobre blanco) a amber-700 (`#b45309`, 5,0:1). El texto secundario pasa de `text-stone-400` (2,5:1) a `text-stone-500` (4,8:1). Se quitan los `aria-label` de elementos `span` (insignia del carrito y avatar móvil) y el icono de búsqueda se oculta a lectores de pantalla.
- **Motivo:** la revisión del PR de componentes detectó textos por debajo de 4,5:1, que PageSpeed marca en Accesibilidad.
- **Estado:** aceptada.

## 2027-01-01: `checkout.html` pasa a Alberto
- **Decisión:** Andry sigue ausente; Alberto construye `checkout.html` en `feature/checkout`. Las revisiones siguen entre los 3 activos.
- **Estado:** aceptada.

## 2027-01-01: Página de vista previa de componentes
- **Decisión:** `components/preview.html` muestra navbar, footer y tarjeta (normal, oferta y nuevo) con el `<head>` de `DESIGN.md`. Sirve para revisar el PR de componentes y para las pruebas de compatibilidad; no es una de las 5 vistas ni se enlaza desde el sitio.
- **Estado:** aceptada.

## 2026-12-25: `BRIEF.md` (README oficial de 4Geeks) como fuente de verdad
- **Decisión:** el README oficial del proyecto se guarda en `BRIEF.md` y pasa a ser la fuente de verdad inmutable. El enunciado 09 queda como referencia secundaria.
- **Consecuencias:** categorías del footer y del catálogo alineadas (Calzado, Camisas, Pantalones, Accesorios; Abrigos como extra), legales (Términos y condiciones, Política de privacidad, Sobre la marca), selector de cantidad en producto, botón "Comprar" en el carrito, `lang` y `meta description` en todas las páginas, pruebas a 375, 768 y 1280 px.
- **Estado:** aceptada.

## 2026-12-25: Schema.org y PageSpeed ≥ 80 obligatorios
- **Decisión:** son criterios de evaluación de `BRIEF.md`. Schema.org en JSON-LD en index (`Organization` + `WebSite`), catalog (`ItemList`) y product (`Product` + `Offer` + `BreadcrumbList`); el bloque `<script type="application/ld+json">` es la única excepción a "sin JS". PageSpeed ≥ 80 (ideal ≥ 90) en la URL pública, con `pagespeed-result.png` en el repo.
- **Reemplaza:** la parte de "mejoras opcionales" de la decisión de las propuestas de Isaac.
- **Estado:** aceptada.

## 2026-12-25: Tailwind por CDN en desarrollo, compilado en la entrega
- **Decisión:** las ramas de página usan el CDN v3 con la config de `DESIGN.md`. Al final, el líder abre `perf/tailwind-build`: compila `css/styles.css` con Tailwind CLI, lo enlaza en las 5 páginas, publica en GitHub Pages y mide PageSpeed.
- **Motivo:** `BRIEF.md` pide estilos compartidos y PageSpeed ≥ 80; el CDN compila en el navegador con JavaScript y baja la nota. Compilar solo al final evita conflictos de merge con un CSS generado en cada rama.
- **Reemplaza en parte:** "Tailwind v3 por CDN (no v4)" (sigue valiendo v3 y la config; cambia la entrega).
- **Estado:** aceptada.

## 2026-12-25: Equipo activo de 3 mientras Andry está ausente
- **Decisión:** cada PR lo aprueban las otras 2 personas activas (Alberto, Isaac, Jesus); se mantienen 2 aprobaciones obligatorias sin bypass. `checkout.html` sigue asignado a Andry; si no vuelve, lo hace Alberto.
- **Motivo:** Andry no responde. Con 3 personas, 2 aprobaciones equivalen a que revisen todos los demás.
- **Riesgo:** si otra persona se ausenta, ningún PR se puede fusionar; en ese caso se valora bajar a 1 aprobación y se registra aquí.
- **Estado:** aceptada; la parte de aprobaciones, reemplazada (2027-01-01: 1 aprobación).

## 2026-12-25: Mejoras propuestas por Isaac en la revisión del PR de contexto
- **Decisión:** se aceptan, adaptadas al prototipo sin JS: buscador en la navbar (formulario que lleva a `catalog.html`), menú de usuario como sesión de demostración (solo enlaces a páginas que ya existen) y footer con categorías y enlaces legales (`href="#"`). Schema.org y PageSpeed ≥ 80 quedaban como opcionales; ahora son obligatorios (ver la decisión de arriba).
- **Motivo:** no están en el enunciado, pero cuestan poco y hacen la tienda más realista. Schema.org obliga a una excepción a la regla "sin JS" y el CDN de Tailwind puede bajar la nota de PageSpeed en móvil; no deben bloquear la entrega.
- **Alternativas consideradas:** menú de usuario con página `login.html` (descartada: más páginas que construir y revisar); selector de idioma (descartado: solo decorativo).
- **Estado:** aceptada; la parte de opcionales, reemplazada.

## 2026-12-18: 2 aprobaciones para fusionar en `main`
- **Decisión:** la protección de `main` exige 2 aprobaciones por PR. Primera revisión según la rotación; segunda, el líder. Los PR del líder los aprueban 2 devs.
- **Motivo:** más control de calidad y de coherencia visual; con 4 personas siempre hay 3 revisores posibles.
- **Estado:** reemplazada (2027-01-01: 1 aprobación).

## 2026-12-18: Tailwind v3 por CDN (no v4)
- **Decisión:** todas las páginas cargan `https://cdn.tailwindcss.com` (v3) con el bloque `tailwind.config` de `DESIGN.md`. Se quita el `<script>` de `@tailwindcss/browser@4` que trae la plantilla `html-hello`.
- **Motivo:** el enunciado (fuente de verdad) usa el CDN v3 y `tailwind.config`; en v4 ese bloque no tiene efecto (se configura con `@theme` en CSS), así que `brandDark`, `brandAccent` y `brandBg` no existirían.
- **Alternativa considerada:** v4 con `<style type="text/tailwindcss">@theme { --color-brandDark: ... }</style>`. Descartada para no contradecir el enunciado.
- **Estado:** aceptada; la entrega cambia a CSS compilado (ver 2026-12-25).

## 2026-12-18: HTML en la raíz, `server.py` intacto
- **Decisión:** las 5 páginas van en la raíz, junto a `server.py` de la plantilla (sirve archivos desde `./`). `server.py` no se modifica.
- **Motivo:** confirmado al revisar `html-hello`.
- **Estado:** aceptada.

## 2026-12-18: Equipo de 4 en lugar de 2
- **Decisión:** el reparto del enunciado (2 devs) se divide entre 4: líder (base + index), Dev 2 (catalog), Dev 3 (product + cart), Dev 4 (checkout).
- **Motivo:** el equipo tiene 4 personas; checkout queda solo por ser la página más larga.
- **Estado:** aceptada.

## 2026-12-18: Componentes base primero
- **Decisión:** `feature/base-components` se fusiona en `main` antes de que nadie cree su rama de página.
- **Motivo:** evitar navbars distintos y conflictos de merge.
- **Estado:** aceptada.

## 2026-12-18: Carpeta `components/` de referencia
- **Decisión:** los componentes aprobados viven en `components/*.html` y se copian idénticos a cada página.
- **Motivo:** sin JS no se pueden incluir parciales; una copia de referencia permite comprobar que todas las páginas son iguales.
- **Estado:** aceptada.

## 2026-12-18: Interacciones solo visuales
- **Decisión:** filtros, buscador, tallas, cantidades y pasos del checkout son HTML estático. El menú móvil usa `<details>`. El checkout usa validación nativa de HTML (`required`, `pattern`).
- **Motivo:** el enunciado prohíbe JavaScript.
- **Estado:** aceptada.

## 2026-12-18: Marca, idioma y moneda
- **Decisión:** nombre provisional "Atelier Sable"; sitio en español; precios en EUR; IVA del 20 % en el carrito.
- **Motivo:** el enunciado describe una marca francesa sin nombre. El nombre se cambia en `DESIGN.md` y en `components/`.
- **Estado:** aceptada (provisional el nombre).
