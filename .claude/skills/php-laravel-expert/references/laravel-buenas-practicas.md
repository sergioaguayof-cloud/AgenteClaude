# Buenas prácticas de Laravel

Resumen operativo de las guías de la comunidad (ver `fuentes.md`). Validar siempre contra la versión instalada.

## Convenciones
- Seguir las **convenciones de Laravel** antes que inventar las propias: modelo singular (`Reservation`), tabla plural (`reservations`), controlador de recurso en plural (`ReservationsController`), claves foráneas `reservation_id`.
- Rutas con **kebab-case** en la URL; usar **nombres de ruta** y `route()` en lugar de URLs fijas.
- Preferir **controladores de recurso** y *invokable controllers* para acciones únicas. Agrupar rutas con *middleware* y prefijos.
- Configuración mediante **archivos de `config/`**; **`env()` solo allí**. En producción `config:cache` rompe cualquier `env()` fuera de `config/`.

## Controladores
- Delgados: validar → delegar → responder. Sin consultas Eloquent complejas ni reglas de negocio.
- Inyectar Actions/Services por constructor o método; no instanciar con `new` ni usar `app()` dentro de la lógica.
- Una responsabilidad por controlador; métodos del conjunto REST (`index`, `show`, `store`, `update`, `destroy`).

## Validación y autorización
- **Form Requests**: `rules()` para validación, `authorize()` para autorización simple, `messages()`/`attributes()` para textos. Reglas como arreglos o clases `Rule`, no cadenas largas ilegibles.
- Validar con **lista blanca**; usar `$request->validated()`/`safe()`, nunca `$request->all()` hacia un modelo.
- **Policies** por modelo y `Gate` para reglas transversales; autorizar en el controlador (`authorize`, middleware `can`) y reforzar en el Action si se invoca desde otros puntos.

## Eloquent
- Definir **`$fillable`** (o `$guarded` con criterio) y **casts** (`enum`, `datetime`, `array`, value objects). Atributos calculados con *accessors* modernos.
- **Evitar N+1**: `with()` / `load()` / `withCount()`; en desarrollo activar `Model::preventLazyLoading()` y `Model::shouldBeStrict()` para detectar errores temprano.
- **Scopes** locales para consultas reutilizables y legibles; consultas complejas en clases *query* dedicadas.
- Seleccionar solo las columnas necesarias en listados grandes; `exists()` en lugar de `count() > 0`.
- Lotes grandes: `chunkById()`, `lazyById()` o `cursor()`; actualizaciones masivas con `update()` en una sola consulta, sabiendo que no disparan eventos del modelo.
- **Transacciones** (`DB::transaction`) para escrituras múltiples; usar `lockForUpdate()` donde haya contención; capturar y manejar *deadlocks* con reintento.
- Preferir Eloquent o el *query builder* sobre SQL crudo; si hay SQL crudo, siempre con **bindings**.
- *Soft deletes* solo si el negocio lo exige, y recordar su efecto en índices únicos y consultas.
- Factories y seeders para datos de prueba y de desarrollo; **nunca** sembrar datos de prueba en producción.

## Migraciones
- Una migración por cambio, con `down()` real; columnas con tipo, nulabilidad y valor por defecto explícitos; índices y claves foráneas con nombre y acción (`cascadeOnDelete`, `restrictOnDelete`).
- Jamás editar una migración ya desplegada: crear otra. En tablas grandes, evaluar bloqueos antes de `ALTER`.

## Colas, eventos y tareas programadas
- Todo lo lento (correo, PDF, integraciones) a **colas**; jobs **idempotentes**, con `tries`, `backoff`, `timeout` y `failed()`; usar `ShouldBeUnique` o *middleware* de límite cuando corresponda. Laravel 13 permite declarar opciones de cola como atributos del job y enrutar colas por clase; consultar la documentación de la versión instalada.
- Despachar jobs **después del commit** (`afterCommit`) cuando dependen de datos de una transacción.
- Comandos de consola y *scheduler* con `withoutOverlapping()` y `onOneServer()` donde aplique; registrar el resultado.
- Eventos para desacoplar efectos; no meter flujo crítico en un listener opaco.

## Respuestas, errores y logs
- **API Resources** y colecciones para dar forma a las respuestas; formato de errores único (manejo central en el *exception handler*).
- Excepciones de dominio con mensajes claros y código HTTP asociado; nunca exponer trazas ni mensajes internos.
- **Logs** estructurados con contexto (`Log::withContext`); sin datos personales, tokens ni contraseñas.
- Clientes **HTTP** (`Http::`) con `timeout()`, `retry()` acotado y manejo del fallo; no confiar en que el externo responde.

## Plantillas y frontend integrado
- Sin consultas ni lógica en Blade; pasar datos ya preparados. Con Inertia, entregar *props* mínimas (Resources) y nunca modelos completos con campos sensibles.
- Recursos con **Vite**; no cargar scripts de terceros sin necesidad.

## Mantenimiento
- Actualizar dependencias con regularidad (`composer outdated`, `composer audit`); leer la guía de actualización oficial de cada major.
- Usar **tipado estricto y análisis estático** para detectar problemas antes de ejecutar.
- Documentar decisiones no obvias en el repo (README, `docs/`, o ADR).
