# Norma de desarrollo — Android y Wear OS (Kotlin, orientado a objetos)

Referencia obligatoria de la skill `android-expert`. Toda desviación requiere justificación.
Si el repo ya tiene una convención distinta y consistente, prevalece la del repo en lo que no
contradiga los principios de POO y logging de esta norma. Formato de código: [Kotlin style guide de
Google](https://developer.android.com/kotlin/style-guide) (imports ordenados sin comodines, un archivo
por clase pública con su nombre, UTF-8).

---

## 1. Convenciones de nombres

| Elemento | Regla | Ejemplo |
|---|---|---|
| Clases, interfaces, objetos | PascalCase, sustantivo | `PedidoRepository`, `ObtenerPedidosUseCase` |
| Métodos y propiedades | camelCase, verbo en métodos | `calcularTotal()`, `estaActivo` |
| Constantes | `UPPER_SNAKE_CASE` en `const val` | `MAX_REINTENTOS` |
| Implementaciones | Interfaz sin prefijo `I`; impl con sufijo `Impl` | `PedidoRepository` / `PedidoRepositoryImpl` |
| Activity / Fragment / ViewModel | Sufijo del tipo | `LoginActivity`, `LoginViewModel` |
| Layouts XML | `tipo_pantalla_descripcion` | `activity_login`, `item_pedido` |
| IDs de vistas | camelCase con tipo | `btnGuardar`, `txtBusqueda` |
| Recursos | `snake_case` | `ic_check_24`, `color_primary` |
| Paquetes | minúsculas, por feature | `com.empresa.app.pedidos.data` |

- Sin abreviaturas crípticas ni nombres de un carácter (salvo `i`, `j` en loops).

## 2. Arquitectura en capas (POO)

Sigue las [recomendaciones oficiales](https://developer.android.com/topic/architecture/recommendations):
capa de UI, capa de datos y capa de dominio opcional.

```
ui/       Activity, Fragment, Composable, ViewModel, UiState
domain/   Entidades, UseCases (opcional), interfaces de Repository (Kotlin puro, sin android.*)
data/     RepositoryImpl, DataSources (remote/local), DTOs, Mappers
core/     Logging, Result/errores, Dispatchers, utilidades transversales, DI
```

Proyecto con reloj (multi-módulo):

```
app/      UI y servicios del teléfono
wear/     UI y servicios del reloj (Compose for Wear OS, Tiles, Complications)
shared/   Kotlin puro: modelos, contratos de mensajes móvil<->reloj, reglas de dominio, logging API
```

Reglas:
- Dependencias **hacia adentro**; `domain`/`shared` no importan `android.*`.
- Repositorios siempre, aunque haya una sola fuente; la UI (composables, ViewModels) nunca toca un
  DataSource directamente. Los repositorios exponen datos de la app.
- Un ViewModel por pantalla (destino/Activity/Fragment); componentes reutilizables usan *state
  holders* simples, no ViewModel. Usar `ViewModel`, no `AndroidViewModel`; no usar `Application`
  dentro del ViewModel.
- Flujo de datos unidireccional (UDF): el ViewModel expone `UiState` inmutable (`StateFlow`) y
  recibe acciones por métodos; eventos únicos por canal de un solo consumo.
- DTOs de red/BD no llegan a la UI: se mapean a entidades de dominio en `data`.
- Un `UseCase` = una acción de negocio (`operator fun invoke`), sin estado propio; solo si reduce
  complejidad o se reutiliza en varios ViewModels.

## 3. Principios de orientación a objetos (obligatorios)

- **Encapsulación**: estado `private`; exponer comportamiento, no campos; colecciones como solo
  lectura (`List`, no `MutableList`).
- **SRP**: clase < ~300 líneas, método < ~40 líneas; si crece, dividir.
- **OCP**: extender con nuevas implementaciones/estrategias, no con `when` gigantes sobre tipos;
  preferir `sealed interface` + polimorfismo.
- **LSP y DIP**: depender de interfaces; inyección por constructor (Hilt/Koin/manual). Prohibido
  `Singleton` global con estado mutable y *service locator* oculto.
- **Composición sobre herencia**: herencia solo en relaciones "es-un" reales; evitar `BaseActivity`
  gigantes; compartir comportamiento con colaboradores inyectados o delegación (`by`).
- **Inmutabilidad**: `val` y `data class` por defecto; `var` solo con justificación.
- **Dominio rico**: reglas dentro de entidades/value objects (`Dinero`, `Rut`, `Email` validan al
  construirse), no dispersas en la UI.
- **Nulos**: modelar ausencia con nullable; prohibido `!!` salvo invariante documentada.
- **Patrones**: Repository, UseCase, Strategy, Factory, Mapper, State, Adapter (para APIs OEM);
  ninguno sin necesidad concreta.

## 4. Orden de miembros en una clase

1. `companion object` (constantes)
2. Propiedades (inyectadas primero, luego estado)
3. `init`
4. Ciclo de vida (en orden de ejecución)
5. Métodos públicos
6. Métodos privados de ayuda
7. Clases/objetos anidados

## 5. Concurrencia y ciclo de vida

- Corrutinas estructuradas: `viewModelScope`/`lifecycleScope`; **no** `GlobalScope`.
- Dispatchers **inyectados** (IO/Default) para poder testear.
- Recolectar flujos con `repeatOnLifecycle` (Views) o `collectAsStateWithLifecycle()` (Compose).
- Nada de red/BD/disco en el hilo principal (StrictMode en `debug`).
- Trabajo diferible y garantizado: `WorkManager`; no `Service` propios para tareas periódicas.
- No retener `Context`/`View`/`Activity` en objetos de larga vida; usar `applicationContext`
  inyectado si hace falta.
- Sobrevivir a rotación/cambio de configuración y *process death*: ViewModel + `SavedStateHandle`.

## 6. Manejo de errores

- Resultado explícito en fronteras: `sealed interface Resultado<out T>` (`Exito`/`Fallo`) o
  `kotlin.Result`; jerarquía de errores de dominio (`ErrorRed`, `ErrorAutorizacion`, ...).
- Prohibido `catch` vacío y `printStackTrace()`; capturar lo más específico; no tragar
  `CancellationException`.
- El usuario ve mensajes de `strings.xml`; el detalle técnico va a logs.

## 7. Datos y seguridad

- Room con consultas parametrizadas; migraciones explícitas y probadas.
- Red: timeouts, HTTPS obligatorio, `network_security_config`.
- Credenciales/tokens: `EncryptedSharedPreferences`/Keystore; nunca en texto plano ni en código.
- Permisos: pedir en contexto, el mínimo necesario, con manejo de denegación y "no volver a
  preguntar".
- `exported` explícito en cada componente; `PendingIntent` con `FLAG_IMMUTABLE`.
- Release: R8/ProGuard activo; firma por variables de entorno.
- `targetSdk` al día según Google Play (ver `compatibilidad-samsung.md`).

## 8. UI

- Strings, dimens y colores en recursos; sin literales en código/layout.
- Modo oscuro, escala de fuente del sistema y RTL; áreas táctiles >= 48dp; `contentDescription`.
- Layouts adaptables por *window size classes*, nunca por modelo de dispositivo.
- Cinco estados modelados por pantalla: cargando / datos / vacío / error / sin permisos.

## 9. Pruebas

- Dominio y ViewModels con tests unitarios (JUnit + MockK/Mockito + `kotlinx-coroutines-test`).
- Repositorios con fakes de DataSource; DAOs con Room in-memory.
- UI crítica con Compose test / Espresso. Los casos del `design.md` se traducen a tests.
- Un bug corregido = un test que lo reproduce.

## 10. Calidad

- `ktlint`/`detekt` y Android Lint sin errores nuevos.
- Sin código muerto; comentarios explican el *por qué*, no el *qué*.
