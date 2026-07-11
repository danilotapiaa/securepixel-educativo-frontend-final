# src

## Propósito
Directorio raíz del código fuente de la aplicación Next.js SecurePixel (frontend). Organiza el proyecto siguiendo la convención estándar de Next.js App Router + una separación clásica por capa (rutas, componentes, contexto, hooks, librería de acceso a datos, tipos).

## Responsabilidades
- Alojar todas las rutas de la aplicación (`app/`).
- Alojar componentes de UI reutilizables, tanto genéricos (`components/ui`) como de dominio (`components/`).
- Centralizar estado de sesión (`contexts/`), hooks transversales (`hooks/`), acceso a la API del backend (`lib/`) y tipos de datos (`types/`).

## Arquitectura
```
src/
├── app/        # Rutas Next.js App Router (páginas, layouts, loading states)
├── components/ # Componentes de dominio + subcarpeta ui/ (primitivas shadcn/ui)
├── contexts/   # React Context (sesión de autenticación)
├── hooks/      # Hooks reutilizables
├── lib/        # Cliente HTTP hacia el backend Django + utilidades
└── types/      # Tipos TypeScript de contratos de API
```
Cada carpeta tiene su propio `README.md` con el detalle de propósito, archivos, flujo y mejoras. Este archivo es solo el mapa de nivel superior.

## Archivos
No hay archivos sueltos directamente en `src/`; todo vive dentro de las subcarpetas descritas arriba.

## Flujo de funcionamiento
1. Next.js sirve las rutas definidas en `app/`.
2. Las páginas consumen `lib/api.ts` para hablar con el backend Django, tipando las respuestas con `types/estadisticas.ts` cuando aplica.
3. El estado de sesión global vive en `contexts/AuthContext.tsx` y se consulta con `useAuth()` desde cualquier página.
4. La interfaz se construye combinando componentes de `components/ui/*` (primitivas) y `components/EmotionTracker.tsx` (lógica de dominio de cámara/emociones).
5. `hooks/useClientOnly.ts` se usa puntualmente para evitar problemas de hidratación en páginas que dependen de `localStorage` antes de decidir qué renderizar.

## Dependencias
Ver `package.json` en la raíz del proyecto: Next.js 15, React 19, Tailwind CSS 4, Radix UI, `@mediapipe/tasks-vision`, `lucide-react`, `class-variance-authority`, `clsx`, `tailwind-merge`.

## Dependientes
Ninguno externo; es la raíz de código fuente consumida por el build de Next.js (`next dev`/`next build`).

## Clases y funciones principales
Ver los README de cada subcarpeta.

## Patrones utilizados
- Separación por capa (rutas / UI / estado / datos / tipos), estándar en proyectos Next.js + shadcn/ui.
- Alias de import `@/*` → `./src/*` configurado en `tsconfig.json`.

## Posibles mejoras
Ver la sección "Posibles mejoras" de cada subcarpeta; los puntos más relevantes a nivel de proyecto son: introducir una guarda de rutas centralizada (en vez de repetirla en cada página), tipar mejor los payloads `any` de `lib/api.ts`, y conectar `app/progress` y `app/results/[module]` a datos reales.

## Notas técnicas
Ninguna adicional a nivel de esta carpeta contenedora; ver el `README.md` de la raíz del proyecto para el árbol completo y el historial de cambios de esta reorganización.
