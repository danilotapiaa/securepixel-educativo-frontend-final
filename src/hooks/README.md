# hooks

## Propósito
Alojar hooks de React reutilizables que resuelven problemas transversales de la interfaz (actualmente, hidratación en Next.js).

## Responsabilidades
- Ofrecer una forma estándar de detectar cuándo un componente ya está montado en el cliente, para evitar renders inconsistentes entre servidor y cliente (errores de hidratación).

## Arquitectura
Carpeta de hooks planos, un archivo por hook, sin sub-carpetas ni barril (`index.ts`).

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `useClientOnly.ts` | Hook que retorna `true` solo después del primer render en el cliente (`useEffect` + `useState`). | `react` |

## Flujo de funcionamiento
Un componente llama `const mounted = useClientOnly()`; mientras `mounted` es `false` (SSR y primer render del cliente), el componente muestra un estado de carga/skeleton; una vez montado, renderiza el contenido real que depende de APIs del navegador (`localStorage`, `window`, etc.).

## Dependencias
- `react` (`useState`, `useEffect`).

## Dependientes
- `src/app/reports/general/page.tsx` (evita renderizar antes de tiempo mientras se verifica autenticación vía `localStorage`).

## Clases y funciones principales
- `useClientOnly()`: retorna `boolean`.

## Patrones utilizados
- Patrón "mounted guard" para hidratación segura en Next.js App Router.

## Posibles mejoras
- Este mismo patrón está duplicado manualmente (con una variable `mounted` propia) dentro de `AuthContext.tsx` y de forma implícita en otras páginas que verifican `typeof window !== 'undefined'`; podría consolidarse todo el uso de hidratación seguro alrededor de este hook.
- Anteriormente existía `useProtectedRoute.ts` en esta carpeta, pero estaba vacío (0 bytes) y sin ninguna referencia en el proyecto — fue eliminado en esta limpieza. Si se necesita una guarda de rutas reutilizable, debe implementarse desde cero aquí, reemplazando la lógica repetida en cada página (ver README de `src/contexts`).

## Notas técnicas
- Ninguna dependencia externa a `react`; el hook es completamente aislado y fácil de testear.
