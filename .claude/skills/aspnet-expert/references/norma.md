# Norma de desarrollo — ASP.NET 4.8 / VB.NET (WebForms)

Documento de referencia obligatoria para todo desarrollo. Esta norma es la que
aplica la skill `aspnet-expert`; cualquier desviación requiere justificación y aprobación previa.

---

## 1. Convenciones de nombres (VB.NET)

| Elemento | Regla | Ejemplo |
|---|---|---|
| Clases, métodos, propiedades | PascalCase | `ClienteData`, `CalcularTotal` |
| Variables y parámetros | camelCase | `strNombre`, `totalPedido` |
| Constantes | PascalCase | `IVA_PORCENTAJE` |
| Controles de servidor (ASP.NET) | Prefijo del tipo + nombre descriptivo | `txtBusqueda`, `btnGuardar`, `grdResultados`, `ddlTipo`, `lblMensaje`, `chkActivo` |
| Eventos | `NombredelControl_Evento` | `btnGuardar_Click` |
| Páginas y code-behind | `pagina.aspx` / `pagina.aspx.vb` | `default.aspx.vb` |
| Tablas/datasets | Sustantivo descriptivo, sin prefijos `tbl_` | `clientesTableAdapter` |
| Booleans | Prefijo `b` o forma afirmativa | `bEsPostback`, `tienePermiso` |

- No usar abreviaturas crípticas ni nombres de un solo carácter (excepto índices `i`, `j` en loops).
- No usar `Hungarian` para tipos en controles: solo el prefijo del tipo (txt, btn, grd...).

## 2. Estructura y orden de código (code-behind)

Orden obligatorio dentro de cada clase/página:

1. `Imports` (orden: System, System.Web, proyectos, terceros)
2. Declaración de clase con herencia e interfaz
3. Constantes privadas
4. Campos privados
5. `Page_Load` y eventos de ciclo de vida (en orden de ejecución)
6. Handlers de eventos de controles (en orden de aparición en la página)
7. Métodos privados de ayuda (`ObtenerX`, `ValidarY`)
8. Métodos de acceso a datos / capa de negocio
9. Propiedades calculadas

Reglas:
- Un miembro por tarea; métodos de menos de ~40 líneas (dividir en helpers).
- Sin lógica de negocio inline en `.aspx`: el markup solo presenta, el code-behind solo controla.
- Sin duplicación: extraer métodos/helpers reutilizables.

## 3. Ciclo de vida de página (WebForms)

- Cargar datos solo cuando `Not IsPostBack` salvo que se necesiten en cada postback.
- No ejecutar lógica pesada en `Page_Init` salvo que sea necesario para los controles.
- Registrar controles dinámicos en `Page_Init`, no en `Page_Load`.
- Usar `ViewState` con moderación; desactivarlo en grids/repeaters cuando no se requiera
  (`EnableViewState="False"`) para evitar inflar el HTML.
- Validar entradas en el servidor siempre; el cliente solo es una mejora de UX.

## 4. Acceso a datos

- **Prohibido concatenar SQL** (riesgo de inyección): usar consultas parametrizadas o
  TableAdapters/datasets tipados del proyecto.
- Abrir/cerrar conexiones explícitamente (`Using` / `Try`-`Finally`); liberar siempre los recursos.
- No traer columnas/tablas innecesarias; filtrar en la base, no en memoria.
- Transacciones cuando la operación toque más de una tabla.
- Nunca almacenar cadenas de conexión con credenciales en código; usar `Web.config` (sección
  `connectionStrings`) con referencia a la configuración correspondiente.

## 5. Seguridad

- Parámetros en toda consulta SQL; nunca interpolación directa de entrada de usuario.
- Codificar salidas hacia el HTML: `Server.HtmlEncode()`/`HttpUtility.HtmlEncode()` para evitar XSS.
- Autenticación y autorización por página/módulo (verificar permisos en la página de login o módulos).
- No exponer excepciones, stack traces ni datos sensibles al cliente.
- Mantener `validateRequest`/`requestValidation` activos según configuración; no desactivar sin razón
  justificada y documentada.
- Validar siempre en servidor (longitudes, rangos, tipos, valores permitidos).

## 6. Manejo de errores

- Envolver operaciones propensas a fallo en `Try/Catch`.
- Registrar la excepción (con contexto: página, método, parámetros) en el log/bitácora del sistema.
- Mostrar al usuario mensaje amigable (control `lblMensaje` o equivalente); el detalle técnico solo
  en log.
- No capturar excepciones y tragarlas silenciosamente; al menos registrar.
- En capas de datos, dejar propagar errores de conexión a la capa que los presenta, con mensaje claro.

## 7. Web.config y configuración

- Cadenas de conexión en `connectionStrings` (por entorno: `Web.config`, `Web.Release.config`, `Web.Debug.config`).
- No hardcodear URLs, tiempos ni valores de negocio en código; usar `appSettings` cuando aplique.
- Mantener configuraciones de compilación adecuadas (`debug="false"` en producción).
- Cambios de configuración documentados en la spec del cambio.

## 8. Comentarios y documentación

- Comentar el **porqué**, no el **qué** (el código ya dice qué hace).
- Documentar firmas públicas con resumen breve (VB.NET: `''' <summary>...`).
- Marcas TODO solo temporales; no commitear TODOs sin resolver.
- Comentarios en español, consistentes con el código del proyecto.

## 9. Verificación antes de terminar

Antes de dar por completado un cambio:
- [ ] Cumple nombres y orden de la norma (secciones 1-2).
- [ ] Sin SQL concatenado ni salidas sin codificar (secciones 4-5).
- [ ] Errores manejados y registrados (sección 6).
- [ ] Sin lógica inline en `.aspx`.
- [ ] `Page_Load`/`IsPostBack` usados correctamente (sección 3).
- [ ] Sin cambios fuera del alcance de la spec.
