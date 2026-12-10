# Seguridad, rendimiento, pruebas y calidad

## Seguridad (OWASP ASVS / Top 10)
- **Autenticación**: usar los *starter kits* oficiales, Fortify o Sanctum; contraseñas con el *hasher* de Laravel (bcrypt/argon); limitar intentos (*rate limiting*); verificación de correo y recuperación seguras; MFA o *passkeys* donde el producto lo pida.
- **Autorización**: Policies/Gates en cada acción sobre un recurso; comprobar **pertenencia del recurso al actor** (anti-IDOR); el identificador del actor sale de la sesión o token, nunca del cuerpo de la petición.
- **Entrada**: validación por lista blanca; **mass assignment** controlado (`$fillable`, `validated()`); subida de archivos con `mimes`/`max`, nombre generado y almacenamiento fuera de la raíz pública.
- **Inyección**: Eloquent o *bindings*; nunca interpolar entrada en SQL ni en comandos de shell.
- **XSS/CSRF**: Blade escapa por defecto (`{{ }}`); evitar `{!! !!}` con entrada de usuario; CSRF activo en rutas web; SPA con Sanctum y cookies correctamente configuradas; **CORS** con orígenes explícitos.
- **Secretos**: solo `.env` y gestores de secretos; `APP_KEY` protegida; `.env` fuera del control de versiones; `APP_DEBUG=false` en producción.
- **Datos sensibles**: cifrar columnas que lo exijan (`encrypted` cast), no registrarlos en logs, minimizar su retención.
- **Cabeceras y transporte**: HTTPS obligatorio, cookies `secure`/`httpOnly`/`sameSite`, cabeceras de seguridad; proxies de confianza configurados.
- **Dependencias**: `composer audit` y `npm audit` en CI; fijar versiones con *lock files*.
- **Configuración de infraestructura** (puertos, TLS, firewall) se diseña como runbook; no es código de la aplicación.

## Rendimiento
- Medir antes de optimizar (Telescope, Debugbar o *query log* en desarrollo; APM en producción).
- Consultas: índices que respalden los filtros y órdenes reales; sin N+1; paginación; columnas necesarias; `EXPLAIN` en las consultas críticas.
- **Caché** (`Cache::remember`, etiquetas, bloqueos atómicos) con claves y TTL explícitos e invalidación pensada; caché de configuración, rutas, vistas y eventos en el despliegue (`php artisan optimize`).
- Trabajo pesado a **colas**; respuestas largas por *streaming* o descarga asíncrona.
- **OPcache** activo en producción; **Octane** solo cuando se entienden sus implicaciones (estado compartido entre peticiones).
- Evitar cargar colecciones enormes en memoria: `lazy`, `cursor`, `chunk`.

## Pruebas
- **Pirámide**: muchas pruebas unitarias de lógica pura, pruebas de *feature* para contratos HTTP y flujos, pocas E2E. Framework: **Pest** (o PHPUnit si el repo lo usa).
- Un test por **caso del plan de pruebas**, con el identificador del caso en el nombre y **datos literales**.
- Cubrir siempre: camino feliz, validaciones, sin autenticar (401), sin permiso (403), recurso ajeno (403/404), transiciones de estado no permitidas, duplicados y límites.
- Base de datos de pruebas aislada (`RefreshDatabase`/transacciones); **factories** para datos; `Http::fake()`, `Queue::fake()`, `Event::fake()`, `Mail::fake()` para fronteras externas.
- Probar efectos tras el commit y su fallo; probar idempotencia de jobs y reintentos.
- Pruebas deterministas: congelar el tiempo (`Carbon::setTestNow`), sin dependencias de orden ni de red.
- **Regresión**: ejecutar la suite del área tocada, no solo lo nuevo. Un test que no se ejecutó no cuenta.

## Calidad y entrega
- **Pint** (formato), **Larastan/PHPStan** (análisis estático, subir el nivel gradualmente), **Rector** opcional para migraciones de código.
- **CI** que ejecute formato, análisis estático, pruebas y auditoría de dependencias en cada cambio.
- Entorno reproducible (Docker/Sail o equivalente); `.env.example` actualizado; migraciones aplicadas por el proceso de despliegue, no a mano.
- Despliegue: `composer install --no-dev --optimize-autoloader`, `php artisan optimize`, migraciones con `--force` en el pipeline, colas reiniciadas (`queue:restart`), **rollback** pensado.
- Observabilidad: logs estructurados, métricas y alertas; *health checks*.
