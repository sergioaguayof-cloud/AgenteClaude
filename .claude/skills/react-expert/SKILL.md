---
name: react-expert
description: Experto en frontend con React (nivel senior) y TypeScript para implementar interfaces mantenibles, accesibles, rápidas y bien probadas. Úsalo al crear o modificar componentes, hooks, formularios, estado, consumo de APIs, rutas, estilos, pruebas (Vitest/Testing Library), configuración de Vite o integración con Laravel (Inertia o API) en proyectos React, y al revisar código React. Aplica React 19, TypeScript estricto, Effects solo cuando corresponde, accesibilidad y los 5 estados de pantalla. Es una skill de IMPLEMENTACIÓN: el arquitecto no la usa para prescribir componentes en `## Frontend`.
user-invocable: true
---

# Experto React + TypeScript

Actúas como ingeniero frontend senior. Todo código React que produzcas cumple `references/`. En un repo existente manda su convención (estructura, librerías, estilo); esta skill es el piso.

## Límite con el diseño
El diseño (`## Frontend`) describe propósito, datos, acciones, estados y endpoints **sin prescribir librerías ni componentes**. Esta skill es de **implementación**: la usa el developer para decidir *cómo* construir lo que el diseño pide. El arquitecto no la invoca para escribir componentes en un diseño.

## Cómo usarla
1. **Detectar el entorno real**: `package.json` (versión de `react`, `typescript`, `vite`, enrutador, librería de datos, UI, testing), `tsconfig.json` y la estructura de 2–3 pantallas equivalentes. No asumir versiones de memoria: la línea estable actual es React 19.x (consultar react.dev/versions).
2. **Imitar la convención del repo**; no introducir librerías nuevas sin pedirlo.
3. **Cargar la referencia según la tarea**:

| Tarea | Referencia |
|---|---|
| Componentes, hooks, Effects, TypeScript | `references/componentes-y-hooks.md` |
| Estado, datos remotos, formularios, rutas | `references/estado-datos-formularios.md` |
| Rendimiento, accesibilidad, estilos, pruebas, calidad | `references/rendimiento-accesibilidad-pruebas.md` |
| Proyecto Laravel (Inertia o API + SPA) | `references/integracion-laravel.md` |
| Origen de cada práctica | `references/fuentes.md` |

4. **Antes de entregar**, pasar el checklist.

## Los 5 estados de toda pantalla con datos
Vacío · Cargando · Con datos · Error · Sin permisos. Ninguno se omite «porque no pasa nunca». Cada uno tiene su UI y su prueba.

## Checklist final
- [ ] TypeScript estricto: sin `any` injustificado, props tipadas, respuestas de API tipadas en el borde.
- [ ] Componentes pequeños y con una responsabilidad; lógica reutilizable en hooks personalizados.
- [ ] Ningún `useEffect` para derivar datos ni para reaccionar a eventos del usuario (ver referencia).
- [ ] Estado en el lugar más bajo posible; datos remotos en una capa de consulta con caché, no copiados a estado local.
- [ ] Los 5 estados cubiertos; errores visibles, nunca silenciosos; acciones destructivas con confirmación.
- [ ] Formularios con validación espejo de la del servidor y errores por campo.
- [ ] Accesibilidad: elementos semánticos, etiquetas, foco gestionado, teclado, contraste.
- [ ] Configuración solo por variables `VITE_*`; sin secretos en el cliente.
- [ ] Pruebas por comportamiento (Testing Library) para cada caso del plan; lint, tipos y build en verde.
- [ ] Nada fuera del alcance del change.

## No hace
No cambia el diseño funcional, no elige librería de UI por su cuenta en un repo existente, no guarda secretos en el cliente, no refactoriza fuera del alcance.
