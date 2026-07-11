# app/register

## Propósito
Ruta `/register`: formulario de creación de cuenta de estudiante.

## Responsabilidades
- Capturar nombre, apellido, email, contraseña y confirmación.
- Autogenerar el `username` a partir del email (campo deshabilitado en la UI).
- Validar coincidencia de contraseñas y longitud mínima (8 caracteres) antes de llamar a la API.
- Registrar el usuario (`userAPI.register`) y redirigir a `/login` con un mensaje de éxito.

## Arquitectura
Página cliente de formulario único, sin sub-componentes.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `page.tsx` | Formulario de registro. | `@/lib/api` (`userAPI.register`), `next/navigation` |

## Flujo de funcionamiento
1. El usuario completa el formulario; al cambiar el campo `email`, se copia automáticamente a `username`.
2. Al enviar, se valida en el cliente que `password === confirmPassword` y `password.length >= 8`.
3. Se llama `userAPI.register({...})`; si es exitoso, redirige a `/login?message=Registro exitoso...`.
4. Si falla, muestra `response.data.message` o un error de conexión genérico.

## Dependencias
- `@/lib/api`, componentes `@/components/ui/*`.

## Dependientes
Enlazada desde `/login` ("Regístrate aquí") y desde la landing page (`/`).

## Clases y funciones principales
- `RegisterPage()`.
- `handleInputChange`, `handleSubmit`.

## Patrones utilizados
- Autogeneración de un campo derivado (`username` ← `email`) dentro del propio `onChange`.

## Posibles mejoras
- El botón "Registrarse con Google" es solo visual, sin `onClick`; igual que en `/login`.
- No hay indicador de fortaleza de contraseña más allá de la longitud mínima.
- El campo username deshabilitado podría confundir a usuarios que sí quieran elegir uno distinto al email; documentar la decisión de producto o permitir edición.

## Notas técnicas
- El backend espera `password_confirm` como nombre de campo (no `confirmPassword`), lo cual se traduce explícitamente en el payload enviado a `userAPI.register`.
