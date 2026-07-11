# app/admin

## Propósito
Ruta `/admin`: panel principal del administrador del sistema SecurePixel.

## Responsabilidades
- Mostrar métricas globales del sistema (estudiantes, evaluaciones, uptime, precisión IA, tiempo de respuesta) obtenidas de `estadisticasAPI.getAdminDashboardStats()`.
- Mostrar la correlación emoción-rendimiento usando `estadisticasAPI.getReporteEmocionesEstudiante()`.
- Ofrecer navegación a gestión de cursos (`/admin/courses`), configuración/usuarios (`/admin/settings`) y reportes (`/reports/general`, `/reports/attention`).
- Cerrar sesión (`logout` del `AuthContext`).

## Arquitectura
Página cliente (`"use client"`) de una sola vista con pestañas (`Tabs`: Análisis, Estudiantes, Sistema, Reportes). Cada pestaña mezcla datos reales (analítica de emociones, reportes) con datos de ejemplo estáticos (lista de estudiantes, alertas del sistema, reportes recientes) que aún no están conectados a un endpoint real.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `page.tsx` | Dashboard de administrador con pestañas de análisis, estudiantes, sistema y reportes. | `@/lib/api` (`estadisticasAPI`, `isAuthenticated`), `@/contexts/AuthContext`, `@/types/estadisticas` |
| `loading.tsx` | Fallback de Suspense (retorna `null`) mientras carga la ruta. | `next` (convención `loading.tsx`) |

## Flujo de funcionamiento
1. Al montar, `loadAdminStats()` verifica `isAuthenticated()` y, si hay sesión, dispara en paralelo `getAdminDashboardStats`, `getReporteEstadisticasGenerales` y `getReporteEmocionesEstudiante`.
2. Los datos de emociones se transforman con `generateEmotionCorrelationData()` y `translateEmotion()` para mostrar una tabla de correlación emoción→calificación (escala 0-20).
3. Si cualquier llamada responde 401, se muestra un mensaje de "sesión expirada" (no hay redirección automática forzada en esta página, a diferencia de `reports/general`).
4. Los enlaces del header y de la pestaña "Reportes" navegan a las subrutas relacionadas.

## Dependencias
- `@/lib/api`, `@/contexts/AuthContext`, `@/types/estadisticas`, componentes de `@/components/ui/*`, `lucide-react`.

## Dependientes
Ninguna otra ruta depende de esta; es un destino de navegación desde `getRedirectPath()` (login) para `tipo_usuario === 'administrador'` y desde los enlaces en `admin/courses` y `admin/settings` ("Volver al Panel").

## Clases y funciones principales
- `AdminDashboard()`: componente de página.
- `loadAdminStats`, `generateEmotionCorrelationData`, `translateEmotion`, `getEmotionColor`, `handleLogout`.

## Patrones utilizados
- Carga de datos en paralelo con `Promise.all`.
- Fallback a datos mock cuando la API no responde (`systemStats` combina `adminStats` real con valores por defecto).

## Posibles mejoras
- No verifica el rol del usuario (`tipo_usuario === 'administrador'`) antes de renderizar, a diferencia de `admin/courses` y `admin/settings`; cualquier usuario autenticado podría acceder a `/admin` directamente por URL.
- Las listas de "Estudiantes", "Alertas del Sistema" y "Reportes Recientes" son datos estáticos de ejemplo (`recentAlerts`, la tabla de estudiantes hardcodeada); deberían conectarse a endpoints reales o eliminarse si no aplican.
- Numerosos `console.log` de depuración deberían retirarse.

## Notas técnicas
- El archivo importa tipos que no todos se usan directamente en el render final (`ReporteAtencionEstudiantes` se declara en el estado pero nunca se carga aquí; el reporte de atención se maneja en `/reports/attention`).
