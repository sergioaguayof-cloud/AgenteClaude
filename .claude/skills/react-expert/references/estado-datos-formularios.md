# Estado, datos remotos, formularios y rutas

## Dónde vive cada tipo de estado
| Tipo | Dónde | Ejemplo |
|---|---|---|
| Local de UI | `useState`/`useReducer` en el componente | modal abierto, pestaña activa |
| Compartido entre cercanos | Elevar al ancestro común | filtro de una tabla |
| Datos del servidor | Capa de consulta con caché | listados, detalle |
| De la URL | Parámetros de ruta y *search params* | página, filtros, orden |
| Global de aplicación | Contexto o *store* ligero, solo si hace falta | sesión, tema |
| De formulario | Biblioteca de formularios o estado controlado local | campos y errores |

Reglas: **mínimo y sin duplicar** (si se puede derivar, se deriva); estado lo más bajo posible; **la URL es estado** (permite recargar y compartir); no copiar datos remotos a `useState` salvo para edición de borradores.

## Datos remotos
- Usar la solución que el repo ya tenga (**TanStack Query**, SWR, el cargador del enrutador o `props` de Inertia). Si no hay ninguna y se necesita caché, proponer TanStack Query y pedir confirmación.
- La capa de consulta resuelve: caché, reintentos, deduplicación, estados `isPending`/`isError`, invalidación tras mutaciones y actualización optimista.
- **Cliente HTTP único** (un módulo con base URL por `import.meta.env.VITE_*`, cabeceras y manejo central de 401/403/422/5xx); los componentes no llaman `fetch` sueltos.
- **Tipar y, si la fuente no es de confianza, validar** la respuesta en el borde.
- Mutaciones: deshabilitar el botón mientras corre, mostrar éxito o error, invalidar las consultas afectadas. Evitar condiciones de carrera: cancelar o ignorar respuestas obsoletas.
- Paginación, filtros y orden se envían al servidor; no se traen listados enteros para filtrar en el cliente.
- Errores: distinguir red caída, 401 (reautenticar), 403 (sin permisos), 404, 422 (errores por campo) y 5xx (mensaje genérico con opción de reintento).

## Formularios
- Validación **espejo** de la del servidor para la ayuda inmediata; **el servidor manda**: mostrar sus errores 422 junto a cada campo.
- Mantener el formulario accesible: `<label>` asociado, mensajes de error vinculados con `aria-describedby`, foco al primer error al enviar.
- Evitar re-render de todo el formulario por cada tecla (biblioteca no controlada como React Hook Form, o estado local por campo).
- Estado de envío: deshabilitar el envío doble, indicar progreso, conservar lo escrito si falla. En React 19 pueden usarse *Actions* (`<form action>`, `useActionState`).
- Confirmación antes de descartar cambios sin guardar en formularios largos.

## Rutas
- Usar el enrutador del repo (React Router, TanStack Router o el de Inertia). Rutas declarativas, carga perezosa por ruta (`lazy`), **rutas protegidas** que comprueban autenticación y permisos y muestran el estado «sin permisos» en lugar de una pantalla en blanco.
- Páginas 404 y de error por ruta (*error boundaries*). Restaurar el scroll y el foco al navegar.

## Los 5 estados en código
Representar el estado de la vista con una unión (`loading | error | empty | forbidden | ready`) y un solo componente que decide qué renderizar, en lugar de varias banderas sueltas. Cada estado con su texto, su acción (reintentar, crear el primero, volver) y su prueba.
