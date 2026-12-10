# Norma del stack base (Laravel + PHP + Vue/React)

Piso cuando el repo no fija otra cosa. Precedencia: `design.md` > convención del repo > esta norma.

## PHP / Laravel
- `declare(strict_types=1);` en archivos nuevos; tipos de parámetros, retornos y propiedades siempre; `readonly` y enums donde aplique.
- Estilo con Pint (preset `laravel`); análisis estático con Larastan en un nivel que el repo ya cumpla (subir, no bajar).
- **Controllers delgados**: validar → delegar → responder. La lógica vive en Actions/Services; el acceso a datos en modelos/queries con scopes. Sin lógica de negocio en controllers, rutas ni vistas.
- **Validación** con Form Requests (autorización en `authorize()`, reglas en `rules()`); respuestas de API con API Resources y envoltorio consistente.
- **Autorización** con Policies/Gates; toda mutación autoriza antes de escribir; el actor sale de la sesión/token, nunca del body.
- **Eloquent**: `$fillable` explícito, relaciones tipadas, `with()` para evitar N+1, transacciones para escrituras múltiples, chunk/cursor en lotes grandes. SQL crudo solo con bindings.
- **Migraciones**: una por cambio, reversibles (`down`), con índices y claves foráneas explícitas; nunca editar una migración ya desplegada.
- **Colas/eventos/jobs**: idempotentes, con `tries`/`backoff`, y declarando qué pasa si fallan (los efectos posteriores al commit no se revierten).
- **Config**: `env()` solo dentro de `config/`; secretos solo en `.env`.
- **Errores**: excepciones de dominio con manejo central en el handler; nunca tragar excepciones ni exponer trazas.
- **Logs**: contexto estructurado, sin datos personales ni tokens.
- **HTTP externo**: `Http::` con `timeout()`, `retry()` acotado y manejo de error.

## Frontend (Vue 3 o React, TypeScript)
- TypeScript estricto; sin `any` salvo justificado. Componentes pequeños, con estado local mínimo y datos remotos en una capa de consulta/cache.
- Vue: Composition API con `<script setup>`; React: componentes funcionales y hooks.
- Cuatro estados remotos obligatorios más permisos: **vacío, cargando, con datos, error, sin permisos**.
- Acciones destructivas con confirmación; feedback visible de éxito y de error; nunca fallar en silencio.
- Configuración solo por variables de entorno de Vite (`VITE_*`); nada hardcodeado.
- Accesibilidad básica: etiquetas, foco, contraste, navegación por teclado. Tablas responsive.
- Formularios: validación en cliente espejo de la del servidor; el servidor manda.

## Seguridad mínima
Autenticación y autorización en toda ruta no pública; CSRF/CORS configurados; validación por lista blanca; escape de salida; subida de archivos con tipo y tamaño; límites de tasa en login y APIs públicas; dependencias auditadas (`composer audit`, `npm audit`).

## Pruebas
- Un test por caso del `## Plan de pruebas`, con el id del caso en el nombre.
- Feature tests con BD de pruebas (transacciones o `RefreshDatabase`); factories para datos.
- Unit tests para lógica pura; Vitest para composables/hooks y componentes; E2E solo si el repo ya lo tiene configurado.
- Correr la regresión del área tocada, no solo lo nuevo.

## Calidad antes de commitear
`pint --test`, análisis estático, tests, `vue-tsc`/`tsc --noEmit`, lint del front sobre archivos tocados y build del front.
