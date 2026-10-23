# Logging y trazabilidad — Android y Wear OS

Objetivo: reconstruir qué pasó, en qué orden y en qué dispositivo, sin filtrar datos sensibles.

## 1. Fachada obligatoria

- Prohibido `Log.*`, `println` y `System.out` directos. Todo pasa por una fachada del módulo
  `core`/`shared` (interfaz `Logger`), con implementación inyectada. Timber es una implementación
  aceptable si el repo ya lo usa; la fachada permite cambiarla sin tocar el código de negocio.
- La interfaz vive en Kotlin puro para que el dominio y `shared` puedan loguear sin `android.*`.
- Un `Logger` por clase con *tag* = nombre de la clase (no cadenas sueltas). Evitar tags > 23
  caracteres en APIs antiguas.

```
interface Logger { fun d(msg, ctx) ; fun i(...) ; fun w(...) ; fun e(msg, throwable, ctx) }
```

## 2. Niveles

| Nivel | Uso | En release |
|---|---|---|
| `VERBOSE`/`DEBUG` | Detalle de flujo, valores no sensibles | Desactivado |
| `INFO` | Hitos de negocio: inicio/fin de caso de uso, login, sync completada | Activo |
| `WARN` | Situación anómala recuperable: reintento, fallback, permiso denegado | Activo |
| `ERROR` | Fallo que impide la operación; siempre con la excepción | Activo + reporte remoto |

## 3. Qué trazar (fronteras)

1. **Casos de uso / acciones de usuario**: inicio, fin, duración (ms), resultado.
2. **Red**: método, ruta sin query sensible, código HTTP, duración, intento nº. Nunca cuerpo completo.
3. **BD/almacenamiento**: operación, entidad, filas afectadas; migraciones.
4. **Permisos y capacidades**: solicitado/concedido/denegado, versión de Android.
5. **Ciclo de vida relevante**: `onCreate/onStart/onStop` de pantallas clave, servicios en primer
   plano, Workers (inicio, éxito, reintento, fallo).
6. **Móvil <-> reloj (Data Layer)**: mensaje enviado/recibido, `path`, tamaño, nodo origen/destino,
   resultado; reintentos.
7. **Errores**: tipo de error de dominio + excepción + contexto, una sola vez en la capa que lo
   maneja (no loguear y relanzar en cada capa).

## 4. Formato estructurado

Cada línea lleva pares clave=valor estables para poder filtrar:

```
[Clase] evento=PedidoCreado pedidoId=123 corrId=a1b2c3 dur=84ms resultado=OK
```

Contexto mínimo en cada entrada (inyectado por la fachada): `corrId`, `appVersion`, `buildType`,
`device` (`MANUFACTURER MODEL`), `sdk` (API level), `oneUi` si es Samsung y está disponible,
`dispositivo=movil|reloj`.

- **`correlationId`**: se genera al iniciar una operación del usuario y se propaga por llamadas de red
  (cabecera, p. ej. `X-Correlation-Id`) y por mensajes móvil <-> reloj, para cruzar logs de
  dispositivos.
- Identificador de sesión (`sessionId`) por arranque de proceso.

## 5. Privacidad y seguridad (bloqueante)

- **Nunca** loguear: contraseñas, tokens, cookies, claves, número de tarjeta, documentos de identidad,
  correo/teléfono completos, ubicación exacta, **datos de salud/biométricos** (frecuencia cardiaca,
  ECG, etc.) asociables a una persona.
- Enmascarar: `usuario=ab***@dom.com`, o usar IDs internos opacos.
- No concatenar objetos completos (`toString()` de DTOs); loguear campos explícitos.
- Release: nivel mínimo `INFO`; ningún log DEBUG debe contener datos que no se publicarían.
- Los logs en dispositivo son legibles con `adb logcat`; asumir que son públicos.

## 6. Rendimiento y batería (crítico en reloj)

- No construir mensajes costosos si el nivel está desactivado (lambdas perezosas:
  `logger.d { "..." }`).
- Nada de logs en bucles cerrados o callbacks de sensores a alta frecuencia: muestrear o agregar
  (p. ej. un resumen por minuto).
- Archivo/envío remoto: por lotes y en `WorkManager`, no por cada línea; en reloj, sincronizar con el
  teléfono o diferir a carga/Wi-Fi.

## 7. Persistencia y reporte

- Buffer circular en disco (tamaño acotado, p. ej. 1–5 MB) con rotación, para adjuntar al reporte de
  errores del usuario.
- Reporte remoto de `ERROR` y *crashes* (Crashlytics u otro del proyecto) con las claves de contexto
  de la sección 4. Declarar en la política de privacidad lo que se recolecta.
- Ante un crash: registrar la causa y el último `corrId` antes de terminar.

## 8. Verificación (checklist)

- [ ] Sin `Log.*`/`println` directos (buscar por grep).
- [ ] Cada caso de uso crítico loguea inicio/fin/duración/resultado.
- [ ] Errores logueados una vez, con excepción y contexto.
- [ ] Sin PII, secretos ni datos de salud en ningún nivel.
- [ ] Mensajes móvil <-> reloj llevan `corrId` en ambos extremos.
- [ ] Release no emite DEBUG/VERBOSE.
