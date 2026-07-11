# app/learning/[module]

## Propósito
Ruta `/learning/[module]`: mostrar el contenido de un tema (`Topic`) y monitorear la atención/emoción del estudiante mientras lo lee, previo a tomar la evaluación asociada.

## Responsabilidades
- Cargar el tema por ID (`topicAPI.getTopic`) y renderizar su `contenido_formateado` (HTML, posiblemente convertido desde Markdown en el backend) con `dangerouslySetInnerHTML`.
- Activar la cámara automáticamente y montar `EmotionTracker` para registrar parpadeos/ángulo de cabeza durante la lectura.
- Llevar un contador de tiempo de lectura (`tiempoLectura`, en segundos) mientras la cámara está activa.
- Al hacer clic en "Tomar Evaluación": detener la cámara, enviar los datos de atención acumulados (`emotionTrackerRef.current.enviarAtencion()`), crear la prueba (`pruebaAPI.createPrueba`) y navegar a `/evaluation/{pruebaId}`.

## Arquitectura
Página cliente con sidebar de estado de cámara (que incluye el propio `EmotionTracker` superpuesto sobre el video) y panel principal con el contenido del tema.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `page.tsx` | Vista de contenido del tema con monitoreo de cámara y transición a evaluación. | `@/lib/api` (`topicAPI`, `pruebaAPI`), `@/components/EmotionTracker`, `@/contexts/AuthContext` |

## Flujo de funcionamiento
1. Al montar (o cambiar `params.module`), resetea estado de cámara/tiempo/errores y llama `topicAPI.getTopic(topicId)`.
2. Si carga bien, tras 1s activa la cámara propia de la página (para el preview de video) e independientemente monta `<EmotionTracker>` (que abre **su propia** captura de cámara/MediaPipe) cuando `cameraEnabled` es verdadero.
3. Un intervalo simula estados emocionales aleatorios (`Concentrado`, `Curioso`, etc.) para el badge "Estado emocional" — **no** proviene del análisis real de `EmotionTracker`, que solo expone parpadeos/ángulos vía `onEmotionChange` con textos tipo "🟢 Concentrado (P:.. Y:.. R:..)".
4. `handleGoToEvaluation` detiene la cámara, dispara `enviarAtencion()` sobre el ref de `EmotionTracker`, crea la prueba para el tema actual y redirige a `/evaluation/{res.data.id}`.

## Dependencias
- `@/lib/api` (`topicAPI`, `pruebaAPI`), `@/components/EmotionTracker`, `@/contexts/AuthContext`, componentes `@/components/ui/*`.

## Dependientes
Se navega aquí desde `/dashboard` (lista de temas del curso).

## Clases y funciones principales
- `LearningModulePage()`.
- `startCamera`, `stopCamera`, `handleReturnToDashboard`, `handleGoToEvaluation`.

## Patrones utilizados
- Doble activación de cámara: una simple para el preview de video de la página y otra dentro de `EmotionTracker` para el análisis real; ambas comparten la etiqueta visual "Cámara Activa" pero son procesos independientes.

## Posibles mejoras
- **Redundancia de cámara**: la página abre su propio `getUserMedia` para el `<video>` de preview y `EmotionTracker` abre otro stream independiente para su análisis; esto puede solicitar permisos de cámara dos veces o consumir el dispositivo dos veces. Conviene unificar en una sola fuente de video compartida.
- El texto de "Estado emocional" mostrado en el header proviene de un `setInterval` con emociones aleatorias simuladas (`Concentrado`, `Curioso`, etc.), no del resultado real de `EmotionTracker`; el prop `onEmotionChange` de `EmotionTracker` sí entrega datos reales pero se sobrescribe con el texto de concentración calculado por ángulo. Aclarar o eliminar la simulación aleatoria para evitar confusión.
- `userId={user?.id || 0}` puede enviar `0` como ID de usuario si el contexto aún no cargó al usuario; validar que `user` exista antes de habilitar la cámara para evitar registrar datos de atención bajo un ID inválido.

## Notas técnicas
- El uso de `<Link href="/dashboard" legacyBehavior><a>...</a></Link>` es el patrón "legacy" de Next.js (`legacyBehavior`), inconsistente con el resto del proyecto que usa `<Link href="...">` directo sin `legacyBehavior`.
