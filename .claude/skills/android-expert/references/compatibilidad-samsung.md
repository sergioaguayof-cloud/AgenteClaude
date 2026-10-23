# Compatibilidad de dispositivos Android y Samsung (One UI) — móvil

Principio: programar contra el **estándar de Android (AOSP/Jetpack)**, nunca contra un fabricante.
Lo específico de Samsung se aísla tras una interfaz (patrón Adapter/Strategy) con implementación por
defecto neutra.

## 1. Versiones y requisitos de publicación

- Google Play exige apuntar a un `targetSdk` reciente: desde el 31-ago-2026 apps nuevas y
  actualizaciones deben apuntar a **API 36 (Android 16)** o superior (prórroga posible hasta
  1-nov-2026; Wear OS/Automotive: API 35). Verificar la fecha vigente en
  [target SDK](https://developer.android.com/google/play/requirements/target-sdk).
- `minSdk` lo define el proyecto; usar `Build.VERSION.SDK_INT` y AndroidX/compat para variar
  comportamiento, nunca el nombre del modelo.
- Al subir `targetSdk`, revisar los cambios de comportamiento de cada versión (permisos,
  *edge-to-edge*, servicios en primer plano, intents implícitos, notificaciones).
- Verificar también requisitos vigentes de Play sobre páginas de 16 KB para librerías nativas (NDK) y
  *edge-to-edge* obligatorio en Android 15+ **(no verificado en esta skill; comprobar en la doc
  oficial antes de cerrar un change)**.

## 2. Pantallas: teléfonos, plegables y tablets

- Con `targetSdk` 36, en pantallas de ancho mínimo >= 600 dp (tablets, interior de plegables,
  ventanas de escritorio) el sistema **ignora** bloqueos de orientación, `resizeableActivity` y
  límites de relación de aspecto: la app debe funcionar redimensionable en vertical y horizontal
  ([guía oficial](https://developer.android.com/develop/adaptive-apps/guides/app-orientation-aspect-ratio-resizability)).
- Diseñar con **window size classes** (compact/medium/expanded) y layouts adaptables, no por
  dispositivo. Un layout responsivo único mejor que duplicados por orientación.
- Asumir que el tamaño de ventana cambia en cualquier momento (multi-ventana, pop-up, plegado):
  el estado sobrevive a cambios de configuración (ViewModel + `SavedStateHandle`).
- Galaxy Z Fold/Flip: probar plegado/desplegado con la app abierta, modo Flex, pantalla de
  portada y multi-ventana. No bloquear orientación.
- Respetar *insets* (recortes de cámara, barras del sistema, gestos de navegación), `fontScale` y
  tamaño de pantalla ("Tamaño de pantalla" de One UI) y modo oscuro.
- No depender de densidad o resolución fijas; recursos en `dp`/`sp`.

## 3. Segundo plano y batería (Samsung)

Samsung limita la actividad en segundo plano según uso: apps sin usar unos 3 días y con mal impacto
en salud del sistema pasan a *sleeping* (restringen Jobs, Alarms y Foreground Services); más tiempo
inactivas entran en *deep sleep* (sin notificaciones ni actualizaciones). El usuario ve perfiles
**Unrestricted / Optimized / Restricted** y listas "Never sleeping apps"
([Samsung Developers](https://developer.samsung.com/mobile/app-management.html)). Desde Android 14 /
One UI 6 las APIs de segundo plano se comportan de forma consistente entre fabricantes.

Reglas:
- Usar solo APIs estándar: `WorkManager` (trabajo diferible), alarmas exactas solo si hay
  justificación y permiso, *foreground service* con el **tipo declarado** y notificación visible.
- Nunca pedir al usuario saltarse el ahorro de batería salvo caso legítimo; si es indispensable,
  explicar el motivo e indicar la ruta (Ajustes > Batería > Límites de uso en segundo plano).
- Diseñar para que la app **sobreviva a ser detenida**: tareas idempotentes, reanudables, estado
  persistido, `WorkManager` con *constraints* y *backoff*.
- FCM: mensajes de alta prioridad solo cuando corresponda; no asumir entrega inmediata.
- Loguear (INFO/WARN) cuando un Worker/servicio se retrasa o cancela, y el *standby bucket* si es
  accesible (`UsageStatsManager`), para diagnosticar quejas "no notifica en Samsung".

## 4. Permisos y privacidad por versión

- Notificaciones (`POST_NOTIFICATIONS`, Android 13+), medios por tipo (Photo Picker cuando sea
  posible), ubicación en primer plano antes que en segundo plano, Bluetooth con permisos
  `BLUETOOTH_*` (Android 12+), alarmas exactas, *full-screen intents*.
- Siempre: pedir en contexto, explicar, manejar "denegado" y "no volver a preguntar", y degradar la
  función sin romper la app.
- Almacenamiento: *scoped storage*; nada de rutas absolutas; SAF/MediaStore.

## 5. Funciones propias de Samsung (opcionales, aisladas)

- Samsung Knox, Samsung Health, Samsung DeX, Edge panels, modo Flex, S Pen (Air actions) y
  Samsung Wallet son **opcionales**: detectarlas en tiempo de ejecución
  (`PackageManager.hasSystemFeature`, `isKnoxAvailable`, etc.), encapsularlas en un
  `SamsungXxxAdapter` y proveer implementación neutra (`NoOp`) para otros fabricantes.
- DeX: soportar ratón/teclado, ventanas redimensionables, atajos y clic derecho.
- Verificar nombres y disponibilidad de SDKs Samsung en
  [developer.samsung.com](https://developer.samsung.com/) antes de usarlos.

## 6. Otras diferencias de OEM a respetar

- Fabricantes personalizan ajustes, lanzadores, notificaciones y teclados: no depender de intents
  de ajustes no estándar; usar `resolveActivity`/manejo de `ActivityNotFoundException`.
- Cámara, biometría, NFC y sensores varían: comprobar capacidades con `hasSystemFeature` y
  `BiometricManager.canAuthenticate`, no por modelo.
- Teclado Samsung, autocompletar, gestos de navegación y *Good Lock* alteran la UI: no capturar
  gestos de borde del sistema ni asumir barras de navegación de 3 botones.
- Webview/Chrome: versiones variables; probar contenido web en distintas versiones.

## 7. Matriz mínima de pruebas

| Dispositivo | Por qué |
|---|---|
| Samsung Galaxy serie S (One UI actual) | Mayor cuota; ahorro de batería Samsung |
| Samsung Galaxy serie A (gama media, RAM baja) | Rendimiento y memoria |
| Samsung Galaxy Z Fold / Flip | Plegado, multi-ventana, pantalla de portada |
| Samsung Galaxy Tab | Tablet, DeX, S Pen |
| Pixel / emulador AOSP | Referencia estándar |
| Emulador API mínima y API máxima | Rango de versiones |

Usar emuladores/Firebase Test Lab o Samsung Remote Test Lab cuando no haya dispositivo físico.

## 8. Checklist

- [ ] Sin comportamiento condicionado por `MANUFACTURER`/`MODEL` salvo dentro de un Adapter.
- [ ] Layout probado en compacta/media/expandida y con plegado.
- [ ] Trabajo en segundo plano con APIs estándar, reanudable e idempotente.
- [ ] Permisos manejados para cada versión soportada, incluida denegación permanente.
- [ ] Logs de trazabilidad con `device`, `sdk` y `oneUi` en el contexto.
- [ ] `targetSdk` cumple el requisito vigente de Google Play.
