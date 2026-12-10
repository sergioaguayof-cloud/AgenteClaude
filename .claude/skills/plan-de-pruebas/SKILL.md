---
name: plan-de-pruebas
description: Sub-skill obligatoria en todo change del Arquitecto. Escribe `## Plan de pruebas` del `design.md`: casos con objetivo, datos literales, pasos y resultado esperado, más negativos, bordes, regresión y lo no cubierto. Garantiza que ningún criterio de aceptación quede sin caso. No elige framework ni escribe código de tests.
---

# Skill: plan de pruebas desde el diseño

Regla madre: **ningún criterio de aceptación sin al menos un caso que lo verifique.** Un criterio no verificable se corrige en el `proposal.md`. Diseñar el caso es del arquitecto; escribir y ejecutar su código, del developer.

## Estructura de `## Plan de pruebas`
1. **Cobertura**: tabla criterio de aceptación → ids de caso.
2. **Casos** `CP-01…`: objetivo, precondiciones, **datos literales** (valores concretos, no «un usuario válido»), pasos, resultado esperado observable (código, cuerpo, estado en BD, mensaje en pantalla).
3. **Negativos y de borde**: sin autenticar, sin permiso, recurso ajeno (`CP-SEG-NN`), campos vacíos, longitud/rango límite, duplicados, transición de estado no permitida, concurrencia o doble envío.
4. **Efecto posterior al commit que falla**: un caso por efecto (excepción y respuesta 4xx/5xx del externo) cuando el flujo los tenga.
5. **Regresión**: funcionalidad vecina que no debe romperse.
6. **Datos de prueba**: lo necesario para reproducir los casos.
7. **Fuera del alcance**: qué no cubre el plan, explícito.

## Niveles según capa
Backend: feature tests de contrato (código, cuerpo, BD) y unit tests de reglas puras. Frontend: comportamiento por estado (vacío, cargando, datos, error, sin permisos) y validaciones. Integraciones: contra doble de prueba con éxito, error y timeout. Un recorrido E2E al cerrar un diseño de varios changes, si aplica.

## Un buen caso
Independiente, determinista, con un solo motivo para fallar, y con resultado esperado derivado del diseño (no del código).

## No hace
No elige PHPUnit/Pest/Vitest ni escribe su código.
