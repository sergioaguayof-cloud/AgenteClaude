# Wear OS y Galaxy Watch (Samsung) — norma de desarrollo

Aplica además de `norma.md` y `logging.md`. Las Galaxy Watch (Watch4 en adelante) ejecutan Wear OS
con la capa One UI Watch: se desarrolla con las APIs estándar de Wear OS; lo propio de Samsung es
opcional y aislado (igual que en `compatibilidad-samsung.md`).

Base oficial: [Wear OS](https://developer.android.com/training/wearables) y
[Wear OS app quality](https://developer.android.com/docs/quality-guidelines/wear-app-quality).

## 1. Principios de diseño del reloj

- **Glanceable**: una tarea por pantalla, interacción de segundos, texto mínimo.
- **Batería primero**: sin trabajo continuo innecesario; sensores y radio solo cuando hacen falta.
- **Autónoma cuando se pueda**: preferir app *standalone* (funciona sin teléfono: red propia por
  Wi-Fi/LTE); si depende del teléfono, indicarlo y degradar con elegancia.
- **Pantalla redonda**: contenido dentro del área segura; no depender de esquinas.
- **Offline-first**: cachear lo último conocido y sincronizar cuando haya conexión.

## 2. Requisitos de calidad (Wear OS app quality)

- Tamaño de fuente según ajuste del sistema (WO-V1); objetivos táctiles >= 48x48 dp (WO-V2).
- Gesto de volver deslizando para cerrar en casi todas las pantallas; en actividades continuas
  (entrenamiento) o mapas con paneo, ofrecer una acción de cierre clara (WO-V3).
- Actividades de larga duración con **Ongoing Activity**: indicador en la esfera, chip en
  lanzador/recientes y el Tile asociado (WO-V4; confirmar redacción vigente en la página).
- Preservar y restaurar el estado al salir del primer plano (WO-V5).
- Icono y nombre correctos en el lanzador (WO-V6); barra de desplazamiento visible al desplazar
  (WO-V8); los Tiles piden iniciar sesión cuando el usuario no la tiene (WO-V9).
- Verificar el listado completo antes de publicar.

## 3. UI: Compose for Wear OS

- UI con **Compose for Wear OS** (Material de Wear), no Views/XML ni Material de móvil.
- Listas con `ScalingLazyColumn`/equivalente vigente; navegación con `SwipeDismissableNavHost`.
- Soporte de **entrada rotatoria** (bisel / corona digital de Galaxy Watch) y *scroll* asociado.
- **Modo ambiente (always-on)**: reducir colores y animaciones, desplazar contenido
  periódicamente (burn-in), sin trabajo pesado.
- Tipografía/escala del sistema; probar con el tamaño de fuente más grande.
- Estados de pantalla: cargando / datos / vacío / error / sin permisos, en versión breve.
- Tamaños de reloj: probar en 40, 44 y 47 mm equivalentes y pantalla pequeña/grande en emulador.

## 4. Superficies del reloj

- **Tiles**: info y acciones rápidas (ProtoLayout); refrescos económicos, nada de lógica pesada;
  actualizar por eventos/`TileService.getUpdater`, no por sondeo.
- **Complications**: datos en la esfera mediante `ComplicationDataSourceService`; ligeras y
  tolerantes a fallos; respetar los tipos de dato que soporta cada ranura.
- **Ongoing Activity**: para entrenamientos, temporizadores, medios; con *foreground service*
  del tipo correcto.
- **Watch Face Format**: para esferas, preferir el formato declarativo oficial sobre código.
- **Notificaciones**: puente con el teléfono por defecto; las propias, breves y accionables.

## 5. Arquitectura del par móvil <-> reloj

- Módulos `app`, `wear`, `shared` (ver `norma.md`). Contratos de mensajes y modelos en `shared`.
- **Wearable Data Layer** (Google Play services):
  - `DataClient`: estado sincronizado y persistente (ítems pequeños).
  - `MessageClient`: órdenes efímeras tipo RPC (sin garantía de entrega si el nodo no está).
  - `ChannelClient`: archivos/streams grandes.
  - `CapabilityClient`: descubrir qué nodo ofrece una función (en vez de fijar IDs de nodo).
- Cada mensaje: `path` versionado (`/v1/pedido/crear`), carga serializada y **versionada**,
  `corrId` (ver `logging.md`), tamaño acotado. Tratar la ausencia del otro nodo como caso normal.
- Encapsular en una interfaz (`RelojGateway`, `MovilGateway`) con implementación Data Layer y
  *fake* para pruebas; el dominio no conoce `Wearable.*`.
- Reintentos con *backoff* vía `WorkManager`; operaciones idempotentes.
- Mismo `applicationId` en móvil y reloj; firmar con la misma clave; versiones compatibles en ambos
  sentidos (el reloj puede quedar desactualizado).

## 6. Salud, sensores y Samsung

- Datos de actividad estándar (frecuencia cardiaca, pasos, distancia, ejercicio): **Health
  Services de Wear OS** — gestiona los sensores de forma eficiente en batería. En el teléfono,
  Health Connect cuando corresponda.
- Mediciones propias de Samsung (p. ej. composición corporal, ECG, presión según modelo) requieren
  el **SDK de sensores de Samsung Health** y condiciones de acceso/aprobación de Samsung:
  encapsular en un adapter opcional con `NoOp` en relojes sin soporte y **verificar requisitos
  en la documentación de Samsung antes del diseño** (no cubiertos por esta skill).
- Permisos de sensores corporales y actividad física: solicitar en contexto, con pantalla breve
  que explique el uso; manejar denegación.
- Datos de salud = datos sensibles: no loguearlos (ver `logging.md`), minimizar, cifrar en
  reposo, declarar su uso en la política de privacidad y en el formulario de Google Play.
- Sensores en *foreground service* con tipo `health` y Ongoing Activity; liberar al terminar.
  Usar *batching*; evitar mantener la CPU despierta (`WakeLock`) salvo estricta necesidad.

## 7. Batería y rendimiento

- Preferir trabajo por eventos y `WorkManager`; sin *polling* ni servicios permanentes.
- Red: agrupar solicitudes; evitar transferencias grandes en el reloj; en LTE, costo alto.
- Animaciones sobrias; no sobredibujar; probar con *Battery Historian*/perfilado.
- Arranque en frío rápido (la app se abre y se cierra constantemente).
- Logs: muestreados/agregados; sincronizar archivos de log al teléfono en carga o Wi-Fi.

## 8. Publicación

- App de reloj en el mismo listado de Play o como app independiente; declarar
  `uses-feature android:name="android.hardware.type.watch"`, y para standalone el metadato
  `com.google.android.wearable.standalone`.
- `targetSdk` de Wear OS según Play (API 35 hasta la fecha de la política vigente; confirmar en
  [target SDK](https://developer.android.com/google/play/requirements/target-sdk)).
- Capturas y iconos específicos de reloj; pasar los requisitos de calidad de Wear OS.

## 9. Pruebas

- Emulador Wear OS (redondo pequeño/grande, cuadrado) y al menos un Galaxy Watch físico.
- Pareo con emulador de teléfono o dispositivo real para probar Data Layer; probar sin conexión.
- Casos: ambient mode, rotación del bisel/corona, nodo ausente, reinicio del reloj, sin permisos.
- Ejecución con `adb` por Wi-Fi/Bluetooth hacia el reloj; Samsung Remote Test Lab si no hay equipo.

## 10. Checklist

- [ ] UI en Compose for Wear OS, probada con fuente grande y pantalla pequeña.
- [ ] Gesto de volver, estado preservado, Ongoing Activity donde aplica.
- [ ] Tiles/Complications ligeros y con sesión caducada manejada.
- [ ] Data Layer tras interfaz; mensajes versionados con `corrId`; ausencia de nodo tolerada.
- [ ] Datos de salud: permisos, sin logs, cifrados, política de privacidad.
- [ ] Funciones Samsung opcionales con adapter y `NoOp`.
- [ ] Sin trabajo continuo ni logs de alta frecuencia; batería perfilada.
