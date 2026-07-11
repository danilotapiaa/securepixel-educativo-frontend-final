# lib

## Propósito
Contiene la capa de acceso a datos y utilidades transversales de la aplicación: el cliente HTTP hacia el backend Django y funciones auxiliares genéricas (por ejemplo, combinar clases CSS).

## Responsabilidades
- Centralizar todas las llamadas HTTP al backend (usuarios, cursos, temas, pruebas, análisis de emociones, estadísticas).
- Gestionar el token de autenticación (`localStorage`) en cada petición: adjuntarlo, detectar expiración (401) y limpiarlo.
- Exponer helpers de autenticación (`isAuthenticated`, `getAuthToken`, `clearAuthToken`, `getRedirectPath`).
- Proveer utilidades genéricas de UI (`cn` para combinar clases de Tailwind con `clsx` + `tailwind-merge`).

## Arquitectura
`api.ts` sigue un patrón de "API modules": un objeto `API_ENDPOINTS` con URLs/generadores de URL, una función base `apiRequest` que envuelve `fetch` con manejo uniforme de headers, errores y respuestas 401, y varios objetos exportados (`userAPI`, `courseAPI`, `topicAPI`, `pruebaAPI`, `emotionAPI`, `estadisticasAPI`) que agrupan las funciones por dominio y delegan en `apiRequest`. `utils.ts` es una utilidad aislada sin dependencia del resto del módulo.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `api.ts` | Cliente HTTP centralizado: endpoints, `apiRequest`, y los módulos `userAPI`, `courseAPI`, `topicAPI`, `pruebaAPI`, `emotionAPI`, `estadisticasAPI`; helpers de auth y redirección. | `@/types/estadisticas`, `localStorage`, variable de entorno `NEXT_PUBLIC_API_URL` |
| `utils.ts` | Función `cn()` para fusionar clases de Tailwind evitando conflictos. | `clsx`, `tailwind-merge` |

## Flujo de funcionamiento
1. Un componente de `app/` o `components/` importa el módulo de API correspondiente (p. ej. `courseAPI`).
2. La función del módulo arma el cuerpo/headers y llama a `apiRequest(endpoint, options)`.
3. `apiRequest` añade el header `Authorization: Token <token>` si existe token en `localStorage`, ejecuta el `fetch`, intercepta respuestas 401 (limpia el token) y normaliza la respuesta a `{ ok, status, data }`.
4. El componente consumidor decide qué hacer según `response.ok` y `response.status`.

## Dependencias
- Variable de entorno `NEXT_PUBLIC_API_URL` (fallback `http://localhost:8000`).
- `@/types/estadisticas` para tipar las respuestas de estadísticas.
- API `fetch` y `localStorage` del navegador (protegidas con `typeof window !== 'undefined'`).

## Dependientes
Prácticamente todas las páginas bajo `src/app/**` y el componente `src/components/EmotionTracker.tsx` importan `api.ts`. Todos los componentes de `src/components/ui/**` usan `utils.ts` (`cn`).

## Clases y funciones principales
- `apiRequest(endpoint, options)`: wrapper de `fetch` con autenticación y manejo de errores.
- `userAPI`, `courseAPI`, `topicAPI`, `pruebaAPI`, `emotionAPI`, `estadisticasAPI`: agrupaciones de funciones por dominio de negocio.
- `isAuthenticated()`, `getAuthToken()`, `clearAuthToken()`: helpers de sesión.
- `getRedirectPath(user)`: decide la ruta de redirección post-login según `tipo_usuario`.
- `cn(...inputs)`: combina clases CSS condicionales.

## Patrones utilizados
- Módulo de API por dominio (Repository-like) sobre un wrapper HTTP único.
- Result object (`{ ok, status, data }`) en lugar de excepciones para errores HTTP esperados.
- Guard clauses para verificar token antes de llamadas autenticadas.

## Posibles mejoras
- Los `console.log` de depuración (tokens, respuestas completas) están presentes en producción; deberían eliminarse o condicionarse a un modo debug.
- `API_ENDPOINTS.TEACHING` y `API_ENDPOINTS.QUESTIONS` están declarados como "para futuras implementaciones" pero no se usan en ningún módulo; evaluar si eliminarlos o completarlos.
- Los tipos `any` en `updateUser`, `createCourse`, `analyzeAttention`, etc. podrían tipar mejor los payloads (hay warning de ESLint `no-explicit-any` activo).
- Unificar el manejo de reintentos/backoff y timeouts, actualmente ausente.
- Extraer la lógica de manejo de 401 + limpieza de token a un interceptor reutilizable para evitar duplicación en cada función de `estadisticasAPI`.

## Notas técnicas
- El token se guarda y lee siempre desde `localStorage`, protegido con verificación `typeof window !== 'undefined'` por ser código que también podría ejecutarse en el servidor (Next.js SSR/RSC boundary), aunque todos los archivos que lo usan son `"use client"`.
- El formato de header de autenticación es `Authorization: Token <token>` (esquema DRF TokenAuthentication de Django), no `Bearer`.
