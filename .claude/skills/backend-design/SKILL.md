---
name: backend-design
description: Sub-skill de diseño de backend del Arquitecto. Escribe la sección `## Backend` del `design.md`: contratos de API, validaciones, máquinas de estado, flujos/colas/cron, integraciones, permisos (RBAC) y eventos. Solo Markdown, sin código. Usar al diseñar endpoints, reglas de negocio, estados o integraciones.
---

# Skill: diseño de backend

Escribe `## Backend`. Salida Markdown; sin código de Laravel/PHP. Si toca tablas, coordina con `db-design`.

## Reutilizar y respetar al dueño
Buscar primero endpoints, servicios y eventos existentes (grafo y archivo de rutas real). La lógica de negocio vive en el módulo que es dueño del dominio; el otro la consume por endpoint o evento, no la copia. Si el dueño aún no la expone, salen dos changes con dependencia explícita.

## Sub-secciones
1. **Contratos de API**: por endpoint → método y path, propósito, autenticación, permiso requerido, parámetros (path/query/body con tipo y obligatoriedad), response de éxito (código y forma literal con ejemplo), paginación/filtros/orden, idempotencia.
2. **Errores**: tabla código HTTP → causa → forma del cuerpo (`message`, `errors` por campo). Un código por causa.
3. **Validaciones**: regla por campo (tipo, rango, longitud, formato, unicidad, existencia) con mensaje; reglas entre campos; qué valida el servidor aunque el cliente también lo haga.
4. **Máquinas de estado**: diagrama Mermaid `stateDiagram-v2`; transición permitida → quién la dispara → precondiciones → efectos. Toda transición no dibujada es imposible.
5. **Flujos, colas y cron**: secuencia paso a paso; frecuencia; idempotencia y reintentos; **efectos posteriores al commit**: una fila por efecto que diga si su falla corta los siguientes, qué se informa al llamador y cómo se completa en un reintento. No afirmar «si falla, revierte» sin mostrar que todo corre en la misma transacción.
6. **Integraciones**: sistema/endpoint consumido, contrato verificado, timeout, reintentos, comportamiento ante fallo y datos que viajan.
7. **Permisos (RBAC)**: tabla rol/permiso → acción; pertenencia del recurso al actor; quién puede ver y quién mutar.
8. **Eventos y notificaciones**: nombre, payload, productor, consumidores.
9. **Tablas tocadas**: lectura/escritura por tabla, remitiendo a `## Base de datos`.

## No hace
No escribe código, controladores ni tests; no decide el framework de pruebas.
