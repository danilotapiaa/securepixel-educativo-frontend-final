# contexts

## Propósito
Proveer estado de autenticación global a toda la aplicación mediante React Context.

## Responsabilidades
- Mantener el usuario autenticado en memoria (`user`) y su estado de carga (`isLoading`).
- Exponer `login`, `logout` y `register` como funciones de alto nivel que envuelven las llamadas a `userAPI`.
- Verificar la sesión existente al montar la aplicación (lee el token de `localStorage` y llama a `userAPI.getCurrentUser()`).
- Proteger el acceso a `localStorage`/`window` para evitar errores de hidratación en Next.js (patrón `mounted`).

## Arquitectura
Un único `AuthContext` creado con `createContext`, un `AuthProvider` que envuelve `children` en `src/app/layout.tsx`, y un hook `useAuth()` que lanza un error explícito si se usa fuera del proveedor. La lógica de red se delega íntegramente a `@/lib/api` (`userAPI`); este contexto no hace `fetch` directamente.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `AuthContext.tsx` | Define `AuthProvider`, `useAuth()`, y el tipo `User`/`AuthContextType`. | `@/lib/api` (`userAPI`), `localStorage` |

## Flujo de funcionamiento
1. `RootLayout` (`src/app/layout.tsx`) envuelve toda la app en `<AuthProvider>`.
2. Al montar, `AuthProvider` marca `mounted = true` y luego, en un segundo efecto, revisa si hay `token` en `localStorage`; si existe, pide el perfil actual (`userAPI.getCurrentUser`) y setea `user`.
3. Las páginas usan `useAuth()` para leer `user`/`isLoading` y decidir si redirigen a `/login` o muestran contenido protegido (cada página implementa su propia guarda, ver "Posibles mejoras").
4. `login()` guarda el token, obtiene el perfil completo y actualiza `user` + `localStorage.user`.
5. `logout()` llama al backend y, en el bloque `finally`, limpia siempre el estado local y el `localStorage`, incluso si la llamada de red falla.

## Dependencias
- `@/lib/api`: `userAPI.login`, `userAPI.logout`, `userAPI.register`, `userAPI.getCurrentUser`.
- `localStorage` del navegador (protegido con verificación `typeof window`).

## Dependientes
- `src/app/layout.tsx` (monta el proveedor).
- Todas las páginas que llaman `useAuth()`: `admin`, `admin/courses`, `admin/settings`, `dashboard`, `teacher`, `login`, `reports/attention`, `reports/general`, `learning/[module]`.

## Clases y funciones principales
- `AuthProvider({ children })`: componente proveedor de contexto.
- `useAuth()`: hook de acceso; lanza `Error('useAuth must be used within an AuthProvider')` si se usa fuera del árbol envuelto.

## Patrones utilizados
- React Context + Provider pattern para estado de sesión global.
- Guard hook (`useAuth`) que fuerza el uso correcto del contexto.
- Protección de hidratación con estado `mounted` antes de tocar `localStorage`.

## Posibles mejoras
- No existe un guard de rutas centralizado (`useProtectedRoute` fue eliminado por estar vacío y sin uso); cada página repite manualmente `if (!user) router.push('/login')`. Sería más mantenible reintroducir un hook o layout de protección de rutas que use este contexto.
- El tipo `User` se redefine de forma similar (con variaciones) en varias páginas (`admin/courses`, `admin/settings`) en vez de importarse desde aquí.
- No hay manejo de refresco de token ni expiración proactiva; solo se reacciona a un 401 en la siguiente petición.

## Notas técnicas
- Este contexto es el único punto donde se decide qué pasa con `token`/`user` en `localStorage` de forma "oficial"; sin embargo, `lib/api.ts` también lee/limpia `token` directamente, por lo que ambos módulos deben mantenerse coordinados.
