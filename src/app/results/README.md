# app/results

## Propósito
Agrupador de la ruta dinámica `/results/[module]`: pantalla de resultados detallados de una evaluación.

## Responsabilidades
- Definir el segmento dinámico `[module]` para mostrar resultados de una evaluación específica.

## Arquitectura
Carpeta contenedora de ruta sin `page.tsx` propio; la implementación vive en `[module]/`. Ver `results/[module]/README.md`.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `[module]/` (subcarpeta) | Vista de resultados de evaluación (actualmente con datos mock). Ver su propio README. | — |

## Flujo de funcionamiento
Next.js resuelve `/results/123` a `app/results/[module]/page.tsx`, exponiendo `123` como `params.module`, aunque hoy `params.module` no se lee dentro del componente (ver subcarpeta).

## Dependencias
N/A a este nivel; ver subcarpeta.

## Dependientes
No se encontró ningún enlace activo (`Link href="/results/..."`) desde el resto de la aplicación al momento de esta auditoría; parece una ruta preparada pero aún no integrada al flujo de evaluación real (que hoy muestra resultados inline en `/evaluation/[module]` tras enviar respuestas).

## Clases y funciones principales
N/A a este nivel.

## Patrones utilizados
Segmento dinámico de Next.js App Router (`[module]`), actualmente sin uso del parámetro.

## Posibles mejoras
- Decidir si esta ruta reemplaza a la pantalla de resultados embebida en `/evaluation/[module]` (que hoy resuelve resultados sin navegar aquí) o si se elimina por duplicidad funcional.
- Si se mantiene, conectar `params.module` a `pruebaAPI`/`estadisticasAPI` para mostrar datos reales de esa evaluación.

## Notas técnicas
Ver `results/[module]/README.md` para el detalle de implementación actual (mock).
