# DESIGN.md: prompt de diseño común

> **Resumen:** Reglas visuales, de SEO y de rendimiento que todo el equipo y toda IA usan para que las 5 páginas se vean iguales y cumplan `BRIEF.md`.
> **Última actualización:** 2026-12-25 · **Relacionado:** [specs/components.md](specs/components.md), [AGENTS.md](AGENTS.md), [BRIEF.md](BRIEF.md)

## 1. Estructura base de cada página (copiar idéntica)

Durante el desarrollo se usa Tailwind **v3** por CDN. No uses `@tailwindcss/browser@4` (lo trae la plantilla): con v4 este `tailwind.config` no tiene efecto. En el PR final de rendimiento, el líder cambia el CDN y la config por `<link rel="stylesheet" href="css/styles.css">` en las 5 páginas (ver `memory-bank/techContext.md`).

```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title><Página> | Atelier Sable</title>
<meta name="description" content="<1 frase de 120-160 caracteres sobre esta página>">
<script src="https://cdn.tailwindcss.com"></script>
<script>
  tailwind.config = {
    theme: {
      extend: {
        colors: {
          brandDark: '#0f172a',   // slate-900
          brandAccent: '#b45309', // amber-700 (contraste AA)
          brandBg: '#fafaf9'      // stone-50
        }
      }
    }
  }
</script>
<!-- Schema.org: solo en las páginas cuya spec lo pide; el JSON-LD se copia de la spec -->
</head>
<body class="bg-brandBg font-sans text-slate-700">
  <!-- navbar (components/navbar.html) -->
  <main>
    <!-- contenido de la página -->
  </main>
  <!-- footer (components/footer.html) -->
</body>
</html>
```

`<title>` y `meta description` son los de la spec de cada página.

## 2. Tokens

| Uso | Clases |
|---|---|
| Fondo de página | `bg-brandBg` |
| Texto principal y títulos | `text-brandDark font-bold` |
| Texto de cuerpo | `text-slate-700` |
| Destacados y ofertas | `text-brandAccent` / `bg-brandAccent` |
| Bordes | `border border-stone-200` |
| Error de formulario | `[&:user-invalid]:border-red-500` (único uso permitido de rojo) |
| Tipografía | `font-sans` |
| Contenedor | `max-w-7xl mx-auto px-4` |

## 3. Componentes base

| Componente | Clases |
|---|---|
| Botón primario | `bg-brandDark text-white px-4 py-2 rounded-md hover:bg-slate-800 transition` |
| Botón secundario | `border border-brandDark text-brandDark px-4 py-2 rounded-md hover:bg-brandDark hover:text-white transition` |
| Tarjeta de producto | `h-full bg-white rounded-lg shadow-sm hover:shadow-md transition p-4` (`h-full`: misma altura en cada fila) |
| Etiqueta de oferta | `bg-brandAccent text-white text-xs font-semibold px-2 py-1 rounded` |
| Campo de formulario | `w-full border border-stone-200 rounded-md px-3 py-2 focus:outline-none focus:ring-2 focus:ring-brandAccent placeholder:text-stone-500` |

## 4. Responsive
- Móvil primero. Puntos de corte: `sm` (640 px), `md` (768 px, tablet), `lg` (1024 px, escritorio).
- Cada página se prueba a 375 px, 768 px y 1280 px.
- Ninguna página tiene scroll horizontal a 375 px de ancho.

## 5. SEO y rendimiento
- Un solo `h1` por página; títulos en orden (`h1` → `h2` → `h3`).
- Landmarks: `header`, `nav`, `main`, `section`, `article`, `form`, `footer`.
- Toda imagen lleva `alt`, `width` y `height` (evita saltos de diseño). Las que no se ven al cargar llevan `loading="lazy"`.
- Enlaces con texto descriptivo (nada de "clic aquí"). Los botones de solo icono llevan texto `sr-only`.
- Contraste mínimo 4,5:1 (WCAG AA): texto de cuerpo en `slate-700`; texto secundario en `stone-500`, nunca `stone-400` o más claro. `brandAccent` (amber-700) cumple sobre blanco y con texto blanco encima.
- Objetivo de PageSpeed Insights: ≥ 80 en las 4 categorías (ideal ≥ 90), medido en la URL pública.

## 6. Prompt de sistema para la IA (pegar al inicio de cada prompt)

```text
Escribe este componente usando únicamente HTML plano y clases de Tailwind CSS.
No uses React, Vue, Next.js ni JavaScript. Única excepción: el bloque
<script type="application/ld+json"> de Schema.org, copiado tal cual de la spec.
Marca: Atelier Sable, ropa francesa. Textos en español. Precios en EUR con formato "49,90 €".
HTML semántico: header, nav, main, section, article, form, footer; un solo h1.
Colores: brandDark (texto principal y botones), brandAccent (destacados y ofertas),
brandBg (fondo), bordes border-stone-200. Tipografía font-sans, títulos en negrita,
cuerpo text-slate-700.
Tarjeta: h-full bg-white rounded-lg shadow-sm hover:shadow-md transition p-4.
Botón primario: bg-brandDark text-white px-4 py-2 rounded-md hover:bg-slate-800.
Botón secundario: border border-brandDark text-brandDark px-4 py-2 rounded-md.
Imágenes: https://placehold.co/<ancho>x<alto> con alt descriptivo, width y height.
Móvil primero (375 px), tablet (768 px) y escritorio (1280 px), sin scroll horizontal.
No generes navbar ni footer: se copian desde components/.
```
