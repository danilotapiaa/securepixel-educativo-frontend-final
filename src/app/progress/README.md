# app/progress

## Propósito
Ruta `/progress`: vista de progreso del estudiante (módulos, historial emocional, logros y estadísticas).

## Responsabilidades (según diseño actual)
- Mostrar progreso general, por módulo, historial de estados emocionales, logros desbloqueados y estadísticas de evaluación en pestañas.

## Arquitectura
Página cliente de una sola vista con `Tabs` (Módulos, Análisis Emocional, Logros, Estadísticas). **Toda la información mostrada es actualmente un objeto mock local** (`overallProgress`, `moduleProgress`, `emotionalHistory`, `achievements`) definido dentro del propio componente; no hay ninguna llamada a `@/lib/api` en este archivo.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `page.tsx` | Vista de progreso con datos de ejemplo estáticos (no conectada a la API real). | Solo componentes `@/components/ui/*` y `lucide-react`; ninguna dependencia de `@/lib/api` |

## Flujo de funcionamiento
Render estático: no hay `useEffect`, `useState` de datos, ni llamadas de red. Los enlaces "Continuar Aprendizaje"/"Evaluación" en cada módulo apuntan a `/learning/[slug-del-nombre]` y `/evaluation/[slug-del-nombre]`, generados con `.toLowerCase().replace(/\s+/g, "-")`, que **no corresponden a IDs reales de tema** usados en el resto de la app (allí se usan IDs numéricos de `topicAPI`).

## Dependencias
- Componentes `@/components/ui/*`, `lucide-react`, `next/link`.

## Dependientes
Enlazada desde `/dashboard` ("Ver Progreso") y desde sí misma (pestañas internas).

## Clases y funciones principales
- `ProgressPage()`.

## Patrones utilizados
- Ninguno relevante más allá de composición de UI; es la página con menor integración de todo el proyecto.

## Posibles mejoras
- **Prioridad alta**: conectar esta página a datos reales (progreso por tema/curso, historial de emociones vía `estadisticasAPI`, logros calculados) siguiendo el mismo patrón usado en `/dashboard` y `/admin`.
- Los enlaces generados por slug de nombre de módulo (`/learning/${slug}`) no coinciden con el esquema de rutas dinámicas por ID numérico usado en el resto del proyecto (`/learning/[topicId]`); si se conecta a datos reales, deben generarse con el ID real del tema/curso.
- Evaluar si esta ruta debe marcarse como "Próximamente" en la navegación mientras no tenga datos reales, para no confundir a los usuarios con métricas ficticias.

## Notas técnicas
- Es, junto con `results/[module]`, una de las dos páginas identificadas como no conectadas a la API real durante esta auditoría; no se eliminó porque es una ruta pública enlazada activamente desde `/dashboard`.
