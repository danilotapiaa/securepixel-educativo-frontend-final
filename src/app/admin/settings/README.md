# app/admin/settings

## Propósito
Ruta `/admin/settings`: gestión de usuarios del sistema (ver, filtrar, editar rol/curso/contraseña) para el rol administrador.

## Responsabilidades
- Listar todos los usuarios (`apiRequest(API_ENDPOINTS.USERS_LIST)`), con conteos por tipo (estudiante, profesor, administrador).
- Buscar/filtrar usuarios por nombre, apellido, email o username, y por pestaña de tipo.
- Editar datos básicos de un usuario, su tipo (`tipo_usuario`), su curso asignado (si es alumno) y opcionalmente su contraseña (`userAPI.changePassword`).
- Cargar la lista de cursos (`courseAPI.getAllCourses`) para poder asignar curso a un estudiante.

## Arquitectura
Página cliente con tabla editable inline: cada fila cambia a modo edición (inputs/`select`) cuando `editingUser?.id === user.id`.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `page.tsx` | Tabla de gestión de usuarios con edición inline. | `@/lib/api` (`apiRequest`, `API_ENDPOINTS`, `courseAPI`, `userAPI`), `@/contexts/AuthContext` |
| `loading.tsx` | Fallback de Suspense (retorna `null`). | `next` (convención `loading.tsx`) |

## Flujo de funcionamiento
1. Si no hay `user` en el contexto, redirige a `/login` (no valida explícitamente el rol de administrador en esta página, a diferencia de `admin/courses`).
2. `loadUsersAndCourses()` dispara `loadUsers()` y `loadCourses()` en paralelo.
3. `loadUsers()` intenta el endpoint principal y, si responde 404, prueba un endpoint alternativo derivado quitando `/usuarios` de la URL (fallback heurístico).
4. Al guardar un usuario (`handleSaveUser`), primero actualiza sus datos (`PUT /usuarios/update/:id`) y, si se ingresó una nueva contraseña, la cambia por separado (`userAPI.changePassword`).
5. Un panel de depuración (`<details>`) muestra token disponible, usuario autenticado y endpoint usado cuando hay error.

## Dependencias
- `@/lib/api`, `@/contexts/AuthContext`, componentes `@/components/ui/*`.

## Dependientes
Enlazada desde el header de `/admin` ("Configuración"); el botón "Volver al Panel" regresa a `/admin`.

## Clases y funciones principales
- `AdminSettingsPage()`.
- `getUserType`, `loadUsersAndCourses`, `loadCourses`, `loadUsers`, `filterUsers`, `handleEditUser`, `handleSaveUser`, `handleCancelEdit`, `getUserTypeBadge`, `getCourseName`, `getTabCounts`.

## Patrones utilizados
- Fallback de endpoint alternativo ante 404.
- Edición inline por fila en tabla (en vez de modal/formulario separado).
- Guard clauses defensivas (`Array.isArray(users)`) antes de filtrar/contar, para tolerar respuestas inesperadas del backend.

## Posibles mejoras
- No verifica `tipo_usuario === 'administrador'`, solo que exista sesión; cualquier usuario autenticado podría llegar a esta URL directamente.
- Duplica la función `getUserType` presente también en `admin/courses/page.tsx`; buena candidata a extraerse a un helper compartido (p. ej. `src/lib/users.ts`).
- El endpoint "alternativo" ante 404 (`USERS_LIST.replace('/usuarios', '')`) es fragil y depende de la forma exacta de la URL; documentar por qué existe o eliminarlo si ya no aplica.

## Notas técnicas
- El campo `curso` solo se envía en la actualización si `tipo_usuario === 'alumno'` y hay un curso seleccionado, evitando asignar curso a profesores/administradores.
