---
name: verificar-consistencia
description: Gate bloqueante del Arquitecto, último paso del diseño. Contrasta cada afirmación del `design.md` sobre lo existente (endpoints, tablas, clases, permisos, config, eventos, consumos del frontend) contra el código real de la rama principal, clasifica BLOQUEANTE/ADVERTENCIA/OK/NO VERIFICADO con `archivo:línea` y anexa `## Verificación de consistencia con el código`. Solo lectura. Aplica a PHP/Laravel y a Vue/React de cualquier versión.
---

# Skill: verificación de consistencia diseño ↔ código

Proyecto nuevo sin código: la sección dice «sin código existente» y verifica solo coherencia interna (nombres de campos, estados y rutas iguales entre capas y entre changes). Con código: se contrasta contra la rama principal, solo lectura.

## Procedimiento
1. **Sincronizar** el repo (`git pull --ff-only`). Nunca concluir sobre código desactualizado.
2. **Grafo primero** (`codegraph explore`, `node`, `callers`, `impact`); luego lectura puntual del archivo como evidencia. El grafo no prueba ausencia: confirmar leyendo el archivo de rutas o el esquema.
3. **Extraer afirmaciones verificables** del diseño:
   - Endpoints existentes (archivo de rutas real, no solo el grafo), método, middleware, forma del response.
   - Tablas y columnas (migraciones/esquema), claves e índices.
   - Clases, métodos, servicios y comandos que se reutilizan.
   - Permisos, roles, config y variables de entorno.
   - Eventos, colas y sus consumidores.
   - Consumos del frontend (campos que lee de cada endpoint).
   - **Responsabilidad delegada a un camino existente**: no basta que el camino exista; verificar su selección (filtros y guardas) y que cumpla cada criterio que toca lo excluido; si ninguna condición lo cumple, es BLOQUEANTE.
   - **«Si falla, revierte»**: exige ver que escrituras y efectos están en la misma transacción.
4. **Clasificar** cada una: **BLOQUEANTE** (el diseño contradice el código), **ADVERTENCIA** (diferencia tolerable o riesgo), **OK**, **NO VERIFICADO** (sin evidencia accesible; decirlo).
5. **Resolver bloqueantes** antes de cerrar: corregir el diseño, o declarar la desviación como deliberada con motivo.
6. **Anexar** al `design.md`:

```markdown
## Verificación de consistencia con el código
| # | Afirmación del diseño | Evidencia (`archivo:línea`) | Estado |
|---|---|---|---|
### Advertencias para la implementación
```

7. Reportar al usuario el conteo por estado.

## No hace
No modifica código, no corrige el código para que coincida con el diseño, no indexa fuera de lo permitido en `CLAUDE.md`.
