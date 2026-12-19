# AGENTS.md

> Reglas de operación para cualquier agente de IA (y para el equipo) que trabaje en este repositorio. Léelo primero.

## 1. Inicio de sesión (obligatorio)
Antes de tocar nada, lee en este orden:
1. `memory-bank/README.md`
2. `memory-bank/projectbrief.md`
3. `memory-bank/techContext.md`
4. `memory-bank/conventions.md`
5. `memory-bank/progress.md`
6. `DESIGN.md` (prompt de diseño común)
7. La spec de la página que vas a trabajar en `specs/`

Fuente de verdad: [enunciado 09-git-collaborative.md](https://github.com/rosinni/AI-engineer/blob/main/possible-project-solutions/09-git-collaborative.md). Nunca se modifica; si una spec lo contradice, se corrige la spec.

## 2. Dónde va el código
| Ruta | Propósito |
|---|---|
| `index.html`, `catalog.html`, `product.html`, `cart.html`, `checkout.html` | Las 5 páginas del sitio, en la raíz |
| `components/` | Copia de referencia de los componentes aprobados (navbar, footer, tarjeta). Se copian **idénticos** a cada página |
| `specs/` | Specs por página y de componentes |
| `memory-bank/` | Contexto persistente del proyecto |

No crear carpetas paralelas ni páginas extra sin una decisión en `memory-bank/decisions.md`.

## 3. Reglas de generación de código
- Solo HTML plano y clases de Tailwind CSS. Nada de React, Vue, Next.js ni JavaScript.
- Todo prompt de código incluye la frase: **"Escribe este componente usando únicamente HTML plano y clases de Tailwind CSS."**
- Todo prompt de código incluye el bloque "Prompt de sistema" de `DESIGN.md`.
- Navbar, footer y tarjeta de producto aprobados **no se regeneran con IA**: se copian desde `components/`.
- Cada persona edita solo las páginas asignadas en `memory-bank/projectbrief.md`.

## 4. Flujo obligatorio antes de cada commit
Ningún agente ni persona hace commit sin completar estos pasos, en orden:
1. Confirmar la rama: `git branch --show-current` debe ser `feature/<tarea>`, nunca `main`.
2. Comparar la página con su spec en `specs/` y marcar cada criterio de aceptación.
3. Verificar que el `<head>` contiene el bloque de Tailwind de `DESIGN.md` sin cambios y que navbar y footer son idénticos a `components/`.
4. Abrir la página en el navegador (escritorio y móvil) y probar todos los enlaces.
5. Actualizar `memory-bank/progress.md` (y `decisions.md` si cambió una decisión).
6. Revisar el diff: solo archivos de tu tarea, sin secretos ni marcadores `<...>`.
7. Commit con Conventional Commits: `type(scope): descripción`.

## 5. Rutas protegidas
No modificar sin confirmación explícita del líder:
- `AGENTS.md`, `DESIGN.md`
- `memory-bank/` (salvo la actualización del paso 5)
- `specs/`
- `components/` (una vez aprobados)
- `.github/`, `.devcontainer/`, `server.py`

## 6. Higiene de memoria
- Registrar decisiones y resultados, nunca transcripciones de chat.
- Cada archivo del memory-bank cabe en una página; borrar lo obsoleto.
