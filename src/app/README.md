# app

## Propósito
Raíz del Next.js App Router: define el layout global, la landing page pública y el árbol de rutas de la aplicación SecurePixel (plataforma de aprendizaje de ciberseguridad con análisis emocional).

## Responsabilidades
- Configurar el `<html>`/`<body>` global, fuentes (Geist) y metadatos (`title`, `description`).
- Envolver toda la aplicación en `AuthProvider` (contexto de autenticación).
- Servir la landing page pública (`/`).
- Alojar cada ruta de la aplicación como subcarpeta (convención de Next.js App Router: una carpeta = un segmento de URL, `page.tsx` = vista, `loading.tsx` = estado de carga con Suspense).

## Arquitectura
Next.js App Router. Cada subcarpeta bajo `app/` (excepto ficheros especiales como `layout.tsx`, `globals.css`, `favicon.ico`) representa una ruta pública o protegida. Las carpetas con corchetes (`[module]`) son segmentos dinámicos. **Estas carpetas de rutas no se renombraron** durante la reorganización porque sus nombres ya son descriptivos y renombrarlas rompería URLs públicas y enlaces (`Link href="/admin"`, etc.) sin necesidad.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `layout.tsx` | Layout raíz: fuentes Geist, metadata SEO, envuelve `children` en `AuthProvider`. | `@/contexts/AuthContext`, `next/font/google` |
| `page.tsx` | Landing page pública (`/`) con hero, características y CTAs a `/login` y `/register`. | `@/components/ui/button`, `@/components/ui/card`, `lucide-react` |
| `globals.css` | Estilos globales, variables de tema (Tailwind v4 + tema oscuro) y reset base. | `tailwindcss`, `tw-animate-css` |
| `favicon.ico` | Ícono de la aplicación (convención especial de Next.js). | — |

## Flujo de funcionamiento
1. Next.js renderiza `layout.tsx` una vez por toda la sesión de navegación, montando `AuthProvider`.
2. Según la URL solicitada, Next.js resuelve la subcarpeta correspondiente y renderiza su `page.tsx` (con `loading.tsx` como fallback de Suspense si existe).
3. Las rutas protegidas (`admin`, `dashboard`, `teacher`, `reports/*`, `learning/*`, `evaluation/*`) verifican `user` vía `useAuth()` dentro de cada página y redirigen a `/login` si no hay sesión o el rol no corresponde.

## Dependencias
- `next` (App Router, `next/font`, `next/navigation`, `next/link`).
- `@/contexts/AuthContext` para sesión global.
- Subcarpetas hijas descritas en sus propios README.

## Dependientes
Ninguno (es la raíz de la aplicación); consumido directamente por el runtime de Next.js.

## Clases y funciones principales
- `RootLayout({ children })`: layout raíz.
- `HomePage()`: landing page pública.

## Patrones utilizados
- Next.js App Router (carpetas = rutas, `page.tsx`/`loading.tsx`/segmentos dinámicos `[param]`).
- Context Provider global envolviendo el árbol de la app.
- Guard de autenticación "por página" en vez de middleware o layout protegido centralizado (ver mejoras en `src/contexts/README.md`).

## Posibles mejoras
- No existe un `middleware.ts` ni layouts anidados (`app/(protected)/layout.tsx`) que centralicen la protección de rutas; hoy cada página repite `if (!user) router.push('/login')`. Introducir un route group `(protected)` con su propio layout reduciría duplicación sin afectar las URLs actuales.
- No hay página `not-found.tsx` ni `error.tsx` personalizados a nivel raíz.
- `src/app/progress/page.tsx` y `src/app/results/[module]/page.tsx` muestran datos completamente mock (no conectados a la API real), a diferencia del resto de páginas de la carpeta; deberían integrarse con `pruebaAPI`/`estadisticasAPI` o marcarse explícitamente como "próximamente".

## Notas técnicas
- El proyecto usa Tailwind CSS v4 (`@import "tailwindcss"` en `globals.css`), no el `tailwind.config.js` clásico de v3.
- No se renombró ninguna carpeta dentro de `app/` para preservar la estabilidad de las URLs (`/admin`, `/dashboard`, `/login`, `/register`, `/progress`, `/teacher`, `/evaluation/[module]`, `/learning/[module]`, `/results/[module]`, `/reports/attention`, `/reports/general`, `/admin/courses`, `/admin/settings`).
