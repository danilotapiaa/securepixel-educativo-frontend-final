# app/reports

## Propósito
Agrupador de las rutas de reportes administrativos: `/reports/general` y `/reports/attention`.

## Responsabilidades
- Organizar bajo un mismo prefijo de URL (`/reports/*`) las vistas de reportes que consume el rol administrador.

## Arquitectura
Carpeta contenedora de rutas sin `page.tsx` propio; cada reporte vive en su propia subcarpeta con nombre descriptivo del contenido que muestra.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `general/` (subcarpeta) | Reporte de estadísticas generales del sistema. Ver su propio README. | — |
| `attention/` (subcarpeta) | Reporte de atención de estudiantes (selección de estudiante + análisis detallado). Ver su propio README. | — |

## Flujo de funcionamiento
Ambas subrutas se acceden desde la pestaña "Reportes" de `/admin`.

## Dependencias
N/A a este nivel; ver subcarpetas.

## Dependientes
Enlazada desde `/admin` (tarjetas "Estadísticas Generales" y "Atención de Estudiantes" en la pestaña Reportes).

## Clases y funciones principales
N/A a este nivel.

## Patrones utilizados
Agrupación de rutas por prefijo semántico (`/reports/*`), común en Next.js App Router cuando varias vistas comparten un dominio pero no un layout específico (aquí no hay `layout.tsx` propio de `reports/`).

## Posibles mejoras
- Si en el futuro ambos reportes comparten elementos de layout (p. ej. un breadcrumb "Reportes > X"), se podría introducir `app/reports/layout.tsx`.

## Notas técnicas
Ninguna adicional a nivel de esta carpeta contenedora.
