# app/evaluation

## Propósito
Agrupador de la ruta dinámica `/evaluation/[module]`: presentación y envío de una evaluación (prueba) adaptativa con monitoreo de cámara.

## Responsabilidades
- Definir el segmento dinámico `[module]`, donde `module` es el ID numérico de la prueba (`Prueba.id`), no el ID del tema.

## Arquitectura
Carpeta contenedora de ruta sin `page.tsx` propio (Next.js App Router): toda la implementación vive en la subcarpeta `[module]/`. Ver `evaluation/[module]/README.md` para el detalle funcional.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `[module]/` (subcarpeta) | Página de evaluación con preguntas, cámara y envío de respuestas. Ver su propio README. | — |

## Flujo de funcionamiento
Next.js resuelve `/evaluation/123` a `app/evaluation/[module]/page.tsx`, exponiendo `123` como `params.module`.

## Dependencias
N/A a este nivel; ver subcarpeta.

## Dependientes
Enlazada desde `/learning/[module]` tras crear la prueba (`pruebaAPI.createPrueba`) y desde `/dashboard` ("Evaluación Adaptativa", enlace genérico a `/evaluation` sin ID, que actualmente no tiene `page.tsx` propio en este nivel).

## Clases y funciones principales
N/A a este nivel.

## Patrones utilizados
Segmento dinámico de Next.js App Router (`[module]`).

## Posibles mejoras
- El enlace "Evaluación Adaptativa" en `/dashboard` apunta a `/evaluation` (sin ID), pero no existe `app/evaluation/page.tsx`; esa navegación actualmente no resuelve a ninguna vista útil. Debería añadirse una página intermedia de selección de evaluación o corregir el enlace para apuntar a un tema/prueba concreto.
- **No se renombró** `[module]` a algo como `[pruebaId]` para no alterar el contrato de rutas existente, aunque semánticamente el parámetro es el ID de una prueba, no de un "módulo" en el sentido de curso; se documenta aquí la ambigüedad de nombre en vez de renombrar la carpeta de ruta.

## Notas técnicas
Ver `evaluation/[module]/README.md` para el detalle de implementación.
