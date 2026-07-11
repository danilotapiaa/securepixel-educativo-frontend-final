# app/evaluation/[module]

## Propósito
Ruta `/evaluation/[module]`: rendir una evaluación (prueba) con preguntas de opción única, mientras se monitorea al estudiante con la cámara y se analiza su estado emocional en tiempo real.

## Responsabilidades
- Cargar la prueba por ID (`params.module` → `pruebaAPI.getPruebaByTema`, que a pesar del nombre recibe el ID de la prueba/tema según la URL desde la que se navegó).
- Activar la cámara automáticamente al cargar y capturar frames periódicos (cada 3s) para análisis de emociones (`emotionAPI.processImage`).
- Registrar las respuestas seleccionadas por pregunta y enviarlas (`pruebaAPI.responderPrueba`) junto con el tiempo total empleado.
- Mostrar la pantalla de resultados (correctas/calificación/aprobado) al finalizar.

## Arquitectura
Página cliente de tres estados de render: carga, error, formulario de evaluación (con sidebar de estado de cámara + contenido principal de preguntas), y pantalla final de resultados — todo dentro del mismo componente mediante retornos condicionales tempranos.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `page.tsx` | Formulario de evaluación con cámara, captura de frames y envío de respuestas. | `@/lib/api` (`pruebaAPI`, `emotionAPI`), `@/components/ui/radio-group`, `next/navigation` (`useParams`) |

## Flujo de funcionamiento
1. Al montar, castea `params.module` a número y llama `pruebaAPI.getPruebaByTema(temaId)`; si es exitoso, inicia la cámara con un pequeño retardo (1s).
2. `startCamera()` pide `getUserMedia`, asigna el stream al `<video>` y programa `processEmotionAnalysis()` cada 3 segundos (más una primera captura a los 2s).
3. `captureFrame()` dibuja el frame de video en un `<canvas>` oculto de 240×240 (recortado a cuadrado) y lo convierte a base64 JPEG; `processEmotionAnalysis()` lo envía con `emotionAPI.processImage(base64, temaId)`.
4. El usuario responde cada pregunta con un `RadioGroup`; el botón de envío se habilita solo cuando todas las preguntas tienen respuesta.
5. `handleSubmit` calcula el tiempo total, llama `pruebaAPI.responderPrueba(prueba.id, {...})`, detiene la cámara y muestra la pantalla de resultados con los datos devueltos por el backend.

## Dependencias
- `@/lib/api` (`pruebaAPI`, `emotionAPI`), componentes `@/components/ui/*`, `lucide-react`, API del navegador (`getUserMedia`, `canvas`).

## Dependientes
Se navega aquí desde `/learning/[module]` (botón "Tomar Evaluación", que primero crea la prueba vía `pruebaAPI.createPrueba` y luego redirige a `/evaluation/{pruebaId}`).

## Clases y funciones principales
- `EvaluationPage()`.
- `captureFrame`, `processEmotionAnalysis`, `startCamera`, `stopCamera`, `handleRespuestaChange`, `handleSubmit`.

## Patrones utilizados
- Máquina de estados simple por banderas (`isLoading`, `error`, `showResults`) con return anticipado por cada pantalla.
- Limpieza de recursos de cámara/intervalos en el efecto de desmontaje y también manualmente en `handleSubmit`/`stopCamera`.

## Posibles mejoras
- El nombre del parámetro de ruta y de la función `getPruebaByTema` sugieren "tema", pero aquí se usa como ID de **prueba**; esto puede confundir a quien mantenga el código. No se renombró la carpeta de ruta (afectaría URLs), pero conviene documentar/renombrar la función en `lib/api.ts` en una iteración futura sin romper compatibilidad de URL.
- El componente no reutiliza `EmotionTracker` (usado en `/learning/[module]`) para la lógica de cámara/parpadeo; implementa su propia captura de frames en paralelo con una API distinta (`emotionAPI.processImage` vs. `emotionAPI.analyzeAttention`). Evaluar si conviene unificar ambos mecanismos de monitoreo.
- Numerosos `console.log` de depuración.

## Notas técnicas
- La cámara permanece activa durante toda la evaluación y se detiene explícitamente solo al enviar la evaluación o desmontar el componente.
