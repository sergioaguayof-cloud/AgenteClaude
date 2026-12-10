---
name: stack-laravel-vue
description: Stack base por defecto para proyectos nuevos o en mantenimiento: Laravel (última major estable), PHP 8.6 y frontend Vue 3 o React con TypeScript y Vite. Úsalo al diseñar el setup inicial, al elegir convenciones o al implementar código PHP/Laravel o frontend. Su norma (`references/norma.md`) es el piso cuando el repo no fija otra convención.
user-invocable: true
---

# Stack base: Laravel + PHP 8.6 + Vue/React

Valores por defecto para proyectos **desde cero**. En un repo existente manda la convención del repo (ver precedencia en `.claude/agents/developer.md`); esta skill es el piso, no una imposición.

## Defaults
| Capa | Default | Alternativa |
|---|---|---|
| Lenguaje | PHP 8.6 (si el entorno solo tiene una versión menor, declararlo como supuesto) | — |
| Framework | Laravel, **última major estable** al iniciar (verificarla con `composer`, no de memoria) | — |
| Frontend | Vue 3 + TypeScript + Vite (Composition API) | React + TypeScript + Vite |
| Integración | Inertia (monolito) con el starter kit oficial de Laravel | API JSON + SPA separada, si hay varios clientes |
| Auth | Starter kit oficial / Sanctum | Passport solo si se necesita OAuth2 completo |
| BD | PostgreSQL o MySQL/MariaDB (decisión del `ch` de setup) | SQLite solo en pruebas |
| Tests | Pest (backend), Vitest (frontend), E2E opcional | PHPUnit |
| Calidad | Pint, Larastan, ESLint, Prettier, `vue-tsc`/`tsc` | — |

La versión exacta de cada pieza se **resuelve al ejecutar el change de setup** y se documenta en `openspec/project.md`; ningún diseño la fija de memoria.

Para profundidad en PHP y Laravel (diseño por capas, Eloquent, colas, seguridad, rendimiento y pruebas) usar la skill `php-laravel-expert`; para el frontend en React, la skill `react-expert`.

## Cuándo se aplica
- Arquitecto: en el `ch` de setup (`<funcionalidad>_0001`) para decidir y registrar el stack; después, solo para contrastar que el diseño sea implementable con él.
- Developer: al escribir código; leer primero `references/norma.md`.

Lo que el arquitecto **no** hace: elegir librerías de UI ni componentes dentro de un `## Frontend` (eso lo resuelve el developer imitando el repo). La decisión Vue vs React se toma una vez, en el setup, y queda en `openspec/project.md`.
