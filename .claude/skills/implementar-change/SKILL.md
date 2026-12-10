---
name: implementar-change
description: Punto de entrada de la fase de implementación. Toma un change ya diseñado (`openspec/changes/<change-id>/`), resuelve contexto, estado de la issue, dependencias y repos, delega en el subagente `developer` y contrasta su devolución (tests reales, criterios cubiertos, desviaciones clasificadas). Usar al pedir "implementar <change-id>", "aplicar el diseño" o "codificar esto".
---

# Skill: implementar un change diseñado

No escribe código: orquesta y delega en el subagente `developer` (`.claude/agents/developer.md`). Un change a la vez, en orden de dependencias.

## Selector
`<change-id>`, ruta del change, `--ultimo` (mayor correlativo no archivado) o `--sesion` (los diseñados en esta sesión). Sin argumento: listar changes con su estado y preguntar cuál.

## Pasos
1. **Resolver el change**: confirmar `proposal.md` y `design.md`. Si está en `archive/`, ya se desplegó: pedir confirmación.
2. **Estado de la issue** (skill `gestionar-issues`): aprobado = camino normal; en curso, en pausa o cerrada exigen confirmación; sin issue se declara en el reporte; si el tracker no responde, seguir diciéndolo.
3. **Dependencias** (`Depende de:`): una no implementada detiene y propone implementarla antes; varios changes se ordenan topológicamente y se confirma el orden.
4. **Repos y frescura**: identificar los repos que el diseño modifica y verificar que estén clonados; si falta uno, pedírselo al usuario. Sincronizar solo esos. Crear `.codegraph/` si falta (`codegraph init`).
5. **Delegar** una invocación del developer por change, pasándole: ruta del change, rutas de los repos, rama principal, estado de issue y dependencias, lo ya verificado, y la regla de grafo primero (`CLAUDE.md` Fase 0b).
6. **Contrastar la devolución**:
   - Exigir la salida real de los tests, no la afirmación.
   - Cada criterio de aceptación con código y test.
   - `## Seguridad` del `reporte.md` presente; una casilla incumplida no bloquea.
   - Clasificar cada desviación: **error de implementación** → vuelve al developer; **error del diseño** → lo corrige el arquitecto en el `design.md`.
7. **Cierre**: change, repos/ramas/hash, archivos por capa, tests corridos y pasados, desviaciones. Pendientes del usuario: push, PR/MR y despliegue. El archivado (FASE 10) lo hace el developer tras desplegar, a pedido.

## No hace
No escribe código, no edita `proposal.md` ni `design.md`, no pushea, no despliega, no archiva.
