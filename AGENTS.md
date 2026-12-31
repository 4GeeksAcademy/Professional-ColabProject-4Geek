# AGENTS.md

> Reglas de operación para cualquier agente de IA (y para el equipo) que trabaje en este repositorio. Léelo primero.

## 1. Inicio de sesión (obligatorio)
Antes de tocar nada, lee en este orden:
1. `BRIEF.md` (enunciado oficial; fuente de verdad)
2. `memory-bank/README.md`
3. `memory-bank/projectbrief.md`
4. `memory-bank/techContext.md`
5. `memory-bank/conventions.md`
6. `memory-bank/progress.md`
7. `DESIGN.md` (prompt de diseño común)
8. La spec de la página que vas a trabajar en `specs/`

Fuente de verdad: [`BRIEF.md`](BRIEF.md). Nunca se modifica; si una spec lo contradice, se corrige la spec. Referencia secundaria: [enunciado 09-git-collaborative.md](https://github.com/rosinni/AI-engineer/blob/main/possible-project-solutions/09-git-collaborative.md).

## 2. Dónde va el código
| Ruta | Propósito |
|---|---|
| `index.html`, `catalog.html`, `product.html`, `cart.html`, `checkout.html` | Las 5 páginas del sitio, en la raíz |
| `components/` | Copia de referencia de los componentes aprobados (navbar, footer, tarjeta). Se copian **idénticos** a cada página |
| `css/styles.css` | Estilos compartidos compilados con Tailwind CLI (solo en el PR final de rendimiento) |
| `pagespeed-result.png` | Captura de PageSpeed Insights de la URL pública (PR final) |
| `specs/` | Specs por página y de componentes |
| `memory-bank/` | Contexto persistente del proyecto |

No crear carpetas paralelas ni páginas extra sin una decisión en `memory-bank/decisions.md`.

## 3. Reglas de generación de código
- Solo HTML plano y clases de Tailwind CSS. Nada de React, Vue, Next.js ni JavaScript.
- **Única excepción:** el bloque `<script type="application/ld+json">` de Schema.org que indica cada spec. Son datos estructurados, no código; se copia de la spec y no se inventa.
- Todo prompt de código incluye la frase: **"Escribe este componente usando únicamente HTML plano y clases de Tailwind CSS."**
- Todo prompt de código incluye el bloque "Prompt de sistema" de `DESIGN.md`.
- Navbar, footer y tarjeta de producto aprobados **no se regeneran con IA**: se copian desde `components/`.
- Cada persona edita solo las páginas asignadas en `memory-bank/projectbrief.md`.

## 4. Flujo obligatorio antes de cada commit
Ningún agente ni persona hace commit sin completar estos pasos, en orden:
1. Confirmar la rama: `git branch --show-current` debe ser `feature/<tarea>`, nunca `main`.
2. Comparar la página con su spec en `specs/` y marcar cada criterio de aceptación.
3. Verificar que el `<head>` sigue `DESIGN.md` §1 (`lang`, `title`, `meta description`, bloque de Tailwind) y que navbar y footer son idénticos a `components/`.
4. Abrir la página en el navegador a 375 px (móvil), 768 px (tablet) y 1280 px (escritorio) y probar todos los enlaces.
5. Si la página lleva Schema.org, validar el JSON-LD en https://validator.schema.org/ sin errores.
6. Actualizar `memory-bank/progress.md` (y `decisions.md` si cambió una decisión).
7. Revisar el diff: solo archivos de tu tarea, sin secretos ni marcadores `<...>`.
8. Commit con Conventional Commits: `type(scope): descripción`. Un cambio lógico por commit.

Antes de abrir el PR: `git pull origin main` y resolver conflictos (ver `conventions.md`).

## 5. Rutas protegidas
No modificar sin confirmación explícita del líder:
- `BRIEF.md` (nunca), `AGENTS.md`, `DESIGN.md`
- `memory-bank/` (salvo la actualización del paso 6)
- `specs/`
- `components/` (una vez aprobados)
- `.github/`, `.devcontainer/`, `server.py`

## 6. Higiene de memoria
- Registrar decisiones y resultados, nunca transcripciones de chat.
- Cada archivo del memory-bank cabe en una página; borrar lo obsoleto.
