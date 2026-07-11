# app/login

## Propósito
Ruta `/login`: formulario de inicio de sesión.

## Responsabilidades
- Capturar usuario/contraseña y autenticar mediante `useAuth().login`.
- Redirigir según el tipo de usuario devuelto (`getRedirectPath`) tras un login exitoso.
- Mostrar mensajes de éxito provenientes de query params (p. ej. tras registrarse) y mensajes de error de credenciales.

## Arquitectura
Página cliente dividida en `LoginForm` (usa `useSearchParams`, por lo que se envuelve en `<Suspense>`) y `LoginPageSkeleton` como fallback, expuestas a través del componente por defecto `LoginPage`.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `page.tsx` | Formulario de login, skeleton de carga y wrapper con `Suspense`. | `@/contexts/AuthContext`, `@/lib/api` (`getRedirectPath`), `next/navigation` (`useSearchParams`) |

## Flujo de funcionamiento
1. Al montar, lee el query param `message` (por ejemplo, viniendo de `/register`) y lo muestra como mensaje de éxito.
2. Al enviar el formulario, llama `login(username, password)`; si `result.success`, calcula `getRedirectPath(result.user)` y navega ahí (`/admin`, `/teacher` o `/dashboard`).
3. Si falla, muestra "Credenciales incorrectas" o un error de conexión genérico.

## Dependencias
- `@/contexts/AuthContext`, `@/lib/api`, componentes `@/components/ui/*`, `next/navigation`.

## Dependientes
Destino de redirección desde casi toda la app cuando no hay sesión (`router.push('/login')`); enlazado desde `/register` y desde la landing page.

## Clases y funciones principales
- `LoginForm()`, `LoginPageSkeleton()`, `LoginPage()` (componente exportado por defecto).

## Patrones utilizados
- `Suspense` boundary requerido por Next.js al usar `useSearchParams` en una página estática/dinámica.
- Botón de "Iniciar sesión con Google" presente en la UI pero sin `onClick` implementado (solo visual).

## Posibles mejoras
- El botón de login con Google no tiene funcionalidad; implementarlo o quitarlo para no confundir al usuario.
- No hay validación de formato de usuario/contraseña en el cliente antes de enviar.

## Notas técnicas
- `getRedirectPath` vive en `@/lib/api` en vez de en `@/contexts/AuthContext`, aunque conceptualmente es lógica de sesión; se mantiene así para no romper otros imports existentes durante esta limpieza.
