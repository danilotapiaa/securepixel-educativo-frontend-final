# components

## Propósito
Componentes de React reutilizables con lógica de presentación o de dominio específico de SecurePixel, distintos de las primitivas visuales genéricas (que viven en `components/ui`).

## Responsabilidades
- Encapsular la lógica de captura y análisis de atención/emociones vía cámara y MediaPipe (`EmotionTracker`).
- Servir de punto único para cualquier componente compartido entre páginas que no sea una primitiva de UI genérica.

## Arquitectura
Carpeta plana para componentes de dominio (`EmotionTracker.tsx`) más la subcarpeta `ui/` para primitivas de interfaz (ver `components/ui/README.md`). No hay un patrón de contenedor/presentacional estricto: `EmotionTracker` mezcla acceso a hardware (cámara), un modelo de IA en el navegador (MediaPipe FaceLandmarker) y llamadas de red (`emotionAPI`).

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `EmotionTracker.tsx` | Componente `forwardRef` que activa la cámara, ejecuta `FaceLandmarker` de MediaPipe en tiempo real para detectar parpadeos (EAR) y ángulo excesivo de la cabeza, acumula vectores de eventos y expone `enviarAtencion()` vía `useImperativeHandle` para enviarlos al backend. | `@mediapipe/tasks-vision`, `@/lib/api` (`emotionAPI`) |
| `ui/` (subcarpeta) | Ver `components/ui/README.md`. | — |

## Flujo de funcionamiento
1. `src/app/learning/[module]/page.tsx` monta `<EmotionTracker active={cameraEnabled} topicId=... userId=... />` y guarda una `ref` (`EmotionTrackerHandle`).
2. Mientras `active` es `true`, el componente pide acceso a la cámara, carga el modelo `FaceLandmarker` desde CDN de Google/MediaPipe y corre un bucle a 60 FPS que calcula el Eye Aspect Ratio (EAR) para detectar parpadeos/ojos cerrados y la matriz de transformación facial para detectar ángulos de cabeza excesivos (>48°).
3. Los eventos se acumulan en `vectorOjosCerradosRef` y `vectorAnguloCabezaRef` con timestamps relativos.
4. Cuando la página padre llama `emotionTrackerRef.current.enviarAtencion()` (por ejemplo, al pasar a la evaluación), el componente arma el payload `{ tema, Usuario, fecha, vectorOjosCerados, vectorAnguloCabeza, tiempoLectura }` y lo envía con `emotionAPI.analyzeAttention()`.
5. Al desmontarse o desactivarse (`active = false`), libera la cámara, el intervalo y el modelo de MediaPipe.

## Dependencias
- `@mediapipe/tasks-vision` (`FaceLandmarker`, `FilesetResolver`), cargado con assets remotos desde `storage.googleapis.com` y `cdn.jsdelivr.net`.
- `@/lib/api` (`emotionAPI.analyzeAttention`).
- API del navegador: `navigator.mediaDevices.getUserMedia`.

## Dependientes
- `src/app/learning/[module]/page.tsx` es el único consumidor actual de `EmotionTracker`.

## Clases y funciones principales
- `EmotionTracker` (componente, `forwardRef<EmotionTrackerHandle, EmotionTrackerProps>`).
- `EmotionTrackerHandle` (interfaz del ref: `enviarAtencion()`).
- Funciones internas: `calcularEAR`, `calcularEARPorOjo`, `calibrarUmbral`, `detectarParpadeo`, `detectarAnguloExcesivo`, `obtenerHoraActual`, `obtenerTiempoRelativo`, `enviarAtencion`, `limpiarRecursos`.

## Patrones utilizados
- `forwardRef` + `useImperativeHandle` para exponer una acción imperativa (`enviarAtencion`) al componente padre.
- Refs (`useRef`) en vez de estado para datos de alta frecuencia (evita re-renders en el bucle de 60 FPS).
- Calibración automática adaptativa del umbral de parpadeo basada en una muestra inicial de EAR.

## Posibles mejoras
- Gran cantidad de `console.log` de depuración en producción (parpadeos, ángulos, EAR) que deberían eliminarse o ponerse tras un flag de debug.
- El overlay visual de depuración (contador de parpadeos, umbral EAR, etc.) se muestra siempre superpuesto al video; podría ocultarse fuera de un modo de desarrollo.
- No hay manejo de fallback si el modelo de MediaPipe no carga (p. ej. sin conexión al CDN): el `catch` solo hace `console.error`.
- El componente no está memoizado (`React.memo`); dado que muchos valores vienen de refs, el impacto es bajo, pero podría revisarse si se reutiliza en más vistas.

## Notas técnicas
- Los timestamps de parpadeos se guardan en formato `H:M:S:centisegundos` relativo al inicio del análisis, no como hora absoluta, según el comentario `// MODIFICADO` en el código.
- El umbral de ángulo excesivo (pitch/yaw/roll) está fijo en 48°; el umbral de "concentración" mostrado en pantalla usa 20°, un valor distinto y no configurable centralmente.
