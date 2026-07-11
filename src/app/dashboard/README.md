# app/dashboard

## Propósito
Ruta `/dashboard`: panel principal del estudiante.

## Responsabilidades
- Mostrar el curso asignado al estudiante (`user.curso`) y sus temas (`topicAPI.getAllTopics`, filtrados y ordenados por `orden`).
- Mostrar accesos directos a Evaluación Adaptativa, Aprendizaje y Progreso.
- Mostrar el análisis emocional del propio estudiante (`estadisticasAPI.getReporteEmocionesEstudiante`), que no requiere ID porque el backend identifica al usuario por token.
- Informar cuando el estudiante no tiene curso asignado.

## Arquitectura
Página cliente de un solo panel (sin pestañas), con secciones: cabecera de estadísticas rápidas, lista de temas del curso y barra lateral con acciones rápidas y análisis emocional.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `page.tsx` | Dashboard del estudiante. | `@/lib/api` (`topicAPI`, `courseAPI`, `estadisticasAPI`, `isAuthenticated`), `@/contexts/AuthContext`, `@/types/estadisticas` |

## Flujo de funcionamiento
1. Si no hay `user`, redirige a `/login`.
2. Si `user.curso` existe, `loadUserCourse` y `loadCourseTopics` corren en paralelo; al terminar, se llama `loadStudentEmotionStats()`.
3. `loadCourseTopics` pide **todos** los temas y filtra en el cliente los que pertenecen al curso del usuario, ordenándolos por `orden`.
4. El progreso general mostrado (`courseTopics.length * 20 / courseTopics.length`) es un cálculo trivial que siempre da 20% si hay temas y 0% si no — no refleja avance real del estudiante.
5. Cada tema enlaza a `/learning/[id]` con una etiqueta de estado (Completado/En Progreso/Disponible) basada únicamente en el índice del tema en la lista, no en datos reales de progreso.

## Dependencias
- `@/lib/api`, `@/contexts/AuthContext`, `@/types/estadisticas`, componentes `@/components/ui/*`.

## Dependientes
Destino de `getRedirectPath()` para `tipo_usuario` de alumno (por defecto); enlazado desde `/learning/[module]` y `/evaluation/[module]` como "Volver al Dashboard".

## Clases y funciones principales
- `DashboardPage()`.
- `loadUserCourseAndTopics`, `loadUserCourse`, `loadCourseTopics`, `loadStudentEmotionStats`, `handleLogout`.

## Patrones utilizados
- Carga en cascada: primero curso/temas, luego estadísticas de emociones (no en paralelo con lo anterior, sí depende de éxito previo).
- Fallback silencioso (solo `console.log`) si las estadísticas de emociones fallan por 401, sin bloquear el resto del dashboard.

## Posibles mejoras
- El "Progreso Total" y las etiquetas de estado por tema (Completado/En Progreso) son placeholders basados en el índice de la lista, no en datos reales de evaluaciones aprobadas; deberían calcularse a partir de `pruebaAPI`/resultados reales.
- Filtrar temas en el cliente después de traer todos los temas del sistema es ineficiente si el catálogo crece; convendría un endpoint que filtre por curso en el backend.
- Numerosos `console.log` de depuración.

## Notas técnicas
- Es la única página, junto con `reports/general`, que consume `getReporteEmocionesEstudiante()` sin requerir ID en la URL, ya que el backend usa el token para identificar al estudiante autenticado (ver `ESTADISTICAS_INTEGRATION.md`).
