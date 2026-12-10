# AgenteClaude

Agente de **arquitectura y desarrollo de software** para diseñar y mantener proyectos desde cero, con un flujo en dos fases y una frontera clara entre ellas:

| Fase | Quién | Qué produce |
|---|---|---|
| **Diseño** | El agente principal (orquestador y arquitecto) | Solo Markdown: `proposal.md` + `design.md` por cada *change* |
| **Implementación** | El subagente `developer` | Código real, tests ejecutados, `tasks.md` y `reporte.md` |

La frontera es el `design.md`: una vez cerrado, es el contrato que el developer implementa al pie de la letra. El arquitecto nunca escribe código de aplicación; el developer nunca edita el diseño.

**Stack base por defecto** (proyecto nuevo): Laravel (última major estable), PHP 8.6, y Vue 3 o React con TypeScript y Vite. Las versiones exactas se resuelven con el gestor de paquetes al hacer el setup, no se fijan aquí.

> Esta configuración es genérica: no contiene sistemas, direcciones, credenciales, usuarios ni rutas reales. Eso va solo en tu `.env` local, que nunca se sube a git.

---

## 1. Cómo funciona, en una pantalla

```
Tú: "quiero un sistema de reservas"
   │
   ▼
/disenar-spec            Paso 0: prepara el entorno e indexa el código (CodeGraph)
   │                     Clasifica → descompone en changes → te pide aprobar (una sola parada)
   ▼
Escribe openspec/changes/<change-id>/
   ├─ proposal.md        motivación, criterios de aceptación, issue, dependencias
   └─ design.md          BD · Backend · Frontend · Seguridad · Plan de pruebas · Consistencia
   │
   ▼  (tú revisas y apruebas)
/implementar-change <change-id>
   │
   ▼
Subagente developer      rama propia → código → tests ejecutados → reporte.md → commit
   │
   ▼
Tú: push, PR y despliegue   (el agente nunca hace push por su cuenta)
```

Piezas del repositorio:

| Ruta | Para qué sirve |
|---|---|
| `CLAUDE.md` | Las reglas del agente (se carga solo en cada sesión) |
| `.claude/agents/developer.md` | El subagente que implementa |
| `.claude/skills/` | Las skills: `disenar-spec`, `db-design`, `backend-design`, `frontend-design`, `desarrollo-seguro`, `plan-de-pruebas`, `verificar-consistencia`, `implementar-change`, `gestionar-issues`, `stack-laravel-vue`, `php-laravel-expert`, `react-expert` (+ `aspnet-expert` y `android-expert` para esos stacks) |
| `bin/cargar-env` | Carga del `.env` solo las variables que se piden |
| `.env.example` | Plantilla del `.env` local |
| `lecciones/LECCIONES.md` | Registro de aprendizajes de cada proyecto |
| `<proyecto>/` | **Cada proyecto va en su propia carpeta en la raíz de este repo**, como repo git independiente con su propio índice |

---

## 2. Requisitos

| Herramienta | Para qué | Cómo comprobar |
|---|---|---|
| **Git** | Clonar el agente y versionar los proyectos (ver Paso 0) | `git --version` |
| **Claude Code** *(opción A)* o **VS Code + GitHub Copilot** *(opción B)* | El cliente que ejecuta el agente | ver secciones 4 y 5 |
| **CodeGraph** | Grafo de código para consultar y verificar contra el código real | `codegraph --version` |
| **GitHub CLI (`gh`)** o `glab` | Crear y leer issues del tracker | `gh --version` |
| PHP 8.6, Composer, Node.js | Solo para **ejecutar** los proyectos generados | `php -v`, `composer -V`, `node -v` |

- **Opción A**: una **suscripción de Claude** (con ella inicias sesión en Claude Code).
- **Opción B**: una cuenta de GitHub con Copilot y, solo si quieres otros modelos, una clave de API del proveedor (DeepSeek u OpenAI).

### 2.1 Instalar VS Code y Claude Code en Windows

Haz esto **una sola vez por equipo**, antes de la sección 3. Usa PowerShell (no hace falta ejecutarlo como administrador).

#### Visual Studio Code
1. Comprueba si ya lo tienes: `code --version`.
2. Instálalo con una de estas dos vías:
   - **Con winget (recomendado):**
     ```powershell
     winget install --id Microsoft.VisualStudioCode -e
     ```
     Por defecto instala la versión de **usuario**, que no pide permisos de administrador y se actualiza sola.
   - **Manual:** descarga el instalador desde <https://code.visualstudio.com/download> y ábrelo. En el asistente deja marcadas las opciones *Añadir al PATH* y *Registrar Code como editor de archivos compatibles*.
3. Cierra y abre una terminal nueva, y verifica con `code --version`.
4. Abre VS Code. Para la **Opción B** (Copilot), instala desde el panel de extensiones (`Ctrl+Shift+X`) **GitHub Copilot** y **GitHub Copilot Chat**, y entra con tu cuenta de GitHub.

#### Git para Windows
Instálalo primero si no lo tienes (ver Paso 0 de la sección 3). Es necesario para clonar el agente, y Claude Code en Windows lo aprovecha para usar la herramienta Bash; sin Git usa PowerShell, con menos compatibilidad.

#### Claude Code
1. Comprueba si ya lo tienes: `claude --version`.
2. Instálalo con el instalador oficial nativo, desde PowerShell:
   ```powershell
   irm https://claude.ai/install.ps1 | iex
   ```
   *Alternativa:* `winget install Anthropic.ClaudeCode` (con winget las actualizaciones son manuales: repite el comando para actualizar).
3. **Cierra y abre una terminal nueva** y verifica: `claude --version`. Si Windows dice que no reconoce `claude`, añade al PATH de usuario la carpeta que mostró el instalador y abre otra terminal; si dudas, ejecuta `claude doctor` para diagnosticar.
4. Primer inicio: entra a la carpeta del agente y ejecuta `claude`. Se abre el navegador para **iniciar sesión con tu cuenta de suscripción de Claude**; al terminar, vuelves a la terminal ya autenticado.
5. *(Opcional)* Claude Code también se puede usar dentro de VS Code: abre la terminal integrada (`` Ctrl+` ``) en la carpeta del agente y ejecuta `claude`, o instala su extensión oficial desde el panel de extensiones.

Referencias oficiales: <https://code.visualstudio.com/docs/setup/windows> y <https://code.claude.com/docs/en/setup>. Los comandos de instalación pueden cambiar; ante un error, manda la documentación oficial.

---

## 3. Instalación desde cero (común a las dos opciones)

### Paso 0 — Instalar y configurar Git (si no lo tienes)
Git es lo primero: sin él no puedes clonar el agente ni el agente puede versionar tus proyectos.

**1. Comprobar si ya está instalado**
```bash
git --version
```
Si responde una versión (por ejemplo `git version 2.x`), salta al punto 3.

**2. Instalarlo**

| Sistema | Comando |
|---|---|
| Windows (PowerShell) | `winget install --id Git.Git -e --source winget` |
| Windows (manual) | Descargar el instalador desde <https://git-scm.com/downloads> y aceptar las opciones por defecto |
| Debian / Ubuntu | `sudo apt update && sudo apt install -y git` |
| Fedora / RHEL | `sudo dnf install -y git` |
| Arch | `sudo pacman -S git` |
| macOS | `xcode-select --install` o `brew install git` |

Después **cierra y abre una terminal nueva** (la ya abierta no ve el PATH actualizado) y repite `git --version`. En Windows, si sigue sin reconocerlo, Git queda normalmente en `C:\Program Files\Git\cmd\git.exe`.

**3. Decirle a Git quién eres** (una sola vez por equipo; sale en tus commits):
```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@ejemplo.com"
```

**4. Poder descargar y subir al repositorio.** Elige una vía:
- **GitHub CLI (recomendada):** instala `gh` (`winget install --id GitHub.cli -e` en Windows, o el gestor de paquetes de tu sistema), ejecuta `gh auth login` y sigue el asistente en el navegador. Deja Git autenticado para HTTPS.
- **Sin `gh`:** usa un *Personal Access Token* o una clave SSH de tu cuenta. El token nunca se escribe dentro de la URL del remoto ni en archivos versionados.

### Paso 1 — Clonar el repositorio del agente
Elige la carpeta donde quieres tener el agente (sin espacios en la ruta, y fuera de carpetas sincronizadas como OneDrive) y abre una terminal ahí:

```bash
# Con Git (HTTPS)
git clone <url-de-este-repositorio> AgenteClaude

# O con GitHub CLI
gh repo clone <usuario-u-organizacion>/<nombre-del-repositorio> AgenteClaude

cd AgenteClaude
git status        # debe decir: On branch main ... nothing to commit
```
Qué hace cada cosa: `clone` descarga todo el historial y deja la rama `main` lista; `cd` entra a la carpeta; `git status` confirma que quedó bien. Si el repositorio es privado, pide credenciales: completa antes el punto 4 del Paso 0. Para recibir mejoras futuras del agente: `git pull --ff-only`.

Esta carpeta *es* el agente. Siempre se abre el cliente (Claude Code o VS Code) **dentro de ella**, para que cargue `CLAUDE.md`, el subagente y las skills.

### Paso 2 — Crear tu `.env` local
```bash
cp .env.example .env        # Windows PowerShell: Copy-Item .env.example .env
```
Edita `.env`:
- `REPOS_CODIGO_ROOT` → ruta absoluta de esta misma carpeta (los proyectos viven en subcarpetas de ella). Con espacios, entre comillas dobles.
- `TRACKER_TOKEN` → token del tracker de issues (GitHub o GitLab) con el alcance mínimo. Opcional si autenticas `gh` con `gh auth login`.

El `.env` está en `.gitignore`: **nunca lo subas ni imprimas su contenido.**

### Paso 3 — Instalar CodeGraph
CodeGraph indexa tu código en un grafo local (nada sale de tu máquina) para que el agente consulte símbolos y llamadas en una sola pregunta, en lugar de leer archivo por archivo.

| Sistema | Comando |
|---|---|
| Windows (PowerShell) | `irm https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.ps1 \| iex` |
| Linux / macOS | `curl -fsSL https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.sh \| sh` |
| Con Node ya instalado | `npm i -g @colbymchenry/codegraph` |

Luego **abre una terminal nueva** (el instalador deja `codegraph` en el PATH, pero no cambia la terminal abierta) y verifica con `codegraph --version`. Para actualizar: `codegraph upgrade`.

### Paso 4 — Conectar CodeGraph al cliente
```bash
codegraph install
```
Detecta tus clientes (Claude Code, Cursor, Copilot en VS Code, etc.) y escribe la configuración del servidor MCP. **Este paso es el que conecta CodeGraph al agente**; instalar el CLI no basta, y `install` tampoco indexa nada.

### Paso 5 — Indexar (obligatorio)
Dentro de la carpeta de **cada proyecto** (no de la raíz del agente, que es solo Markdown):
```bash
cd <proyecto>
codegraph init        # crea .codegraph/ y construye el grafo completo
codegraph status      # confirma archivos, símbolos y aristas
```
Agrega `.codegraph/` al `.gitignore` del proyecto. El servidor MCP mantiene el índice al día; por terminal, `codegraph sync` tras cambiar código. En un proyecto nuevo sin código, se repite `codegraph init` tras el primer change de setup.

### Paso 6 (opcional) — Visor web del grafo
```bash
codegraph ui --help                    # ¿tu versión lo incluye?
CODEGRAPH_UI=1 codegraph ui --help     # PowerShell: $env:CODEGRAPH_UI=1
codegraph ui                           # abre el visor local (127.0.0.1, puerto 4747 o el siguiente libre)
```
Según el repositorio oficial el visor está en preparación y puede estar oculto en la versión publicada. Si tu versión no lo trae, el agente lo dice y sigue con el CLI y el MCP; no es imprescindible.

> El **Paso 0 de `/disenar-spec`** repite esta verificación automáticamente al empezar cada proyecto y te guía por lo que falte.

---

## 4. Opción A — Claude Code

### 4.1 Instalar y entrar
Instala Claude Code siguiendo la guía oficial de Anthropic, inicia sesión con tu cuenta de suscripción y abre la carpeta del agente:
```bash
cd AgenteClaude
claude
```
Dentro de la sesión:
- `/mcp` → `codegraph` debe aparecer **conectado**. Si da *timeout*, sal y vuelve a entrar (el MCP se carga al arrancar).
- Las skills aparecen al escribir `/`: `/disenar-spec`, `/implementar-change`, etc.
- El subagente `developer` se invoca solo desde `/implementar-change`.

### 4.2 Modelo y facturación
Claude Code se usa aquí **con tu suscripción de Claude** (inicias sesión con tu cuenta; no hace falta clave de API ni variables de entorno). Los modelos de otros proveedores (DeepSeek, OpenAI) **no se usan con Claude Code**: para eso está la Opción B, con VS Code y Copilot.

---

## 5. Opción B — VS Code + GitHub Copilot

VS Code puede leer las instrucciones, agentes y skills de este repo y permite traer tu propia clave de modelo (*Bring Your Own Key*). Los nombres de los ajustes cambian entre versiones: si no encuentras uno, búscalo por texto en Configuración y consulta la documentación de VS Code.

### 5.1 Abrir el agente
1. Instala VS Code y las extensiones **GitHub Copilot** y **GitHub Copilot Chat**; inicia sesión.
2. `Archivo → Abrir carpeta…` → la carpeta `AgenteClaude`.
3. Abre el chat y cambia a **modo Agente**.

### 5.2 Que VS Code cargue el agente y las skills
Hay dos formas; elige una.

**a) Abrir la carpeta del agente (la más simple).** VS Code lee, dentro de la carpeta abierta:

| Archivo | Uso |
|---|---|
| `.github/agents/orquestador.agent.md` | El agente orquestador (formato nativo de Copilot): aparece en el selector de agentes |
| `.claude/agents/developer.md` | El subagente developer (formato Claude, que VS Code reconoce) |
| `.claude/skills/*/SKILL.md` | Las skills (activa `chat.useAgentSkills` si tu versión lo pide) |
| `CLAUDE.md` | Las reglas; el orquestador las lee al iniciar |

**b) Instalación global (para usarlo desde cualquier proyecto).** Copia el agente y las skills a las carpetas de usuario y recarga la ventana (`Developer: Reload Window`):

```powershell
# Windows PowerShell, desde la carpeta AgenteClaude
Copy-Item .github\agents\orquestador.agent.md "$env:APPDATA\Code\User\agents\" -Force
Copy-Item .claude\skills\* "$env:USERPROFILE\.copilot\skills\" -Recurse -Force
```
```bash
# Linux / macOS (la carpeta de agentes de usuario depende de tu instalación de VS Code)
cp -r .claude/skills/* ~/.copilot/skills/
```
Con la instalación global, las reglas completas siguen viviendo en `CLAUDE.md` de este repo: ábrelo como carpeta de trabajo o copia `CLAUDE.md` a cada proyecto.

Para comprobarlo, elige el agente **Orquestador** y pregunta: *«¿Qué reglas y skills tienes cargadas?»*. Debe mencionar el flujo de diseño e implementación.

Instala CodeGraph y ejecuta `codegraph install` (Pasos 3-5): también configura Copilot en VS Code.

### 5.3 Traer tu propio modelo (clave de API): solo en VS Code
1. Abre el selector de modelos del chat → **Manage Models** (icono de engranaje) o la paleta de comandos → *Chat: Manage Language Models*.
2. Elige el proveedor, pega la clave y selecciona los modelos.

**OpenAI**: elige el proveedor *OpenAI* si aparece en tu versión; si no, usa *Custom Endpoint* (reemplaza al antiguo proveedor «OpenAI Compatible») con la URL base de la API de OpenAI y tu clave.

**DeepSeek**, dos caminos:
- **Extensión oficial de DeepSeek** para Copilot: instálala, ejecuta *DeepSeek: Set API Key* desde la paleta de comandos y elige el modelo en el selector. Conserva el modo agente, las herramientas, las skills y MCP.
- **Custom Endpoint** o una extensión comunitaria de endpoints compatibles con OpenAI, con la URL base y los modelos que indique DeepSeek.

Límites a tener en cuenta:
- En Copilot Business o Enterprise un administrador puede **deshabilitar** el uso de claves propias.
- Las claves quedan en el almacén seguro de VS Code; nunca las pongas en `settings.json` versionado.
- Los modelos de terceros varían en su soporte de herramientas: si el agente no puede usar CodeGraph o editar archivos, prueba con otro modelo.

---

## 6. Tu primer proyecto, paso a paso

### 6.1 Elegir el modo de trabajo
Lo primero que hace el agente es preguntarte qué quieres hacer:

| Opción | Cuándo | Qué pasa |
|---|---|---|
| **A. Demo rápida** | Quieres mostrar una idea (web, app, API) en poco tiempo | Se crea `demos/<nombre>/` **sin git ni repositorio**; escribe un `DEMO.md` de una página, tú lo apruebas y el developer lo construye y lo ejecuta. La carpeta `demos/` está ignorada por git |
| **B. Proyecto formal nuevo** | Proyecto real que quieres mantener | Se crea (o clona) el repositorio de GitHub — te pregunta visibilidad y confirma antes de crearlo — y sigue el flujo completo de diseño |
| **C. Continuar un proyecto existente** | Ya existe en GitHub | Te pide la **URL del repositorio**, lo clona dentro del agente y sigue el flujo completo en modo mantenimiento |

**El nombre:** si no lo indicas, el agente te propone tres candidatos en `kebab-case` (por ejemplo `reservas-gimnasio`), comprueba que no exista ya la carpeta ni el repositorio y te pide confirmarlo antes de crear nada.

Una demo que gusta se puede **promover** a proyecto formal: el agente la mueve, crea el repositorio (con tu confirmación) y usa el `DEMO.md` como punto de partida. Las demos usan solo datos ficticios y no se conectan a sistemas reales.


Ejemplo con un proyecto llamado `reservas`. Escribe estas instrucciones tal cual en el chat.

1. **Diseñar.** `/disenar-spec Quiero un sistema de reservas para un gimnasio` (en VS Code, pega la misma frase si no aparece el comando).
2. **Paso 0 (automático).** El agente verifica CodeGraph, te confirma que el código irá en `AgenteClaude/reservas/`, crea la carpeta, hace `git init` si lo apruebas e indexa.
3. **Issue.** Crea o lee la issue del tracker (una por diseño).
4. **Aprobación.** Te presenta cómo descompone el trabajo en *changes* de ≤ 30 minutos y sus supuestos, con hasta 4 preguntas juntas. Responde y aprueba. El primero es el setup: `reservas_0001`.
5. **Diseño escrito.** Revisa `reservas/openspec/changes/reservas_0001/proposal.md` y `design.md`. Si algo no te cuadra, pídele el cambio ahora; es más barato que arreglar código.
6. **Commit del diseño.** Queda en la rama del change. Haz tú el `push` si lo quieres remoto.
7. **Implementar.** `/implementar-change reservas_0001`. El developer crea la rama, escribe código y tests, **los ejecuta** y deja `reporte.md`.
8. **Revisar.** El agente contrasta lo que devolvió: tests reales, criterios cubiertos, desviaciones (si el error es de implementación vuelve al developer; si es del diseño, lo corrige el arquitecto).
9. **Repetir** con el siguiente change, en orden de dependencias, uno a la vez.
10. **Cerrar.** Haz push, abre el PR y despliega. Cuando esté desplegado, pídele archivar el change.

**Mantener un proyecto existente:** copia o clona el repo como subcarpeta de `AgenteClaude/`, ejecuta `codegraph init` dentro, y usa `/disenar-spec` con la issue o descripción de la mejora. Si es un incidente, el agente usa el *modo corrección*: un solo change con causa raíz verificada en el código y un caso que reproduce el bug.

---

## 7. Reglas de oro

- Todo entra por `/disenar-spec`; nada se codifica sin diseño, ni siquiera un fix de una línea.
- El agente **no hace push ni despliega** por su cuenta, y no ejecuta migraciones contra una base de datos viva.
- Un diseño a la vez por proyecto y un change a la vez en implementación.
- Secretos solo en el `.env` local o en variables de entorno; nunca en archivos versionados ni en la línea de comandos.
- Ante la duda de si algo existe en el código, se consulta el grafo y se lee el archivo; la ausencia en una búsqueda no prueba inexistencia.

---

## 8. Solución de problemas

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `codegraph: command not found` | Terminal abierta antes de instalar | Abrir una terminal nueva |
| `/mcp` muestra `codegraph` con *timeout* | El MCP se carga al arrancar | Salir y volver a abrir el cliente; si persiste, `codegraph install` otra vez |
| `Not initialized` en `codegraph status` | Falta indexar esa carpeta | `codegraph init` dentro del proyecto |
| `codegraph ui` dice que no está en esta versión | Visor aún no publicado | Probar con `CODEGRAPH_UI=1`; si no, usar CLI y MCP |
| El agente no ofrece `/disenar-spec` en VS Code | Skills no instaladas o carpeta equivocada | Abrir la carpeta del agente o instalar agente y skills a nivel usuario (sección 5.2) y recargar la ventana |
| Modelo propio no aparece en Copilot | Clave propia deshabilitada por política | Pedir al administrador que la habilite |
| `git pull` o `push` pide credenciales | Sin autenticar | `gh auth login`; usar un helper efímero, no poner el token en la URL |

---

## 9. Referencias

- CodeGraph: <https://github.com/colbymchenry/codegraph>
- DeepSeek con GitHub Copilot: <https://api-docs.deepseek.com/quick_start/agent_integrations/github_copilot>
- Modelos propios en VS Code: <https://code.visualstudio.com/docs/agent-customization/language-models>
- Agentes personalizados en VS Code: <https://code.visualstudio.com/docs/agent-customization/custom-agents>
- Agent Skills en VS Code: <https://code.visualstudio.com/docs/agent-customization/agent-skills>
