# Fuentes de las buenas prácticas

Las referencias de esta skill resumen guías públicas. Ante cualquier duda, manda la **documentación oficial de la versión instalada**; las guías de la comunidad pueden quedar desactualizadas.

| Tema | Fuente |
|---|---|
| Framework (oficial, por versión) | Documentación de Laravel — <https://laravel.com/docs> |
| Notas de versión y requisitos | <https://laravel.com/docs/13.x/releases> (Laravel 13 requiere PHP 8.3 o superior) |
| Guía de estilo y convenciones | Guías de Spatie — <https://spatie.be/guidelines/laravel> |
| Principios y patrones comunes | Laravel best practices (comunidad) — <https://github.com/alexeymezenin/laravel-best-practices> |
| Guías de equipos | <https://github.com/protonemedia/laravel-guidelines> |
| Lenguaje PHP | <https://www.php.net/manual> y notas de versión: <https://www.php.net/releases/8.5/> |
| Estilo de código | PSR-12 y PER Coding Style (PHP-FIG) — <https://www.php-fig.org> |
| Seguridad | OWASP ASVS y OWASP Top 10 — <https://owasp.org> |

## Cómo se contrastaron
- Laravel 13 exige PHP 8.3 o superior y trae, según las notas y la prensa del ecosistema, atributos en jobs, enrutado de colas por clase, `Cache::touch()` y soporte de primera parte para JSON:API. Verificar el detalle en las notas oficiales antes de depender de una función.
- PHP 8.4 introdujo *property hooks* y visibilidad asimétrica; PHP 8.5 (noviembre de 2025) añadió el operador pipe, la extensión URI y `array_first()`/`array_last()`. No se documentan aquí funciones de PHP 8.6: consultar sus notas de versión cuando esté disponible en el proyecto.
