# DESIGN.md: prompt de diseño común

> **Resumen:** Reglas visuales que todo el equipo y toda IA usan para que las 5 páginas se vean iguales. Tomadas del enunciado.
> **Última actualización:** 2026-12-18 · **Relacionado:** [specs/components.md](specs/components.md), [AGENTS.md](AGENTS.md)

## 1. Bloque `<head>` (copiar idéntico en cada página)

Tailwind **v3**. No uses `@tailwindcss/browser@4` (lo trae la plantilla): con v4 este `tailwind.config` no tiene efecto.

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<script src="https://cdn.tailwindcss.com"></script>
<script>
  tailwind.config = {
    theme: {
      extend: {
        colors: {
          brandDark: '#0f172a',   // slate-900
          brandAccent: '#d97706', // amber-600
          brandBg: '#fafaf9'      // stone-50
        }
      }
    }
  }
</script>
```

Cada página añade solo su propio `<title>`: `<Página> | Atelier Sable`.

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
| Tarjeta de producto | `bg-white rounded-lg shadow-sm hover:shadow-md transition p-4` |
| Etiqueta de oferta | `bg-brandAccent text-white text-xs font-semibold px-2 py-1 rounded` |
| Campo de formulario | `w-full border border-stone-200 rounded-md px-3 py-2 focus:outline-none focus:ring-2 focus:ring-brandAccent` |

## 4. Responsive
- Móvil primero. Puntos de corte: `sm` (640 px), `md` (768 px), `lg` (1024 px).
- Ninguna página tiene scroll horizontal a 375 px de ancho.

## 5. Prompt de sistema para la IA (pegar al inicio de cada prompt)

```text
Escribe este componente usando únicamente HTML plano y clases de Tailwind CSS.
No uses React, Vue, Next.js ni JavaScript.
Marca: Atelier Sable, ropa francesa. Textos en español. Precios en EUR con formato "49,90 €".
Colores: brandDark (texto principal y botones), brandAccent (destacados y ofertas),
brandBg (fondo), bordes border-stone-200. Tipografía font-sans, títulos en negrita,
cuerpo text-slate-700.
Tarjeta: bg-white rounded-lg shadow-sm hover:shadow-md transition p-4.
Botón primario: bg-brandDark text-white px-4 py-2 rounded-md hover:bg-slate-800.
Botón secundario: border border-brandDark text-brandDark px-4 py-2 rounded-md.
Imágenes: https://placehold.co/<ancho>x<alto> con texto alt descriptivo.
Móvil primero, sin scroll horizontal a 375 px.
No generes navbar ni footer: se copian desde components/.
```
