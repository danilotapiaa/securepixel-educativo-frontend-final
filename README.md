# SecurePixel — Frontend

Plataforma web educativa de ciberseguridad que combina aprendizaje adaptativo con análisis facial/emocional en el navegador (detección de parpadeo, ángulo de cabeza y expresión emocional vía cámara) para personalizar la experiencia de estudio y detectar niveles de atención durante lecciones y evaluaciones.

Este repositorio contiene el **frontend** (Next.js + React + TypeScript). Se conecta a un **backend Django** (no incluido en este repositorio) a través de una API REST autenticada por token.

> **Nota:** existe un proyecto hermano, `securepixel-educativo-frontend-v1`, que corresponde a una versión anterior/prototipo del mismo producto. Este repositorio (`securepixel-educativo-frontend-final`) es la versión más reciente y completa de la plataforma.

## Estado actual del proyecto

**Beta / en desarrollo activo — no es una versión de producción terminada.** Funciona de extremo a extremo (registro, login, gestión de cursos/temas, evaluaciones con monitoreo por cámara, dashboards y reportes con datos reales del backend), pero tiene limitaciones conocidas que cualquier colaborador o evaluador externo debería tener presentes:

- Las páginas `src/app/progress/page.tsx` y `src/app/results/[module]/page.tsx` renderizan **datos de ejemplo (mock)**, sin conexión real a la API todavía.
- La protección de rutas por rol (administrador/profesor/alumno) está **duplicada manualmente** en cada página en lugar de centralizarse en un middleware o layout protegido.
- El flujo de aprendizaje (`/learning/[module]`) abre **dos streams de cámara independientes** (uno para el preview de video, otro dentro del componente `EmotionTracker`) que deberían unificarse.
- Queda código de depuración (`console.log`) disperso en varios módulos, y algunos payloads de la API están tipados como `any` en vez de tipos estrictos.
- No hay tests automatizados configurados.

El detalle exhaustivo de cada uno de estos puntos, módulo por módulo, está documentado en el `README.md` de cada carpeta dentro de `src/` (ver "Documentación técnica" más abajo).

## Stack tecnológico

| Categoría | Tecnología |
|---|---|
| Framework | [Next.js 15](https://nextjs.org/) (App Router) |
| Lenguaje | TypeScript 5 |
| UI | React 19, Tailwind CSS 4, componentes [shadcn/ui](https://ui.shadcn.com/) sobre [Radix UI](https://www.radix-ui.com/) |
| Iconos | [lucide-react](https://lucide.dev/) |
| Visión por computador (en navegador) | [`@mediapipe/tasks-vision`](https://developers.google.com/mediapipe) (`FaceLandmarker`) para detección de parpadeo y orientación de cabeza |
| Utilidades de estilos | `class-variance-authority`, `clsx`, `tailwind-merge` |
| Backend consumido | API REST de Django con autenticación por token (no incluida en este repositorio) |
| Linting | ESLint 9 (flat config) + `eslint-config-next` |

## Requisitos previos

- Node.js 18.18+ (recomendado 20+)
- npm (el proyecto incluye `package-lock.json`; también hay `bun.lock` por si se prefiere [Bun](https://bun.sh/))
- Una instancia del backend Django de SecurePixel corriendo (por defecto se espera en `http://localhost:8000`)

## Instalación y ejecución

```bash
# 1. Clonar el repositorio
git clone <URL-del-repositorio>
cd securepixel-educativo-frontend-final

# 2. Instalar dependencias
npm install
# alternativa con Bun:
# bun install

# 3. Levantar el servidor de desarrollo
npm run dev
# -> http://localhost:3000
```

Otros scripts disponibles:

```bash
npm run build   # build de producción
npm run start   # servir el build de producción
npm run lint    # ESLint
```

### Variables de entorno

| Variable | Descripción | Valor por defecto |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | URL base del backend Django que expone la API REST. | `http://localhost:8000` |

Crea un archivo `.env.local` en la raíz si necesitas apuntar a un backend distinto del valor por defecto:

```bash
NEXT_PUBLIC_API_URL=https://tu-backend.example.com
```

## Funcionalidades principales

- **Autenticación** por token contra el backend Django, con tres roles: administrador, profesor y alumno.
- **Gestión de cursos y temas** (CRUD) para administradores y profesores.
- **Aprendizaje con monitoreo de atención**: mientras el estudiante lee un tema, la cámara analiza parpadeos y ángulo de cabeza en el propio navegador (el procesamiento es local vía MediaPipe; solo se envían métricas agregadas al backend, no video).
- **Evaluaciones adaptativas** con captura periódica de emoción vía cámara durante la prueba.
- **Dashboards y reportes** por rol: estadísticas generales del sistema, rendimiento por curso/profesor, correlación emoción-rendimiento y reporte de atención por estudiante.

## Estructura del repositorio

```
securepixel-educativo-frontend-final/
├── ESTADISTICAS_INTEGRATION.md   # Historial de integración de la API de estadísticas del backend
├── README.md                     # Este archivo
├── package.json / package-lock.json / bun.lock
├── next.config.ts / tsconfig.json / eslint.config.mjs / postcss.config.mjs
├── public/                       # Assets estáticos servidos en la raíz (favicon vive en src/app/)
└── src/
    ├── app/                       # Rutas Next.js App Router (páginas, layouts, loading states)
    │   ├── admin/                 # Panel de administrador (dashboard, cursos, usuarios)
    │   ├── teacher/                # Panel de profesor
    │   ├── dashboard/              # Panel de estudiante
    │   ├── login/, register/       # Autenticación
    │   ├── learning/[module]/      # Contenido de un tema + monitoreo por cámara
    │   ├── evaluation/[module]/    # Evaluación con preguntas y análisis de atención
    │   ├── results/[module]/       # Resultados de evaluación (mock, ver "Estado actual")
    │   ├── progress/               # Progreso del estudiante (mock, ver "Estado actual")
    │   └── reports/                 # Reportes de estadísticas generales y de atención (solo admin)
    ├── components/                 # Componentes de dominio (EmotionTracker) + ui/ (primitivas shadcn/ui)
    ├── contexts/                   # AuthContext (sesión global)
    ├── hooks/                      # Hooks reutilizables (useClientOnly)
    ├── lib/                        # Cliente HTTP hacia el backend (api.ts) + utilidades
    └── types/                      # Tipos TypeScript de los contratos de la API de estadísticas
```

## Documentación técnica

Cada carpeta dentro de `src/` (incluida cada ruta bajo `app/`) tiene su propio `README.md` con: propósito, responsabilidades, archivos, flujo de funcionamiento, dependencias/dependientes, funciones principales, patrones utilizados, mejoras posibles y notas técnicas. Revísalos antes de contribuir a un módulo concreto para no duplicar trabajo ya identificado.

Documentos adicionales:
- [`ESTADISTICAS_INTEGRATION.md`](./ESTADISTICAS_INTEGRATION.md) — historial detallado de la integración de la API de estadísticas del backend Django (endpoints, tipos, autenticación).
- [`src/README.md`](./src/README.md) — mapa de la arquitectura de `src/` y cómo se conectan sus capas (rutas, componentes, contexto, hooks, lib, types).

## Contribuir

1. Revisa el `README.md` de la carpeta que vayas a modificar dentro de `src/`.
2. Sigue los patrones ya establecidos (módulos de API en `lib/api.ts`, primitivas en `components/ui/`, contexto de sesión vía `useAuth()`).
3. Ejecuta `npm run lint` antes de abrir un PR.
4. No hardcodees credenciales ni URLs de entornos productivos; usa variables de entorno (`NEXT_PUBLIC_*`).

## Licencia

Sin licencia definida todavía. *(Placeholder — actualizar con la licencia elegida por el autor/organización, por ejemplo MIT, antes de publicar el repositorio.)*

## Autor

*(Placeholder — completar con el nombre/organización del autor.)*
