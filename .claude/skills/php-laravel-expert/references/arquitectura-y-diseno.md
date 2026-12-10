# Arquitectura y diseño en Laravel

## Principio rector
Empezar simple y **la convención del framework**; añadir capas solo cuando duele. Una arquitectura de más capas que el problema es deuda. SOLID como brújula, no como dogma.

## Capas recomendadas (de fuera hacia dentro)
| Capa | Responsabilidad | No debe |
|---|---|---|
| Ruta / Controller | Recibir la petición, delegar, devolver la respuesta | Contener reglas de negocio ni consultas |
| Form Request | Validar y autorizar la entrada | Ejecutar lógica de negocio |
| Action / Service | Un caso de uso (`CreateReservation`) con su transacción | Conocer HTTP (`Request`, `Response`) |
| Modelo / Query / Repository | Acceso a datos, relaciones, *scopes* | Orquestar casos de uso |
| Policy / Gate | Autorización por recurso y actor | Validar formato de datos |
| API Resource | Forma de la respuesta | Consultar la base de datos |
| Job / Listener / Notification | Trabajo diferido o reacción a un evento | Asumir que se ejecutan una sola vez (diseñar idempotencia) |

- **Actions** (una clase, un caso de uso, un método `handle`/`execute`) escalan mejor que servicios «dios» con decenas de métodos.
- **Repository** solo si hay una razón real (varias fuentes de datos, pruebas sin base de datos, consultas complejas reutilizadas). Eloquent ya es un repositorio; no envolverlo por inercia.
- **DTOs** (`readonly`) para cruzar fronteras: del Form Request al Action, o de una integración al dominio.
- **Value objects** para conceptos con reglas (`Money`, `Email`, `DateRange`).

## Modularidad
- Organizar por **dominio funcional** (`Reservations/`, `Billing/`), no solo por tipo técnico, cuando el proyecto crece; cada dominio expone una API pública pequeña (Actions, eventos) y oculta sus modelos.
- Dependencias hacia el dominio, no al revés: el dominio no importa clases de infraestructura (HTTP, colas concretas).
- Un módulo consume a otro por **su API pública o por eventos**, nunca copiando su lógica ni leyendo sus tablas directamente cuando existe un dueño.

## Patrones útiles en Laravel
- **Inyección de dependencias** por constructor; el contenedor resuelve interfaces enlazadas en un *Service Provider*. Evitar *service locator* (`app()` dentro de la lógica).
- **Eventos y listeners** para efectos secundarios desacoplados; **colas** para lo lento; cada listener/job idempotente y con política de reintentos.
- **Pipeline**/**Strategy** para variaciones de comportamiento en lugar de cadenas de `if`.
- **Máquinas de estado** explícitas (enum de estados + tabla de transiciones permitidas) en lugar de cambios libres de un campo `status`.
- **Outbox** o eventos tras el commit cuando un efecto externo debe ocurrir solo si la transacción se confirma.
- **Idempotencia** en endpoints de escritura expuestos a reintentos (clave de idempotencia) y en jobs.

## Diseño de API
- Recursos en plural y **URLs en kebab-case**; verbos HTTP correctos; códigos de estado precisos (201, 204, 404, 409, 422).
- Respuestas con **API Resources**; envoltorio y formato de errores consistentes en toda la API. Laravel 13 incorpora soporte de primera parte para JSON:API; evaluar si el proyecto lo necesita.
- Paginación en todo listado; filtros y orden con lista blanca de campos.
- **Versionar** (`/api/v1`) cuando haya clientes que no controlas; los cambios incompatibles requieren nueva versión.
- Contrato primero: lo que el diseño declara es lo que se implementa; no «mejorar» nombres o formas por cuenta propia.

## Modelo de datos
- Normalizar por defecto; desnormalizar con motivo medido. Claves foráneas e índices explícitos; restricciones en la base de datos además de en la aplicación.
- Evitar lógica de negocio en *triggers*; evitar polimorfismo cuando una tabla intermedia clara basta.
- Cambios de esquema compatibles hacia atrás en despliegues sin corte: agregar nullable → rellenar → endurecer → retirar lo viejo en otro despliegue.

## Antipatrones a evitar
Controladores y modelos «gordos»; servicios con nombre genérico (`Helper`, `Manager`, `Utils`); lógica en Blade o en rutas; consultas dentro de bucles; estado global; capas que solo reenvían llamadas; abstracciones anticipadas «por si acaso»; dependencias circulares entre módulos.
