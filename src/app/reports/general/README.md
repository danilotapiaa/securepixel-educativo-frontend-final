# app/reports/general

## Propósito
Ruta `/reports/general`: reporte de estadísticas generales del sistema (estudiantes, lecciones, promedio general, tiempo de estudio) desglosado por curso y por profesor.

## Responsabilidades
- Restringir el acceso a `tipo_usuario === 'administrador'`.
- Cargar `estadisticasAPI.getReporteEstadisticasGenerales()` y mostrar métricas globales, tablas por curso y por profesor.
- Prevenir errores de hidratación con `useClientOnly()` antes de evaluar el estado de sesión.

## Arquitectura
Página cliente de una sola vista (sin pestañas): tarjetas de métricas principales, dos tarjetas de progreso/resumen y dos tablas (`estadisticas_por_curso`, `estadisticas_por_profesor`).

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `page.tsx` | Reporte de estadísticas generales del sistema. | `@/lib/api` (`estadisticasAPI`, `isAuthenticated`), `@/contexts/AuthContext`, `@/types/estadisticas`, `@/hooks/useClientOnly` |

## Flujo de funcionamiento
1. Espera a que `mounted` (de `useClientOnly`) sea `true` antes de evaluar `user`.
2. Si no hay `user`, redirige a `/login`; si no es administrador, redirige a `/dashboard`.
3. `loadReporteGeneral()` verifica `isAuthenticated()` y llama `estadisticasAPI.getReporteEstadisticasGenerales()`.
4. Renderiza métricas con `?? 0` como fallback defensivo ante campos ausentes, y tablas iterando `Object.entries(reporteGeneral.estadisticas_por_curso / estadisticas_por_profesor)`.
5. El botón "Descargar" solo hace `console.log('Descargando reporte...')` (funcionalidad pendiente, documentada también en `ESTADISTICAS_INTEGRATION.md`).

## Dependencias
- `@/lib/api`, `@/contexts/AuthContext`, `@/types/estadisticas`, `@/hooks/useClientOnly`, componentes `@/components/ui/*`.

## Dependientes
Enlazada desde `/admin` (tarjeta "Estadísticas Generales").

## Clases y funciones principales
- `ReporteEstadisticasPage()`.
- `loadReporteGeneral`, `handleDownloadReport`.

## Patrones utilizados
- Uso explícito de `useClientOnly()` como guarda de hidratación antes de cualquier lógica dependiente de `localStorage`/redirecciones (patrón documentado en `ESTADISTICAS_INTEGRATION.md` como solución a errores de hidratación).

## Posibles mejoras
- Implementar la descarga real del reporte (PDF/Excel), pendiente desde la integración original.
- Es la única página de reportes que usa `useClientOnly`; `reports/attention` no lo usa pese a tener necesidades similares de protección de rutas — unificar el criterio entre ambas.

## Notas técnicas
- Los umbrales de "bueno/malo" para el promedio (`Badge variant={stats.promedio_general >= 10 ? "default" : "destructive"}`) asumen una escala 0-20, documentada en `ESTADISTICAS_INTEGRATION.md`.
