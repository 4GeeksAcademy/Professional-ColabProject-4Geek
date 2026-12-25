# Tech Context

> **Resumen:** Stack, estructura de carpetas y restricciones del sitio de Atelier Sable.
> **Última actualización:** 2026-12-25 · **Relacionado:** [decisions](decisions.md), [conventions](conventions.md)

## Stack
- HTML5 semántico.
- Tailwind CSS **v3**:
  - **Desarrollo:** por CDN (`https://cdn.tailwindcss.com`) con el `tailwind.config` común de [DESIGN.md](../DESIGN.md). No usar el CDN v4 de la plantilla.
  - **Entrega:** compilado con Tailwind CLI a `css/styles.css` (estilos compartidos), en el PR final de rendimiento.
- Schema.org en JSON-LD (index, catalog, product). Es la única etiqueta `<script>` permitida aparte de Tailwind.
- Sin JavaScript propio, sin backend.
- Base: plantilla `html-hello` de 4Geeks Academy, en Codespaces o clonada.

## Dónde va el código
| Ruta | Propósito |
|---|---|
| `/*.html` | Las 5 páginas, en la raíz |
| `components/navbar.html` | Navbar aprobado (referencia para copiar) |
| `components/footer.html` | Footer aprobado |
| `components/product-card.html` | Tarjeta de producto aprobada |
| `specs/` | Specs |
| `memory-bank/` | Contexto |
| `server.py` | Servidor de la plantilla `html-hello`; sirve la raíz. No se modifica |
| `BRIEF.md` | Enunciado oficial (fuente de verdad, inmutable) |
| `css/styles.css`, `src/input.css`, `tailwind.config.js` | Tailwind compilado (PR final de rendimiento) |
| `pagespeed-result.png` | Captura de PageSpeed de la URL pública (PR final) |

Confirmado: la plantilla `html-hello` sirve el HTML desde la raíz (`server.py`, `static_file_dir = './'`).

## Vista previa y publicación
- Codespaces: el servidor de la plantilla (`server.py`) o `npx --yes http-server . -p 8080 -c-1`, y hacer público el puerto.
- Local: abrir el `.html` en el navegador.
- **URL pública:** GitHub Pages desde `main`, carpeta raíz (Settings → Pages → Deploy from a branch). URL esperada: `https://4geeksacademy.github.io/Professional-ColabProject-4Geek/` (confirmar al activarlo).

## PR final de rendimiento (líder)
1. `npx tailwindcss@3 -i src/input.css -o css/styles.css --minify`, con `tailwind.config.js` (`content: ['./*.html']` y los colores de `DESIGN.md`).
2. En las 5 páginas, sustituir el CDN y la config por `<link rel="stylesheet" href="css/styles.css">`.
3. Merge en `main`, esperar a GitHub Pages y medir las 5 páginas en https://pagespeed.web.dev (móvil y escritorio).
4. Guardar la captura de `index.html` en móvil como `pagespeed-result.png` en la raíz.

## Restricciones
- Textos en español. Precios en EUR con formato `49,90 €`.
- Imágenes de relleno con `https://placehold.co/<ancho>x<alto>` y `alt` descriptivo.
- Sin JS, los filtros, los selectores de talla y el carrito son solo visuales.
