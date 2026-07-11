# app/reports/attention

## Propósito
Ruta `/reports/attention`: reporte de atención (parpadeos/ángulo de cabeza) y emociones de un estudiante específico, seleccionable desde una lista.

## Responsabilidades
- Restringir el acceso a `tipo_usuario === 'administrador'`.
- Cargar la lista de estudiantes (`userAPI.getAllUsers`, filtrando `tipo_usuario === 'alumno'`) con buscador por nombre/email.
- Al seleccionar un estudiante, cargar su reporte de atención (`estadisticasAPI.getReporteAtencionEstudiantes(studentId)`), que sí requiere el ID en la URL (a diferencia del reporte de emociones del propio estudiante).
- Calcular métricas derivadas: nivel de atención promedio, agregación de emociones detectadas, formato legible de los momentos de distracción.

## Arquitectura
Página cliente con dos vistas alternadas dentro del mismo componente: (1) lista/buscador de estudiantes, (2) reporte detallado del estudiante seleccionado (sesiones de lectura + análisis de emociones agregado).

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `page.tsx` | Selector de estudiante y reporte de atención/emociones detallado. | `@/lib/api` (`estadisticasAPI`, `isAuthenticated`, `userAPI`), `@/contexts/AuthContext`, `@/types/estadisticas` |

## Flujo de funcionamiento
1. Si no hay `user` o no es administrador, redirige.
2. `loadStudents()` carga y filtra la lista de estudiantes.
3. Al hacer clic en un estudiante, `loadReporteAtencion(studentId)` llama a la API y guarda `selectedStudentId`/`reporteAtencion`.
4. `calcularPromedioAtencion` deriva un "nivel de atención" (0-100%) a partir de la proporción de sesiones sin eventos de ojos cerrados (no promedia el número de eventos, solo si hubo o no eventos por sesión).
5. `procesarEmociones` suma las emociones detectadas across todas las sesiones para mostrar un desglose porcentual con color por emoción.
6. Un botón "Volver a la Lista" limpia `selectedStudentId`/`reporteAtencion` para regresar a la vista de selección.

## Dependencias
- `@/lib/api`, `@/contexts/AuthContext`, `@/types/estadisticas`, componentes `@/components/ui/*`.

## Dependientes
Enlazada desde `/admin` (tarjeta "Atención de Estudiantes").

## Clases y funciones principales
- `ReporteAtencionPage()`.
- `loadStudents`, `loadReporteAtencion`, `calcularPromedioAtencion`, `procesarEmociones`, `obtenerColorEmocion`, `formatearTiempo`, `getAttentionLevelColor`, `getAttentionLevelLabel`.

## Patrones utilizados
- Vista maestro-detalle (lista de estudiantes → reporte individual) dentro de una sola página, sin ruta anidada adicional.

## Posibles mejoras
- `calcularPromedioAtencion` es una heurística simple (binaria por sesión: "tuvo eventos" o no) que no pondera la cantidad de eventos ni su duración; podría refinarse con los vectores reales de tiempo.
- El botón "Descargar" no tiene implementación (similar a `reports/general`).
- No usa `useClientOnly()` como sí hace `reports/general`; alinear el criterio de protección de hidratación entre ambas páginas de reportes.

## Notas técnicas
- Esta es la única vista donde `estadisticasAPI.getReporteAtencionEstudiantes` se usa con un ID explícito de estudiante, reflejando el cambio de contrato documentado en `ESTADISTICAS_INTEGRATION.md` (antes no requería ID, ahora sí).
