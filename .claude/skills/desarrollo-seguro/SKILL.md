---
name: desarrollo-seguro
description: Sub-skill transversal y no bloqueante de seguridad, para el Arquitecto (escribe `## Seguridad` del `design.md`) y para el developer (guía el código y revisa el diff). Cubre autenticación, autorización, validación, secretos, datos sensibles, integraciones y archivos, con el mecanismo que el repo ya use. Usar en todo change con backend, BD, integraciones o datos con permisos.
---

# Skill: desarrollo seguro (no bloqueante)

Estándares de referencia: OWASP ASVS y OWASP API Security Top 10. Se usa **el mecanismo que el repo ya tiene**; en proyecto nuevo, el del stack base (`stack-laravel-vue`). No introduce un esquema paralelo ni refactoriza lo vecino.

## En diseño: `## Seguridad` (después de las capas, antes del plan de pruebas)
1. **Superficie del change**: endpoints nuevos, datos sensibles, integraciones, archivos subidos, tareas en segundo plano.
2. **Controles** (tabla): control → mecanismo → dónde se aplica. Mínimos:
   - Autenticación en toda ruta no pública; el actor sale del token/sesión, nunca del body.
   - Autorización por permiso y **pertenencia del recurso** al actor antes de leer o mutar (anti-IDOR).
   - Validación por lista blanca; salida escapada; SQL solo con bindings.
   - Secretos solo en `.env`/`config`; nada en logs, URLs ni respuestas.
   - Logs y payloads sin datos personales ni credenciales.
   - HTTP externo con timeout y manejo de error.
   - Archivos: tipo, tamaño y almacenamiento fuera de la raíz pública.
   - Límite de tasa en login y APIs públicas; CSRF/CORS según corresponda.
3. **Hallazgos** clasificados: RIESGO ALTO / MEDIO / BAJO / DEUDA HEREDADA / OK. Lo que cabe se corrige en el diseño; lo que no, queda como **riesgo aceptado** con motivo; la deuda heredada se documenta sin arreglarla de paso. **Nada bloquea.**
4. **Casos `CP-SEG-NN`** para el plan de pruebas: sin token, sin permiso, recurso ajeno, entrada fuera de rango, payload malicioso.
5. **Infraestructura** (puertos, TLS, firewall, proxy): se diseña como runbook adjunto a la issue y no se ejecuta.

## En implementación (developer)
Cada fila de «Controles» es una tarea de `tasks.md`. Antes del commit, revisar el diff contra la lista anterior y anotar el resultado en `## Seguridad` del `reporte.md`. Una casilla incumplida es una desviación con motivo; no bloquea el commit.

## No hace
No bloquea el flujo, no cambia el esquema de autenticación del repo, no escribe configuración de servidores.
