---
type: concepto
status: activo
id: animacion-con-proposito-y-curvas-de-easing
titulo: "Animación con propósito y curvas de easing"
ingles: "Purposeful animation and easing curves"
tipo: concepto
area: "Diseño web e interfaces"
nivel: intermedio
verificado: "Codex, 2026-12-06"
arriba: "[[Mapa - Diseño web e interfaces]]"
autores: ["Val Head", "Frank Thomas", "Ollie Johnston"]
obras: ["Designing Interface Animation (2016)", "The Illusion of Life: Disney Animation (1981)"]
relacionados: ["microinteracciones", "movimiento-reducido", "rendimiento-web-y-core-web-vitals", "narrativa-con-scroll"]
sinonimos: ["easing", "curvas de animacion", "animacion funcional", "motion design"]
fuentes: []
tags: [biblioteca, diseno-web-e-interfaces]
---
# Animación con propósito y curvas de easing

## En una frase
Movimiento que cumple una función comunicativa y usa curvas de aceleración para que el cambio se perciba natural.

## Explicación
La animación con propósito usa el movimiento para comunicar, no para llenar el tiempo. Puede mostrar relaciones entre elementos, indicar de dónde viene un panel, confirmar una acción o guiar la atención hacia un cambio. Las curvas de easing controlan la aceleración y el frenado; una curva lineal se siente mecánica, mientras que una salida suave puede parecer más natural. La duración también importa: los cambios pequeños necesitan pocos milisegundos y los recorridos largos admiten algo más. El movimiento debe ser interrumpible y no bloquear la tarea. En exceso, aumenta la carga y afecta el rendimiento. Una buena práctica es definir qué debe entenderse en cada transición y luego elegir el mínimo movimiento suficiente.

## Ejemplo
En una tienda de Los Pozos, el panel del carrito entra desde la derecha en 200 milisegundos con una curva suave. Supongamos que antes aparecía de golpe y el cliente no relacionaba el panel con el botón. El movimiento breve explica el cambio y se desactiva si el sistema pide reducir animaciones.

## Para su negocio
Ayuda a decidir qué cambio necesita explicación visual, cuánto debe durar y cómo se comporta en equipos lentos.

## Referencias
- Autor: Val Head
- Autor: Frank Thomas
- Autor: Ollie Johnston
- Obra: Designing Interface Animation (2016)
- Obra: The Illusion of Life: Disney Animation (1981)

## Relacionados
[[Microinteracciones]] · [[Movimiento reducido (prefers-reduced-motion)]] · [[Rendimiento web y Core Web Vitals]] · [[Narrativa con scroll (scrollytelling)]]
