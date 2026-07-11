# components/ui

## Propósito
Biblioteca de componentes de interfaz de bajo nivel, reutilizables y sin lógica de negocio, generados con el patrón shadcn/ui sobre primitivas de Radix UI y Tailwind CSS.

## Responsabilidades
- Proveer bloques visuales consistentes (botón, tarjeta, badge, input, label, progress, radio group, select, tabs) usados en toda la aplicación.
- Encapsular las variantes de estilo (tamaño, color, estado) mediante `class-variance-authority` (`cva`).
- Exponer una API basada en `data-slot` y composición (`asChild` con Radix `Slot`) en vez de props ad-hoc.

## Arquitectura
Cada archivo exporta uno o más subcomponentes de un mismo widget (p. ej. `Card`, `CardHeader`, `CardContent`, `CardTitle`, `CardFooter`, `CardAction`, `CardDescription`). Todos usan `cn()` de `@/lib/utils` para fusionar clases y, cuando envuelven una primitiva Radix, siguen el patrón "wrapper" (`React.ComponentProps<typeof RadixPrimitive.X>`) para heredar accesibilidad y comportamiento.

## Archivos
| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `button.tsx` | `Button` con variantes (`default`, `destructive`, `outline`, `secondary`, `ghost`, `link`) y tamaños. | `@radix-ui/react-slot`, `class-variance-authority`, `@/lib/utils` |
| `card.tsx` | `Card`, `CardHeader`, `CardTitle`, `CardDescription`, `CardAction`, `CardContent`, `CardFooter`. | `@/lib/utils` |
| `badge.tsx` | `Badge` con variantes de color/estado. | `@radix-ui/react-slot`, `class-variance-authority`, `@/lib/utils` |
| `input.tsx` | `Input` de texto estilizado. | `@/lib/utils` |
| `label.tsx` | `Label` accesible ligado a inputs. | `@radix-ui/react-label`, `@/lib/utils` |
| `progress.tsx` | `Progress` (barra de progreso). | `@radix-ui/react-progress`, `@/lib/utils` |
| `radio-group.tsx` | `RadioGroup`, `RadioGroupItem`. | `@radix-ui/react-radio-group`, `lucide-react`, `@/lib/utils` |
| `select.tsx` | `Select` y subcomponentes (`SelectTrigger`, `SelectContent`, `SelectItem`, etc.). | `@radix-ui/react-select`, `lucide-react`, `@/lib/utils` |
| `tabs.tsx` | `Tabs`, `TabsList`, `TabsTrigger`, `TabsContent`. | `@radix-ui/react-tabs`, `@/lib/utils` |

## Flujo de funcionamiento
Las páginas de `src/app/**` importan estos componentes directamente (`import { Button } from "@/components/ui/button"`) y los componen para construir las pantallas. No hay estado compartido entre estos componentes; cada uno es controlado por props desde el componente padre.

## Dependencias
- `@radix-ui/react-*` (label, progress, radio-group, select, slot, tabs).
- `class-variance-authority`, `clsx`, `tailwind-merge` (vía `@/lib/utils`).
- `lucide-react` para iconografía dentro de algunos componentes (radio, select).

## Dependientes
Todas las páginas bajo `src/app/**` y el componente `src/components/EmotionTracker.tsx` indirectamente a través de las páginas que lo incluyen.

## Clases y funciones principales
- `buttonVariants`, `badgeVariants`: definiciones `cva` exportadas para reutilizar clases fuera del propio componente si es necesario.
- Componentes funcionales sin estado propio (excepto los que Radix gestiona internamente, como `Select`/`Tabs`).

## Patrones utilizados
- Patrón shadcn/ui: componentes "propios" (código copiado al repo, no una librería instalada) sobre primitivas Radix.
- Variantes de estilo tipadas con `class-variance-authority`.
- Slot pattern (`asChild`) para permitir que `Button`/`Badge` rendericen como otro elemento (p. ej. un `<Link>`).

## Posibles mejoras
- No hay un archivo barril (`index.ts`) que reexporte todos los componentes; cada import referencia el archivo concreto. Es una decisión válida (alineada con shadcn/ui) pero podría documentarse como convención.
- No se usan `CardDescription`, `CardAction` ni `CardFooter` en ninguna página actualmente (verificado por búsqueda en `src/app`); son exportaciones "preparadas" sin consumidores hoy.

## Notas técnicas
- Estos archivos son generados/plantilla de shadcn/ui; al actualizar Tailwind o Radix, conviene regenerarlos con el CLI de shadcn en lugar de editarlos a mano para mantener compatibilidad.
