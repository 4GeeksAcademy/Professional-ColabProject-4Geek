# Tech Context

> **Resumen:** Stack, estructura de carpetas y restricciones del sitio de Atelier Sable.
> **Última actualización:** 2026-12-18 · **Relacionado:** [decisions](decisions.md), [conventions](conventions.md)

## Stack
- HTML5 semántico.
- Tailwind CSS **v3** por CDN (`https://cdn.tailwindcss.com`) con el `tailwind.config` común de [DESIGN.md](../DESIGN.md). No usar el CDN v4 de la plantilla (ver `decisions.md`).
- Sin JavaScript, sin build, sin backend.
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

Confirmado: la plantilla `html-hello` sirve el HTML desde la raíz (`server.py`, `static_file_dir = './'`).

## Vista previa
- Codespaces: el servidor de la plantilla (`server.py`) o `npx --yes http-server . -p 8080 -c-1`, y hacer público el puerto.
- Local: abrir el `.html` en el navegador.

## Restricciones
- Textos en español. Precios en EUR con formato `49,90 €`.
- Imágenes de relleno con `https://placehold.co/<ancho>x<alto>` y `alt` descriptivo.
- Tailwind por CDN solo sirve para desarrollo; está bien para este prototipo.
- Sin JS, los filtros, los selectores de talla y el carrito son solo visuales.
