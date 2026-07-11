# app/learning

## Propósito
Agrupador de la ruta dinámica `/learning/[module]`: presentación del contenido de un tema de aprendizaje.

## Responsabilidades
- Definir el segmento dinámico `[module]`, donde `module` es el ID numérico del tema (`Topic.id`).

## Arquitectura
Carpeta contenedora de ruta sin `page.tsx` propio (Next.js App Router); la implementación vive en `[module]/`. Ver `learning/[module]/README.md`.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `[module]/` (subcarpeta) | Página de contenido de tema con monitoreo por cámara (`EmotionTracker`) y botón para iniciar la evaluación. Ver su propio README. | — |

## Flujo de funcionamiento
Next.js resuelve `/learning/45` a `app/learning/[module]/page.tsx`, exponiendo `45` como `params.module` (ID del tema).

## Dependencias
N/A a este nivel; ver subcarpeta.

## Dependientes
Enlazada desde `/dashboard` (cada tema del curso enlaza a `/learning/{topic.id}`) y desde `/progress` (enlaces generados por slug, ver nota en `app/progress/README.md`).

## Clases y funciones principales
N/A a este nivel.

## Patrones utilizados
Segmento dinámico de Next.js App Router (`[module]`).

## Posibles mejoras
Ninguna a este nivel de carpeta contenedora; ver `learning/[module]/README.md`.

## Notas técnicas
A diferencia de `evaluation/[module]` (donde `module` es un ID de prueba), aquí `module` sí corresponde consistentemente a un ID de tema, alineado con `topicAPI.getTopic(topicId)`.
