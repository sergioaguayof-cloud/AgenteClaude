---
name: disenar-spec
description: Orquestador de la fase de diseño del Arquitecto. Recibe una solicitud (idealmente con la URL de su issue), la clasifica (mejora, incidente o proyecto nuevo), la descompone en changes ≤ 30 min, delega las secciones en sub-skills (db-design, backend-design, frontend-design, desarrollo-seguro, plan-de-pruebas), cierra con verificar-consistencia y commitea el diseño en rama propia. Usar al pedir "diseñar X", "nueva spec", "documentar requerimiento" o "mantener/mejorar Y". Aplica a proyectos desde cero y a mantenimiento.
---

# Skill: orquestador de diseño

Punto de entrada de la fase de diseño. Salida: `openspec/changes/<change-id>/{proposal.md,design.md}`. Nunca código de aplicación. El diseño cerrado es el contrato del developer.

Reglas globales: `CLAUDE.md` (Fases 0 y 0b, Rol 1, reglas de diseño). Stack por defecto: skill `stack-laravel-vue`.

## Sub-skills (escriben sobre el mismo `design.md`, en este orden)
`db-design` → `backend-design` → `frontend-design` → `desarrollo-seguro` (no bloqueante) → `plan-de-pruebas` (obligatoria) → `verificar-consistencia` (gate bloqueante). Invocadas desde aquí no commitean; solo anexan su sección.

Fuera de alcance: `tasks.md`, código, `openspec/archive/` y `openspec/specs/` (del developer), `openspec/modules/` (legacy).

## Modo de trabajo (se pregunta SIEMPRE antes de empezar)

Antes de cualquier otro paso, preguntar con `AskUserQuestion` (una sola pregunta, tres opciones):

| Opción | Qué es | Repositorio | Proceso |
|---|---|---|---|
| **A. Demo rápida** | Prototipo de web, app, API, etc. para mostrar una idea | **Ninguno**: carpeta local sin git | Flujo ligero (ver «Modo demo») |
| **B. Proyecto formal nuevo** | Proyecto desde cero con repositorio en GitHub | Se crea y se versiona | Flujo completo (Pasos 0 a 6) |
| **C. Continuar un proyecto existente** | Mejora o mantenimiento de algo ya en GitHub | Se **pide la URL del repo** y se clona | Flujo completo en modo mantenimiento |

Si la solicitud ya deja claro el modo (por ejemplo trae una URL de repo, o dice «demo»), decirlo en una línea y confirmar en lugar de volver a preguntar.

- **A. Demo**: pedir qué quiere mostrar y, si no dio nombre, resolverlo con «Nombre del proyecto o de la demo»; seguir «Modo demo». No crear issue, no `git init`, no remoto.
- **B. Formal**: resolver el nombre (ver «Nombre del proyecto o de la demo»); preguntar si el repositorio de GitHub ya existe (pedir su URL y clonarlo) o si se crea nuevo. Crear un repositorio es una acción hacia el exterior: **preguntar visibilidad (privado/público) y confirmar antes de `gh repo create`**. Luego, Paso 0 y flujo completo.
- **C. Existente**: **pedir la URL del repositorio de GitHub** (no inferirla). Con confirmación, clonarla en `<raíz-del-agente>/<repo>/` (`gh repo clone <usuario>/<repo>` o `git clone <url>`), leer su `README`/`CLAUDE.md`, y seguir con el Paso 0 y el flujo completo, respetando la convención del repo.

### Nombre del proyecto o de la demo
Todo proyecto o demo necesita un nombre antes de crear carpeta o repositorio. **Si el usuario no lo indicó, no inventarlo en silencio: preguntarlo y ayudarle a elegir.**
1. A partir de lo que describió, proponer **3 nombres candidatos** con `AskUserQuestion` (el usuario siempre puede escribir otro con «Otro»), indicando en una línea por qué cada uno.
2. Reglas del nombre: minúsculas, `kebab-case`, solo `[a-z0-9-]`, sin acentos ni espacios, 2 a 4 palabras, descriptivo del propósito (no del stack), sin fechas ni versiones. Ejemplos de forma: `reservas-gimnasio`, `panel-ventas`, `tablero-tareas`.
3. Verificar que no exista ya: en `<raíz>/` y `<raíz>/demos/` para carpetas, y con `gh repo view <usuario>/<nombre>` para repositorios de GitHub (opciones B y C). Si existe, avisar y proponer una variante (`-2`, o un sufijo descriptivo).
4. En la opción B el nombre del repositorio de GitHub es el mismo de la carpeta salvo que el usuario pida otro. En la opción C el nombre lo da el repo clonado.
5. Confirmar el nombre elegido en una línea antes de crear nada.

## Modo demo (opción A)

Objetivo: levantar rápido algo que se pueda ver y probar, sin burocracia y **sin dejar nada en un repositorio**.

- **Ubicación**: `<raíz-del-agente>/demos/<nombre>/`. La carpeta `demos/` está en el `.gitignore` del agente: nada de lo que viva ahí se versiona. **No** se ejecuta `git init`, no se crea issue ni rama, no se hace commit ni push.
- **Mini-diseño**: un único `DEMO.md` (≤ 1 página) con: qué se quiere mostrar, pantallas o endpoints principales, datos de ejemplo (ficticios) y 3–5 criterios de «listo». Se presenta al usuario y se espera su visto bueno en una sola parada. Sin `proposal.md`, sin `design.md` formal, sin plan de pruebas ni verificación de consistencia.
- **Tecnología**: lo más liviano que muestre la idea (HTML/CSS/JS estático, Vite + Vue o React, o el stack base Laravel + Vue/React si hace falta backend). Se declara la elección en el `DEMO.md`.
- **Implementación**: el subagente `developer` en su **modo demo** (ver `.claude/agents/developer.md`): construye, **ejecuta la demo** y entrega la instrucción exacta para verla (comando y URL local). Sin ramas, `tasks.md` ni `reporte.md`.
- **Datos**: solo ficticios; ningún secreto, credencial ni dato real. Una demo no se conecta a sistemas productivos.
- **CodeGraph**: opcional en demos; recomendarlo si la demo crece (`codegraph init` en su carpeta).
- **Promover a proyecto formal**: si la demo gusta, ofrecer convertirla (mover a `<raíz>/<proyecto>/`, `git init`, crear repo con confirmación y arrancar el flujo B con el `DEMO.md` como insumo del `proposal.md`).
- **Salvaguardas**: aunque no haya repo, siguen vigentes las reglas de seguridad (sin secretos en archivos, sin exponer la demo a internet sin que el usuario lo pida, sin despliegues por iniciativa propia).

## Flujo

### Paso 0 — Preparar el entorno (modos B y C; en modo demo solo 0.1, 0.2 y 0.6 si el usuario lo pide): ubicación del código, CodeGraph con interfaz web e indexado (gate bloqueante)
Se ejecuta **antes de cualquier otra cosa**, al iniciar el flujo en cada proyecto. Informar al usuario el inicio de la fase y explicarle cada paso que se ejecute. Fuente: repositorio oficial de CodeGraph (`colbymchenry/codegraph`). Todo lo que sigue es local; no se envía código a ningún servicio.

**0.1 Git y sincronizar.** Comprobar `git --version`. Si no está instalado, guiar al usuario (no instalar por iniciativa propia): Windows `winget install --id Git.Git -e --source winget`; Debian/Ubuntu `sudo apt install -y git`; Fedora `sudo dnf install -y git`; macOS `xcode-select --install`; abrir una terminal nueva y reverificar (en Windows puede estar en `C:\Program Files\Git\cmd\git.exe`). Verificar identidad (`git config user.name` y `user.email`; si faltan, pedirlos y configurarlos con `git config --global`) y autenticación (`gh auth login` o token/SSH). Si el agente aún no está clonado, indicar `git clone <url-del-repositorio> AgenteClaude` (o `gh repo clone <usuario>/<repositorio>`) y abrir el cliente dentro de esa carpeta. Con Git listo: `git pull --ff-only` del repo de trabajo (sin remoto: `git fetch` y avisar).

**0.2 Elegir dónde queda el código fuente.** (Demo: siempre `<raíz>/demos/<nombre>/`, sin repo.) **Decisión vigente del usuario: cada proyecto vive en su propia carpeta en la raíz de este repositorio del agente** (`<raíz-del-agente>/<proyecto>/`), y cada carpeta es un repo git independiente con su propio índice `.codegraph/`. `REPOS_CODIGO_ROOT` del `.env` local apunta a esa raíz. Proyecto nuevo: crear `<raíz>/<proyecto>/`, ejecutar `git init` dentro (con confirmación) y operar desde ahí. Solo si el `.env` no define la variable, o el usuario pide otra ubicación, se pregunta con `AskUserQuestion` ofreciendo opciones genéricas según el sistema:
- Windows: `C:\dev\<proyecto>` o `D:\proyectos\<proyecto>` (evitar rutas con espacios y carpetas sincronizadas como OneDrive).
- Linux: `~/dev/<proyecto>` o `/srv/<proyecto>`.
- Otra ruta (la escribe el usuario).
Crear la carpeta si no existe (con confirmación), y guardar la elección en el `.env` local como `REPOS_CODIGO_ROOT="<ruta>"` (el `.env` está ignorado por git; nunca se versiona). Un proyecto = una carpeta = un índice propio.

**0.3 Comprobar CodeGraph.** Ejecutar `codegraph --version` y `codegraph upgrade --check`.
- *No instalado*: explicar y, con confirmación, instalar. Opción sin Node: Windows PowerShell `irm https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.ps1 | iex`; Linux/macOS `curl -fsSL https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.sh | sh`. Con Node: `npm i -g @colbymchenry/codegraph`. El instalador deja `codegraph` en el PATH pero no cambia la terminal abierta: **abrir una terminal nueva**.
- *Instalado pero desactualizado*: `codegraph upgrade` (detecta cómo se instaló y actualiza en el lugar). Es un cambio en la máquina del usuario: pedir confirmación primero. Tras actualizar, reindexar los proyectos (`codegraph index`), porque versiones nuevas escriben aristas nuevas al indexar.
- *Al día*: seguir.

**0.4 Conectarlo al agente.** `codegraph install` (en terminal nueva) configura el servidor MCP en Claude Code; instalar el CLI no lo conecta por sí solo, y este comando tampoco indexa. Verificar con `/mcp` que `codegraph` aparece conectado; si da timeout, reiniciar la sesión y reintentar. Mientras tanto, el CLI (`codegraph explore "<consulta>"`) da el mismo resultado.

**0.5 Indexar el proyecto (obligatorio).** Desde la raíz del código elegido en 0.2: `codegraph init` (crea `.codegraph/` y construye el grafo completo en un solo paso; en proyecto nuevo sin archivos de código se repite tras el primer change de setup). Agregar `.codegraph/` al `.gitignore`. Comprobar con `codegraph status` (nº de archivos, símbolos y aristas). Sin índice válido no se sigue. Después el watcher del servidor MCP mantiene el grafo al día; por shell, `codegraph sync` tras cambiar código.

**0.6 Interfaz gráfica web.** La interfaz es `codegraph ui` (alias `codegraph web`): visor local de solo lectura con navegación de llamadores y llamados, mapa de módulos, pantallas, endpoints y flujos. Escucha solo en `127.0.0.1`, puerto 4747 o el siguiente libre. Según el repo oficial **está en preparación y puede estar oculta en versiones publicadas**, así que se verifica en lugar de suponerla:
1. Tras 0.3, ejecutar `codegraph ui --help`.
2. Si no existe, probar `CODEGRAPH_UI=1 codegraph ui --help` (PowerShell: `$env:CODEGRAPH_UI=1`).
3. Si existe: lanzarla desde la raíz del proyecto indexado, `codegraph ui` (o `codegraph ui <ruta>`; `--port <n>` fija el puerto, `--no-open` solo imprime la URL), y entregar la URL al usuario.
4. Si ninguna la expone, **decirlo sin rodeos** («la versión instalada no incluye la interfaz web») y seguir con el CLI y el MCP; no es motivo para detener el flujo, pero sí se informa y se deja anotado en `openspec/project.md`.

**0.7 Informar el resultado** en una línea: ubicación del código, versión de CodeGraph, índice (archivos/símbolos), MCP conectado (sí/no) e interfaz web (URL o no disponible).

**0.8 Contexto.** Con el grafo listo, toda búsqueda de código empieza por él (`CLAUDE.md` Fase 0b).

### Paso 1 — Issue y clasificación
1. Identificar el tracker con `git remote -v` (GitHub → `gh`, GitLab → `glab`/API). Skill `gestionar-issues`.
2. Si no hay issue, crearla (una por diseño; buscar duplicados por título antes). Si no hay CLI, pedírsela al usuario.
3. Clasificar sin preguntar, deduciendo del cuerpo (manda el cuerpo sobre el label):
   - **Proyecto nuevo**: no hay código; el primer change es el setup (`<funcionalidad>_0001`: estructura, stack, CI, auth base, migraciones iniciales).
   - **Mejora/mantenimiento**: flujo completo.
   - **Incidente**: modo corrección (un change; `proposal.md` con síntoma y causa raíz verificada `archivo:línea`; `design.md` con fix acotado y caso que reproduce el bug; plan de pruebas y verificación siguen obligatorios). Si el fix cambia un contrato, reclasificar a mejora y avisar.

### Paso 2 — Contexto
Leer `README`/`CLAUDE.md` del proyecto y `openspec/` (changes, archive, specs, `reporte.md` previos). Si falta `openspec/project.md`, crearlo (objetivo, stack con versiones resueltas, convenciones, estructura). Siguiente número libre `<NNNN>` según `changes/` y `archive/`.

### Paso 3 — Descomposición
Changes de ≤ 30 min de pipeline (implementar + probar + verificar), **fullstack** (BD + backend + frontend según haga falta), divididos por dominio funcional y no por capa, en orden topológico (`Depende de:`). Varios subproyectos: un change por subproyecto.

### Paso 4 — Plan y aprobación (parada única)
Presentar: descomposición, supuestos declarados y dudas reales agrupadas (hasta 4 preguntas). Esperar aprobación explícita antes de escribir el detalle. Resolver antes de preguntar (escalera en `CLAUDE.md`).

### Paso 5 — Escribir
Por change, en `openspec/changes/<change-id>/`:
- `proposal.md`: motivación, alcance, criterios de aceptación **verificables**, `## URL de issue`, `Depende de:`, `## Supuestos`.
- `design.md`: `## Base de datos`, `## Backend`, `## Frontend`, `## Seguridad`, `## Plan de pruebas`, `## Verificación de consistencia con el código`.
- Un `.md` ≤ 800 líneas; si pasa, dividir por dominio (`design-<dominio>.md`) con índice en `design.md`.

### Paso 6 — Gates y commit
1. `verificar-consistencia` sin BLOQUEANTES abiertos.
2. Invariante de `openspec/changes/`: solo carpetas `<change-id>`, `archive/` y un `README.md`; cada change con ambos archivos. Comprobar con:
   ```bash
   find openspec/changes -maxdepth 1 -type f -name '*.md' ! -name 'README.md'
   for d in openspec/changes/*/; do case "$d" in */archive/) continue;; esac; for f in proposal.md design.md; do [ -f "$d$f" ] || echo "FALTA: $d$f"; done; done
   ```
   (ambos deben salir vacíos)
3. Commit en la rama `<change-id>` (nunca a la principal): `git add` de rutas concretas, mensaje `<change-id>: <título>`, cuerpo por change y URL de la issue, revisar `git status` y `git diff --staged`. Sin push salvo pedido.
4. Actualizar la issue (lista de changes, enlaces) y preguntar a quién asignarla; no decidirlo.

### Cierre
Recordar: push pendiente del usuario; `/implementar-change <change-id>` para codificar; `/clear` para otro diseño. Un diseño a la vez por subproyecto.
