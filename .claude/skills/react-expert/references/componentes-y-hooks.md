# Componentes, hooks y TypeScript

## Componentes
- **Funcionales**, con una responsabilidad. Si un componente mezcla obtención de datos, lógica y presentación, separar: contenedor (datos) y presentación (UI).
- Nombres en `PascalCase`; un componente exportado por archivo; el archivo lleva el nombre del componente.
- **Composición antes que configuración**: usar `children` y *slots* por props en lugar de decenas de banderas booleanas.
- Props pequeñas y tipadas; evitar pasar objetos enormes «por si acaso». No mutar nunca las props ni el estado.
- Listas con **`key` estable** (el id del dato); nunca el índice si la lista cambia de orden o longitud.
- **React 19**: `ref` se recibe como una prop normal (`forwardRef` ya no es necesario en componentes nuevos); `use` permite leer una promesa o un contexto durante el render; los *Actions* (`useActionState`, `useFormStatus`, `useOptimistic`, `<form action>`) simplifican formularios y estados pendientes.
- **React Compiler** (1.0 estable desde octubre de 2025): memoiza automáticamente en el build; en proyectos que lo usan, evitar `useMemo`/`useCallback` manuales salvo medida concreta. En proyectos sin compilador, memoizar solo tras medir.

## Hooks
- Reglas de los hooks: solo en el nivel superior de un componente o de otro hook; el *lint* `react-hooks` (`eslint-plugin-react-hooks`) las impone y avisa de dependencias; **no se silencia** sin motivo escrito.
- **Hooks personalizados** (`useXxx`) para encapsular lógica reutilizable con estado; deben ser puros respecto a sus entradas y devolver un valor claro.
- `useState` para estado simple; `useReducer` cuando hay transiciones con varias acciones; **`useRef`** para valores mutables que no provocan render o para nodos del DOM; **contexto** para datos casi estáticos y transversales (tema, usuario), no como almacén global de todo.
- **Estado derivado se calcula durante el render**; no se guarda en estado ni se sincroniza con un Effect.

## Effects: la herramienta de último recurso
Un Effect sirve para **sincronizar con un sistema externo** (red, suscripciones, temporizadores, APIs del navegador, librerías de terceros), no para orquestar el flujo interno.

| Necesidad | Hacer esto (no un Effect) |
|---|---|
| Transformar o filtrar datos para mostrar | Calcularlo en el render |
| Reaccionar a un clic o envío | Manejador de evento |
| Reiniciar estado cuando cambia una prop | Darle un **`key`** al componente o derivar el valor |
| Cargar datos | Biblioteca de consultas (`TanStack Query` o la del repo) o el enrutador |
| Notificar al padre tras un cambio | Llamarlo en el manejador del evento que lo originó |

Cuando sí se usa: declarar todas las dependencias, devolver **función de limpieza**, tolerar el doble montaje de `StrictMode` en desarrollo y cancelar peticiones en vuelo (`AbortController`). Eventos que deben leer el último valor sin reejecutar el Effect: `useEffectEvent`, disponible en React 19.2.

## TypeScript
- `"strict": true`; `noUncheckedIndexedAccess` recomendado. Sin `any` salvo en fronteras documentadas; preferir `unknown` y estrechar.
- Props como `type`/`interface` locales; `React.ReactNode` para `children`; eventos tipados (`React.ChangeEvent<HTMLInputElement>`).
- **Uniones discriminadas** para estados (`{status:'loading'} | {status:'error', error} | {status:'ok', data}`) que hacen imposibles los estados incoherentes.
- Tipar la **respuesta de la API en el borde** y validarla cuando venga de fuera de confianza (por ejemplo con un esquema `zod`); no confiar en tipos que el servidor puede violar.
- Enums de dominio como uniones de literales o `as const`; evitar `enum` de TypeScript cuando no hay motivo.
- Imports ordenados y absolutos mediante alias configurados; sin dependencias circulares.

## Estructura de carpetas
Organizar por **funcionalidad** (`features/reservas/{components,hooks,api,types}`) y dejar `components/` y `lib/` para lo realmente compartido. Respetar la estructura que el repo ya tenga.
