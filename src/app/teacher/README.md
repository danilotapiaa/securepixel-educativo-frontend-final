# app/teacher

## Propósito
Ruta `/teacher`: panel principal del profesor.

## Responsabilidades
- Mostrar estadísticas de la clase del profesor (`estadisticasAPI.getProfesorDashboardStats`): estudiantes, evaluaciones completadas/incompletas, promedio, reprobados, cursos.
- Listar los cursos donde el usuario actual es el profesor asignado (filtrando `courseAPI.getAllCourses()` por `course.profesor === user.id`).
- CRUD de temas (crear/editar/eliminar) restringido a los cursos propios del profesor.
- Mostrar alertas y recomendaciones (actualmente datos de ejemplo) y accesos a generación de reportes de clase.

## Arquitectura
Página cliente con `Tabs` (Estudiantes, Módulos, Gestión de Temas, Alertas, Reportes). La pestaña "Gestión de Temas" es la única con CRUD real conectado a la API; el resto de pestañas combinan datos reales (`classStats`) con datos de ejemplo estáticos (`studentPerformance`, `moduleProgress`, `alerts`).

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `page.tsx` | Dashboard de profesor con estadísticas y gestión de temas de sus cursos. | `@/lib/api` (`courseAPI`, `topicAPI`, `estadisticasAPI`, `isAuthenticated`), `@/contexts/AuthContext`, `@/types/estadisticas` |
| `loading.tsx` | Fallback de Suspense (retorna `null`). | `next` (convención `loading.tsx`) |

## Flujo de funcionamiento
1. Redirige a `/login` si no hay `user`, o a `/dashboard` si `user.tipo_usuario !== 'profesor'`.
2. `loadTeacherData()` carga cursos y temas en paralelo; `loadProfesorStats()` carga las estadísticas del profesor.
3. Al guardar un tema (`handleSaveTopic`), valida que el curso seleccionado esté en `teacherCourses` (no se permite agregar temas a cursos ajenos) antes de llamar `topicAPI.createTopic`/`updateTopic`.
4. `classStats` combina los valores de `profesorStats` con `0` como fallback si aún no cargó.

## Dependencias
- `@/lib/api`, `@/contexts/AuthContext`, `@/types/estadisticas`, componentes `@/components/ui/*`.

## Dependientes
Destino de `getRedirectPath()` para `tipo_usuario === 'profesor'`.

## Clases y funciones principales
- `TeacherDashboard()`.
- `loadProfesorStats`, `loadTeacherData`, `loadTeacherCourses`, `loadTopics`, `handleAddTopic`, `handleEditTopic`, `handleSaveTopic`, `handleDeleteTopic`, `handleCancelTopic`.

## Patrones utilizados
- Autorización a nivel de UI verificando pertenencia del curso (`teacherCourses.some(...)`) antes de permitir la edición de un tema.

## Posibles mejoras
- Las pestañas "Estudiantes", "Módulos" y "Alertas" usan datos de ejemplo (`studentPerformance`, `moduleProgress`, `alerts`) sin conexión a la API; deberían integrarse con datos reales o marcarse como en desarrollo.
- El badge del header ("Prof. Ana Rodríguez") está hardcodeado en vez de usar `user.first_name`/`user.last_name` del contexto de autenticación.

## Notas técnicas
- Esta es la única página con gestión de temas restringida por propiedad de curso; `admin/courses` permite gestionar temas de cualquier curso, mientras que aquí el profesor solo ve/edita los suyos.
