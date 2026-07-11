# types

## Propósito
Definiciones TypeScript compartidas para las estructuras de datos que devuelve la API de estadísticas del backend.

## Responsabilidades
- Tipar las respuestas de los endpoints `/api/estadisticas/*` para dar autocompletado y seguridad de tipos a las páginas de dashboards y reportes.

## Arquitectura
Un único archivo con interfaces planas exportadas, sin lógica ni dependencias externas. Se importa por nombre (`import type { ... } from "@/types/estadisticas"`) desde `lib/api.ts` y desde las páginas que consumen esas respuestas.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `estadisticas.ts` | Interfaces `AdminDashboardStats`, `EstadisticasGlobales`, `EstadisticasPorEntidad`, `ReporteEstadisticasGenerales`, `ReporteAtencionEstudiantes`, `ReporteEmocionesEstudiante`, `ProfesorDashboardStats`. | Ninguna (solo TypeScript) |

## Flujo de funcionamiento
Estas interfaces se usan como anotación de tipo en `useState<T | null>()` y en el campo `data` de las respuestas de `estadisticasAPI` (`src/lib/api.ts`), y luego se destructuran directamente en el JSX de las páginas de reportes/dashboards.

## Dependencias
Ninguna en tiempo de ejecución; es un módulo puramente de tipos (`export interface`).

## Dependientes
- `src/lib/api.ts`
- `src/app/admin/page.tsx`
- `src/app/dashboard/page.tsx`
- `src/app/teacher/page.tsx`
- `src/app/reports/general/page.tsx`
- `src/app/reports/attention/page.tsx`

## Clases y funciones principales
No aplica (solo interfaces de datos).

## Patrones utilizados
- Tipos "espejo" (mirror types) del contrato JSON del backend Django, mantenidos manualmente en sincronía con la API real (ver `ESTADISTICAS_INTEGRATION.md` en la raíz para el historial de cambios de estos contratos).

## Posibles mejoras
- Generar estos tipos automáticamente desde el esquema del backend (OpenAPI/drf-spectacular) para evitar desincronización manual.
- Los campos opcionales de emociones (`contempt?`, `disgust?`, `surprise?`) sugieren que el tipo podría modelarse como `Record<string, number>` en vez de una interfaz fija, ya que la API puede añadir nuevas emociones.

## Notas técnicas
- `AdminDashboardStats.nota_promedio` y `n_cursos` se tipan como `string` aunque conceptualmente son numéricos/tiempo; esto refleja el formato real devuelto por el backend según la documentación en `ESTADISTICAS_INTEGRATION.md`.
