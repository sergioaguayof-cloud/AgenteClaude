# React con Laravel

Dos formas de integrar; la decisión queda en `openspec/project.md` desde el setup.

## A. Monolito con Inertia (por defecto en proyecto nuevo)
- El starter kit oficial de Laravel para React trae React 19, TypeScript, Inertia, Tailwind y shadcn/ui; **verificar la versión de Inertia que instala** (las guías pasan de una versión mayor a otra) y seguir su documentación.
- **Las páginas son componentes React** que reciben sus datos como *props* desde el controlador de Laravel. No hay capa de API REST separada ni gestión manual del token.
- Navegación con el `Link` y los helpers de Inertia (no `<a href>` para rutas internas); formularios con el *form helper* de Inertia, que ya maneja errores 422 por campo, estado `processing` y CSRF.
- **Entregar props mínimas**: pasar API Resources o arreglos acotados desde el backend, nunca modelos completos con campos sensibles; la autorización real vive en el servidor (Policies), el cliente solo oculta o deshabilita UI.
- Datos compartidos (usuario, permisos, mensajes *flash*) vía el *middleware* de Inertia; no volver a pedirlos por componente.
- **Visitas parciales y recarga selectiva** (`only`/`except`) para evitar traer todo en cada interacción; carga diferida de props pesadas.
- Rutas tipadas: si el proyecto usa generadores de rutas o de tipos, regenerarlos tras cambiar el backend en lugar de escribirlos a mano.

## B. API JSON + SPA separada
- Útil con varios clientes (web, móvil) o despliegues independientes.
- Autenticación de SPA con **Sanctum** (cookies `httpOnly` + CSRF) cuando comparten dominio; tokens solo para clientes que no pueden usar cookies.
- Cliente HTTP único con `VITE_API_URL`, `withCredentials` si hay cookies, manejo central de 401 (cerrar sesión) y 419 (renovar CSRF).
- **Contrato primero**: tipos de TypeScript derivados de los API Resources o de un esquema OpenAPI; si el backend cambia, cambian los tipos y fallan los tests, no producción.
- **CORS** con orígenes explícitos; desarrollo con proxy de Vite hacia el backend.
- Tras el login, obtener el usuario y sus permisos y guardarlos en una única fuente; las rutas protegidas leen de ahí.

## Comunes
- Errores de validación `422` de Laravel: mapear `errors` a los campos del formulario.
- Paginación de Laravel (`data`, `links`, `meta`) consumida tal cual por la tabla o el listado.
- Variables de entorno de Vite (`VITE_*`) para URLs y banderas; nada hardcodeado y ningún secreto.
- En producción, assets con **Vite** y manifiesto desde Laravel; revisar `npm run build` en el CI.
