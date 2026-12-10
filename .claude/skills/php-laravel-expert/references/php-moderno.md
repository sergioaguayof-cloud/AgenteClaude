# PHP moderno: lenguaje y estilo

## Estilo y estándares
- Seguir **PSR-12** y su sucesor **PER Coding Style** (PHP-FIG); autoloading **PSR-4**. En proyectos Laravel el formateo se automatiza con **Laravel Pint** (preset `laravel`); no se discute estilo a mano.
- Un archivo = una clase/enum/interfaz; nombre de archivo igual al de la clase. Espacios de nombres según la estructura de carpetas.
- Nombres descriptivos: clases `PascalCase`, métodos y variables `camelCase`, constantes y casos de enum `UPPER_SNAKE` o `PascalCase` (seguir al repo). Un booleano se nombra como pregunta (`isActive`, `hasStock`).
- Funciones cortas, un solo nivel de abstracción, retorno temprano (guard clauses) en lugar de anidar `if`.

## Tipado
- `declare(strict_types=1);` en todo archivo nuevo.
- Tipos en parámetros, retornos y propiedades; uniones (`int|string`) e intersecciones solo cuando expresan algo real; `?T` para nulabilidad; `never`, `void` y `static` donde correspondan.
- Evitar `mixed`, arreglos asociativos opacos y «bolsas de datos»: modelar con **DTOs** (`readonly class`) o *value objects*.
- Propiedades promovidas en el constructor y `readonly` para objetos inmutables.

## Funciones del lenguaje que conviene dominar (según versión)
| Versión | Funciones relevantes |
|---|---|
| 8.0 | Argumentos con nombre, `match`, *nullsafe* `?->`, uniones de tipos, atributos, promoción de propiedades |
| 8.1 | **Enums**, `readonly`, *first-class callable* `strlen(...)`, `never`, `new` en inicializadores |
| 8.2 | `readonly class`, tipos `null`/`false`/`true` independientes, DNF types |
| 8.3 | Constantes de clase tipadas, `#[Override]`, `json_validate()` |
| 8.4 | **Property hooks**, **visibilidad asimétrica** (`public private(set)`), `new` sin paréntesis extra |
| 8.5 | **Operador pipe** `\|>`, extensión **URI**, `array_first()`/`array_last()` |

Verifica siempre la versión mínima del proyecto (`composer.json`) antes de usar una función. Para versiones posteriores a las listadas, consulta las notas de versión oficiales en lugar de asumir.

## Buenas prácticas de lenguaje
- Preferir **enums** a constantes mágicas y cadenas sueltas; `match` a cadenas de `if/elseif` y a `switch` que olvidan casos.
- Preferir composición a herencia; clases `final` por defecto salvo que se diseñen para extenderse; interfaces pequeñas y específicas.
- **Excepciones** específicas y con contexto; capturar lo mínimo; nunca `catch` vacío; no usar excepciones para el flujo normal.
- Comparaciones estrictas (`===`); evitar la conversión implícita de tipos y `empty()` sobre valores donde `0`/`'0'` son válidos.
- Sin variables globales ni estado estático mutable; inyectar dependencias por constructor.
- Colecciones: usar `Collection` de Laravel o `array_*` con claridad; no encadenar transformaciones ilegibles. Con grandes volúmenes, **generadores** (`yield`) o `LazyCollection`.
- Fechas con `Carbon`/`CarbonImmutable` y siempre en UTC internamente; nunca manipular fechas con cadenas.
- Dinero en enteros (centavos) o `decimal`; nunca `float`.
- Sin código muerto ni comentado; los comentarios explican el **porqué**, no el qué.
