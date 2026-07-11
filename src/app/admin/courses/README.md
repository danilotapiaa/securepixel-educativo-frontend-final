# app/admin/courses

## Propósito
Ruta `/admin/courses`: CRUD completo de cursos y temas para el rol administrador.

## Responsabilidades
- Listar, crear, editar y eliminar cursos (`courseAPI`) asignando un profesor y un rango de dificultad.
- Listar, crear, editar y eliminar temas (`topicAPI`), asociados a un curso y con contenido en Markdown.
- Resolver y mostrar el nombre del profesor asignado a cada curso a partir de la lista de usuarios (`userAPI.getAllUsers`).
- Restringir el acceso a usuarios con `tipo_usuario === 'administrador'`.

## Arquitectura
Página cliente con `Tabs` (Cursos / Temas), cada una con su propia lista, formulario de alta/edición inline y validaciones básicas antes de guardar (campos obligatorios, dificultad mínima ≤ máxima).

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `page.tsx` | Gestión de cursos y temas (CRUD) para administradores. | `@/lib/api` (`courseAPI`, `topicAPI`, `userAPI`), `@/contexts/AuthContext` |

## Flujo de funcionamiento
1. En el efecto de montaje, si no hay `user` redirige a `/login`; si `user.tipo_usuario !== 'administrador'` redirige a `/dashboard`.
2. `loadInitialData()` carga en paralelo cursos, temas y profesores (filtrando usuarios cuyo `tipo_usuario` calculado sea `'profesor'`).
3. Los formularios de curso/tema usan estado local (`courseForm`, `topicForm`) y al guardar llaman a `courseAPI`/`topicAPI` (crear o actualizar según haya `editingCourse`/`editingTopic`), luego recargan las listas.
4. Eliminar aplica una actualización optimista del estado local (`setCourses`/`setTopics` filtrando el id) independientemente de si la llamada de red tuvo éxito total, para no bloquear la UI.

## Dependencias
- `@/lib/api` (`courseAPI`, `topicAPI`, `userAPI`), `@/contexts/AuthContext`, componentes `@/components/ui/*`.

## Dependientes
Enlazada desde el header de `/admin` ("Gestión de Cursos"); el botón "Volver al Panel" regresa a `/admin`.

## Clases y funciones principales
- `AdminCoursesPage()`.
- `loadCourses`, `loadTopics`, `loadTeachers`, `getUserType`, `handleSaveCourse`, `handleDeleteCourse`, `handleSaveTopic`, `handleDeleteTopic`, `getTeacherName`, `getCourseName`.

## Patrones utilizados
- Actualización optimista de UI en operaciones de borrado.
- Formularios controlados con un solo objeto de estado por entidad.
- Fallback de nombre de profesor en cascada: `first_name + last_name` → `@username` → `email` → `Usuario ID: X`.

## Posibles mejoras
- Definiciones de interfaz `Course`, `Topic`, `User` duplicadas respecto a otras páginas (`admin/settings`, `dashboard`, `teacher`); candidatas a moverse a `src/types/`.
- Gran volumen de `console.log` de depuración que debería limpiarse antes de producción.
- El manejo de errores en `handleDeleteCourse`/`handleDeleteTopic` actualiza el estado local incluso si la petición falla, lo que puede desincronizar la UI del backend real; convendría revertir en caso de error confirmado.

## Notas técnicas
- La dificultad de curso se valida en el cliente (`dificultadMinima <= dificultadMaxima`, rango 0-10) pero no hay indicios de validación equivalente en el backend documentada aquí.
