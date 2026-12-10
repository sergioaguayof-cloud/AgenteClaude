---
name: frontend-design
description: Sub-skill de diseño funcional de frontend del Arquitecto. Escribe la sección `## Frontend` del `design.md` describiendo solo propósito, layout funcional, datos, acciones, los 5 estados, validaciones y endpoints, sin prescribir librerías, componentes ni CSS. Usar al diseñar pantallas o flujos de usuario.
---

# Skill: diseño funcional de frontend

Escribe `## Frontend`. **Solo descripción funcional.** El framework (Vue o React), los componentes y los estilos los resuelve el developer imitando el repo (o `openspec/project.md` en proyectos nuevos).

## Por pantalla
1. **Propósito**: qué resuelve y para quién.
2. **Acceso**: roles/permisos que la ven y qué ve cada uno.
3. **Layout funcional**: zonas y su contenido (encabezado, filtros, tabla, detalle, acciones), en lenguaje de negocio.
4. **Datos mostrados**: campo → origen (endpoint y propiedad) → formato (fecha, moneda, estado).
5. **Acciones del usuario**: acción → precondición → endpoint → resultado visible; confirmación para borrar y operaciones masivas.
6. **Estados**: **vacío, cargando, con datos, error y sin permisos**, cada uno con lo que muestra y las acciones disponibles.
7. **Validaciones de formulario**: por campo, igual que el servidor, con el mensaje.
8. **Endpoints**: lista de los consumidos, remitiendo a `## Backend`.

## Validación antes de cerrar
Buscar en la sección tokens prohibidos y reescribir en términos funcionales si aparece alguno: nombres de frameworks o librerías de UI, hooks, sintaxis de componentes, clases CSS, estructura de carpetas.
```bash
grep -nEi 'vue|react|inertia|tailwind|bootstrap|useState|ref\(|<[A-Z][A-Za-z]+|className|class="|\.vue|\.tsx' design.md
```
Cualquier coincidencia dentro de `## Frontend` bloquea el commit.

## No hace
No elige librerías, no dibuja mockups visuales, no define rutas de carpetas.
