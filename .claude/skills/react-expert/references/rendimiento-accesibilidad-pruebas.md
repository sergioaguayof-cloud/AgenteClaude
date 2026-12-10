# Rendimiento, accesibilidad, estilos, pruebas y calidad

## Rendimiento
- **Medir antes de optimizar** (React DevTools Profiler, Lighthouse, métricas Web Vitals). La mayoría de los problemas vienen de renders innecesarios por estado mal ubicado o de datos de más, no de falta de `memo`.
- Estado local y bajo → menos componentes se renderizan. Mover estado que cambia seguido (texto de un input) al componente más pequeño que lo necesita.
- **Memoización**: con React Compiler activado no se escribe a mano; sin él, `memo`/`useMemo`/`useCallback` solo donde el perfilado lo justifique.
- **Divisiones de código**: carga perezosa por ruta y para componentes pesados (`React.lazy` + `Suspense`); `import()` dinámico para librerías grandes.
- **Listas largas**: virtualización (por ejemplo `@tanstack/react-virtual`) y paginación del servidor.
- **Imágenes**: tamaños y formatos adecuados, `loading="lazy"`, dimensiones explícitas para evitar saltos de diseño.
- **Bundle**: revisar con el analizador de Vite; evitar importar librerías enteras por una función; vigilar dependencias pesadas.
- Evitar objetos y funciones nuevos en cada render como props de componentes memoizados (si el repo no usa el compilador).

## Accesibilidad (WCAG)
- **HTML semántico primero**: `button` para acciones, `a` para navegación, `nav`, `main`, `header`, listas y tablas reales. Un `div` clicable es un error.
- Etiquetas para todos los controles; texto alternativo en imágenes informativas; encabezados en orden jerárquico.
- **Teclado**: todo operable con teclado, orden de tabulación lógico, foco visible, gestión de foco en modales (atrapar y devolver el foco), cierre explícito según la regla del proyecto.
- ARIA solo cuando el HTML semántico no alcanza; no contradecir la semántica nativa.
- Contraste suficiente, no depender solo del color, respetar `prefers-reduced-motion`.
- Mensajes dinámicos (errores, éxito) anunciados con regiones `aria-live`.
- Probar con lector de pantalla y con `eslint-plugin-jsx-a11y`; `axe` en pruebas cuando el repo lo tenga.

## Estilos e interfaz
- Seguir el sistema de estilos del repo (CSS Modules, Tailwind, componentes de una librería). En proyectos nuevos con el starter kit oficial de Laravel: Tailwind y shadcn/ui.
- Diseño **responsive** con enfoque móvil primero; tablas con desplazamiento horizontal contenido; sin valores mágicos repetidos (tokens de diseño).
- Feedback visible de éxito y de error en toda acción; confirmación previa para borrar u operaciones masivas; diálogos que se cierran con botón explícito cuando así lo exija el proyecto.
- Textos de interfaz centralizados si hay más de un idioma; no concatenar frases traducibles.

## Pruebas
- **Vitest** (o Jest, si el repo lo usa) + **React Testing Library** + `@testing-library/user-event`. Probar **comportamiento visible**, no detalles internos: consultar por rol, etiqueta o texto (`getByRole`, `getByLabelText`), no por clases ni por estructura.
- Un test por **caso del plan de pruebas**, con su identificador en el nombre y los datos literales del plan.
- Cubrir los **5 estados**, validaciones, errores del servidor (422/403/500), accesos sin permiso y acciones destructivas con confirmación.
- Simular la red con **MSW** (o el doble que use el repo), no con mocks de `fetch` dispersos; reiniciar el estado entre pruebas.
- Pruebas asíncronas con `findBy*`/`waitFor`; sin esperas fijas. Tiempo y aleatoriedad controlados.
- **E2E** (Playwright) solo si el repo ya lo tiene configurado, para los flujos críticos.
- Ejecutar los tests y reportar la salida real; la regresión del área, no solo lo nuevo.

## Calidad
- **ESLint** (`react-hooks`, `jsx-a11y`, reglas de TypeScript), **Prettier** y `tsc --noEmit` en el CI y antes de cada commit. Ejecutar el lint solo sobre los archivos tocados en local si el repo es grande.
- Build de producción sin advertencias nuevas; `npm audit` y revisión de dependencias nuevas.
- **Seguridad del cliente**: nunca secretos ni claves privadas en el código (todo `VITE_*` es público); no usar `dangerouslySetInnerHTML` con contenido sin sanear; validar y escapar la salida; tokens fuera de `localStorage` cuando se pueda (cookies `httpOnly` con Sanctum).
- Manejo global de errores con *error boundaries* y registro sin datos personales.
