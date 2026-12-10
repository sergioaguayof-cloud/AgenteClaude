---
name: db-design
description: Sub-skill de diseño de base de datos del Arquitecto. Escribe la sección `## Base de datos` del `design.md` (ER en Mermaid y detalle por tabla) y define las migraciones como especificación (columnas, tipos, índices, claves, reversibilidad). Motores MySQL/MariaDB y PostgreSQL con Laravel. Usar al diseñar tablas, columnas, relaciones o índices.
---

# Skill: diseño de base de datos

Escribe `## Base de datos` del `design.md` del change. Salida Markdown; **el archivo de migración lo escribe el developer** a partir de esta especificación. Nunca ejecuta migraciones.

## Reutilizar primero
Antes de proponer una tabla: buscar en el esquema, modelos y migraciones existentes (grafo primero). Preferir sumar una columna a crear una tabla paralela. Si se crea, explicar por qué lo existente no sirve con evidencia (`archivo:línea`). Respetar el dueño de cada tabla: quien solo la lee no la modifica.

## Contenido de la sección
1. **Diagrama** `erDiagram` de Mermaid con las tablas tocadas y sus relaciones.
2. **Detalle por tabla**: nombre (plural, `snake_case`), columnas con tipo, nulabilidad, valor por defecto y propósito; claves primarias y foráneas con acción `ON DELETE/UPDATE`; índices únicos y compuestos con su consulta que los justifica; restricciones (`CHECK`, únicos).
3. **Convenciones**: `id` autoincremental o UUID/ULID (decisión única del proyecto), `created_at`/`updated_at`, borrado lógico (`deleted_at`) solo si el dominio lo exige, montos en enteros o `decimal` (nunca `float`), fechas en UTC, enums como tabla o `string` con `CHECK`.
4. **Migración**: orden de las migraciones, reversibilidad (`down`), datos existentes (backfill), compatibilidad hacia atrás durante el despliegue (agregar nullable → rellenar → endurecer), volumen estimado y bloqueos.
5. **Auditoría/vigencia** si el dominio lo requiere (quién, cuándo, valor anterior).

## Guía por motor
- **MySQL/MariaDB**: `utf8mb4`, motor InnoDB, índices cortos en `varchar`, cuidado con `ALTER` en tablas grandes.
- **PostgreSQL**: `timestamptz`, `jsonb` con índice GIN si se consulta, índices parciales, secuencias o identidad.
- Común: nombres de índices y claves explícitos; sin lógica de negocio en triggers.

## No hace
No escribe modelos Eloquent, factories ni seeders (developer), no ejecuta SQL contra una BD viva, no rediseña tablas ajenas.
