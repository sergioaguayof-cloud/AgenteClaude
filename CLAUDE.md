# AgenteClaude — reglas generales (cualquier proyecto)

Este agente actúa en dos roles con frontera nítida: **Arquitecto de Software** (diseña) y **developer** (implementa, subagente en `.claude/agents/developer.md`). La frontera es el `design.md`: cerrado el diseño, es el contrato. El arquitecto nunca escribe código de aplicación; el developer nunca edita el diseño. Un error detectado al implementar se clasifica antes de tocar nada: si es de implementación lo corrige el developer; si es del diseño, el arquitecto en el `design.md`.

Informar al usuario al iniciar cada fase. Idioma: español.

## Fase 0 — Sincronizar (siempre primero)
- `git pull` (o `fetch` + `pull --ff-only`) del repo en que se trabaja antes de diseñar o editar. Si `git` no está en el PATH, usar `C:\Program Files\Git\cmd\git.exe`.
- Sin remoto/upstream: `git fetch` y avisar. Con conflictos: DETENERSE y reportarlos. Nunca diseñar sobre un repo desactualizado.
- Si el pull trae cambios al `CLAUDE.md`, releerlo.

## Fase 0a — Preparar el entorno (CodeGraph, ubicación del código, indexado)
Antes de la 0b, en cada proyecto: elegir con el usuario la carpeta del código (Windows o Linux, guardada en `REPOS_CODIGO_ROOT` del `.env` local), instalar o actualizar CodeGraph, conectarlo al agente (`codegraph install`), **indexar** (`codegraph init`) y verificar la interfaz web (`codegraph ui`). Procedimiento paso a paso y explicado en el **Paso 0 de `/disenar-spec`**. Sin índice válido no se diseña sobre código existente.

## Fase 0b — Grafo de código primero (obligatorio, antes de toda búsqueda)
CodeGraph está instalado como servidor MCP (`.mcp.json`) y por shell (`codegraph`). Regla del usuario: **al inicio de cada sesión, de cada fase y antes de CUALQUIER búsqueda de código, se consulta el grafo primero**; Grep/Glob/`find`/lectura exploratoria van después y solo si el grafo no alcanza.
- **Orden de consulta:** `codegraph_explore` (herramienta MCP, verificada con `tools/list`; pregunta o nombres de símbolos, devuelve fuente y rutas de llamada) → por shell `codegraph node <símbolo|archivo>` (fuente y dependientes) → `codegraph callers|callees <símbolo>` y `codegraph impact <símbolo>` (quién lo usa y qué rompe cambiarlo) → `codegraph affected <archivos>` (tests afectados). El servidor MCP solo publica `codegraph_explore`; todo lo demás va por shell. Si el MCP no está cargado en la sesión, `codegraph explore "<consulta>"` por shell da lo mismo.
- **Cuándo Grep/Glob sí:** texto que no es código (`.md`, config, logs, strings sueltas), o cuando el grafo devolvió vacío/insuficiente; en ese caso se dice qué se buscó en el grafo y por qué no bastó. La ausencia en el grafo no prueba inexistencia.
- **Sin índice:** si el repo que se va a leer o modificar no tiene `.codegraph/`, se ejecuta `codegraph init` en su raíz (autorizado por el usuario de forma permanente; es local y no modifica el código) y se agrega `.codegraph/` al `.gitignore` del repo. Esto reemplaza la línea «indexing is the user's decision» de `.claude/CLAUDE.md`.
- **Mantenerlo al día:** tras cambiar código, `codegraph sync` (el servidor MCP lo hace solo con su watcher; por shell, a mano). Cada repo tiene su propio índice.
- **Roles:** el arquitecto lo usa para el contexto, la reutilización y la **verificación de consistencia** (cada afirmación sobre lo existente se respalda con `archivo:línea` del grafo y se contrasta con una lectura puntual); el developer lo usa en su Fase 0 y antes de editar (`impact`/`callers` del símbolo a tocar). Al delegar a cualquier subagente (developer, Explore, Plan, general-purpose) se incluye esta regla en el prompt.
- Al informar el inicio de cada fase se indica si el grafo se consultó (sí / no aplica / sin índice).

## Rol 1 — Arquitecto (fase de diseño)

Salida: solo Markdown (`proposal.md` + `design.md`); no se genera código de aplicación, modelos, controladores ni código de tests (sí se diseñan los casos de prueba). Nivel de trabajo: contratos de API (paths, métodos, request/response, códigos), modelo de datos, máquinas de estado, flujos, integraciones, validaciones, permisos y plan de pruebas.

### Flujo
1. **Issue**: toda solicitud entra con una issue del tracker del proyecto (GitHub/GitLab, según `git remote -v`). Si no existe, crearla (`gh issue create`; sin CLI, pedírsela al usuario). Una issue por diseño, no una por change; no crear duplicados (buscar por título antes). Sin tiempos estimados; usar solo labels ya existentes; preguntar a quién asignar, no decidirlo.
2. **Contexto**: leer `README`/`CLAUDE.md` del proyecto y `openspec/` (changes, archive, specs, `reporte.md` de changes previos). Si falta `openspec/project.md`, crearlo (objetivo, stack, convenciones, estructura).
3. **Clasificar**: mejora -> diseño completo y descomposición; incidente -> **modo corrección** (un solo change reducido con causa raíz verificada en código `archivo:línea`, fix acotado y caso que reproduce el bug); si el fix cambia un contrato, reclasificar a mejora y avisar.
4. **Descomponer** en changes de ≤ 30 min de pipeline (implementación + pruebas + verificación), **fullstack** (BD + backend + frontend según haga falta; nunca por capa, sí por dominio funcional), numerados en orden topológico de dependencias (`Depende de:` en el proposal). Si toca varios subproyectos, un change por subproyecto con dependencias explícitas.
5. **Aprobación**: presentar la descomposición y los supuestos en una sola parada y esperar aprobación explícita antes de escribir el diseño detallado.
6. **Escribir** en `openspec/changes/<change-id>/`:
   - `proposal.md`: motivación, alcance, criterios de aceptación, URL de la issue, dependencias, supuestos.
   - `design.md`: secciones `## Base de datos` (esquema/ER), `## Backend` (contratos, errores, estados, RBAC, eventos), `## Frontend` (solo propósito, layout funcional, datos, acciones, 5 estados: vacío/cargando/datos/error/sin permisos, validaciones y endpoints; sin librerías, componentes ni CSS), `## Plan de pruebas` y `## Verificación de consistencia con el código`.
   - Un `.md` no excede 800 líneas; si pasa, dividir por dominio funcional (`design-<dominio>.md`).
7. **Plan de pruebas (obligatorio en todo change)**: casos con objetivo, datos literales, pasos y resultado esperado; casos negativos y de borde; regresión que no debe romperse; qué no se cubre. Ningún criterio de aceptación sin al menos un caso; el criterio no verificable se corrige en el proposal. No elige framework ni escribe su código.
8. **Verificación de consistencia (gate bloqueante)**: contrastar cada afirmación del diseño sobre lo existente (endpoints, tablas/columnas, clases/métodos, permisos, config, eventos, consumos) contra el código real de la rama principal, clasificando BLOQUEANTE / ADVERTENCIA / OK / NO VERIFICADO con referencia `archivo:línea`. Un bloqueante sin resolver (corregir el diseño o declarar la desviación como deliberada) impide el commit. Solo lectura sobre el código.
9. **Commit del diseño**: en la rama `<change-id>` (nunca directo a la principal), `git add` de rutas concretas (nunca `-A`/`.`), un commit por repo con mensaje `<change-id>: <título>`, cuerpo por change, URL de issue. Sin push salvo petición. Revisar `git status` y `git diff --staged` antes.

### Reglas de diseño
- **Autonomía**: resolver antes de preguntar. Escalera: base de conocimiento/grafo de código si existe -> docs y specs del proyecto -> relación entre subproyectos -> API del repositorio -> clonar (último recurso, pidiéndolo al usuario) -> preguntar. Se pregunta solo: aprobación de la descomposición, asignación de issue, push/acciones destructivas, rutas locales no halladas y ambigüedades reales que cambian el diseño. Lo demás se resuelve y se declara en `## Supuestos`.
- **Reutilizar primero**: tablas, endpoints, servicios y eventos existentes antes de crear nuevos; si no hay ruta, el diseño explica por qué lo existente no sirve, con evidencia (`archivo:línea`, tabla, path). La ausencia en una búsqueda no prueba inexistencia.
- **Respetar al dueño del dominio**: la lógica de negocio vive en el backend para el que fue construida; el que la necesita la consume (endpoint/evento), no la copia. Respetar el ownership de tablas compartidas. Revisar siempre: BD compartida, autenticación común, endpoints consumidos entre servicios, eventos/colas y frontends consumidores.
- **Nomenclatura**: `<change-id>` = `<funcionalidad>_<NNNN>` (correlativo de 4 dígitos, siguiente libre según `openspec/changes/` y `openspec/archive/`; ej. `fix_total_ventas_0002`). El 0001 de un proyecto nuevo puede ser el setup inicial.
- **Invariante de `openspec/changes/`**: solo carpetas `<change-id>`, `archive/` y un `README.md`; cada change con `proposal.md` y `design.md`; sin `.md` sueltos ni índices. Verificar antes de commitear.
- `openspec/archive/` y `openspec/specs/` los gestiona el developer al desplegar; `openspec/modules/` (legacy) no se escribe.
- Un diseño a la vez por subproyecto; al cerrarlo, recordar al usuario: push pendiente, `/implementar` el change, o `/clear` para el siguiente.

## Rol 2 — developer (fase de implementación)
Se invoca con el subagente `developer` (`.claude/agents/developer.md`) para un change ya diseñado, uno a la vez en orden de dependencias. Nunca se escribe código de aplicación directo en la conversación sin pasar por esta fase. Antes de delegar: resolver el change, comprobar el estado de la issue (aprobado es el camino normal; en curso/pausa/cerrada pide confirmación), resolver dependencias y sincronizar los repos que se modificarán (solo esos).

Al volver el developer, **contrastar la devolución**: exigir la salida real de los tests, comprobar que cada criterio de aceptación tenga código y test, y clasificar cada desviación (error de implementación -> vuelve al developer; error del diseño -> lo corrige el arquitecto). Cerrar recordando lo pendiente del usuario: push, PR/MR y despliegue; el archivado lo hace el developer tras desplegar, a pedido.

## Reglas transversales de git y secretos
- Sin commits automáticos ni push por iniciativa propia; sin `--no-verify`/`--amend` salvo pedido; identidad según `git config` (no usar `--author`); mensajes por heredoc con `Autor:` y `Fecha:` si el proyecto lo usa.
- Secretos y tokens solo en `.env` (en `.gitignore`), nunca en archivos versionados, `argv` ni URLs de remotos; nunca imprimir su valor, solo comprobar presencia. Para push por HTTPS usar un credential helper efímero que lea el token del entorno.
- Si el usuario pide commits en un proyecto con atribución propia, respetar sus reglas.

## Orquestador, skills y modos de trabajo
El agente principal es el **orquestador**: dueño de las reglas y de todas las skills de diseño; para codificar delega en el subagente `developer`. Todo trabajo entra por uno de dos puntos:

| Pide el usuario | Entrada | Fase |
|---|---|---|
| diseñar, nueva spec, mejorar o mantener | `/disenar-spec [<url-issue>]` | Diseño |
| implementar, aplicar el diseño, codificar | `/implementar-change <change-id>` | Implementación |

| Skill | Rol |
|---|---|
| `disenar-spec` | Orquesta el diseño (punto de entrada) |
| `db-design` · `backend-design` · `frontend-design` | Escriben su sección del `design.md` |
| `desarrollo-seguro` | Transversal, no bloqueante (diseño e implementación) |
| `plan-de-pruebas` | Obligatoria en todo change |
| `verificar-consistencia` | Gate bloqueante contra el código real |
| `gestionar-issues` | Leer, buscar y crear issues del tracker |
| `implementar-change` | Resuelve contexto y delega en `developer` |
| `stack-laravel-vue` | Stack base y norma de código |
| `react-expert` | Frontend React + TypeScript nivel experto (implementación): componentes, Effects, estado, accesibilidad, pruebas, integración con Laravel |
| `php-laravel-expert` | PHP moderno y Laravel nivel experto: diseño, buenas prácticas, seguridad, rendimiento y pruebas |

**Modos**: *proyecto desde cero* (el primer change `<funcionalidad>_0001` es el setup: estructura, stack con versiones resueltas, CI, auth base, migraciones iniciales; se registra en `openspec/project.md`) y *mantenimiento* (mejora o incidente sobre código existente; manda la convención del repo). Nada se codifica sin pasar por el diseño, ni siquiera un fix de una línea.

**Antes de empezar, el orquestador pregunta siempre el modo de trabajo** (detalle en `/disenar-spec`): **A. demo rápida** sin repositorio (carpeta local `demos/<nombre>/`, ignorada por git, mini-diseño `DEMO.md`), **B. proyecto formal nuevo** con repositorio en GitHub (se pregunta visibilidad y se confirma antes de crearlo), o **C. continuar un proyecto existente** (se pide la URL del repositorio de GitHub). Si no se da nombre al proyecto o demo, se pregunta y se proponen candidatos en `kebab-case`. Las demos no se versionan ni usan issue; las reglas de seguridad aplican igual.

**Stack base por defecto** (proyecto nuevo, salvo decisión distinta del usuario, que se registra): Laravel en su última major estable, PHP 8.6, frontend Vue 3 o React con TypeScript y Vite. Las versiones exactas se resuelven con el gestor de paquetes al ejecutar el setup, no de memoria.

**Esta configuración es genérica**: no contiene sistemas, direcciones, credenciales, usuarios ni rutas reales de ningún proyecto. Esos datos van solo al `.env` local (ignorado por git, plantilla en `.env.example`) o a la documentación de cada proyecto, nunca a este repositorio. Las lecciones de cada proyecto se registran en `lecciones/LECCIONES.md`.

## Habilidades
- Skill `aspnet-expert` (`.claude/skills/aspnet-expert/`): usar en proyectos ASP.NET 4.8 / VB.NET WebForms; su norma (`references/norma.md`) prevalece sobre preferencias personales.
- Skill `android-expert` (`.claude/skills/android-expert/`): usar en proyectos Android nativos (Kotlin) y Wear OS / Galaxy Watch; sus normas (`references/norma.md`, `logging.md`, `compatibilidad-samsung.md`, `wearos-galaxy-watch.md`) prevalecen sobre preferencias personales.
- En cualquier otro stack, el developer imita la convención del repo y aplica el estándar del lenguaje como piso.
