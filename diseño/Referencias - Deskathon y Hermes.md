---
type: fuente
status: activo
created: 2026-12-05
tags: [diseño, referencias, web]
---
# Referencias: Deskathon y Hermes Agent
← [[Espacio de diseño]] · reglas: [[Diseño anti-slop - reglas MORBEX]]

Analizadas el 2026-12-05 leyendo su HTML y su CSS públicos (no se copió código).

## Deskathon (deskathon.deska.dev)
Es un hackathon mexicano en español, con pintura clásica (Miguel Ángel, Holbein, Massys, Rafael). Usa Host Grotesk, Newsreader y Geist Mono, y nombra sus animaciones en español.

| Animación | Qué hace | Cómo la usa MORBEX |
|---|---|---|
| `lamina-deriva` (24 s) | La pintura hace un zoom lento de ida y vuelta | Stasiak en la portada (26 s) |
| `llega` | La página entra subiendo con un giro leve, como una hoja | Las secciones de papel |
| `aparece` | El contenido sube 18 px al entrar, con espera escalonada | Todas las secciones |
| `fila` | Las filas de una tabla llegan una tras otra (22 ms cada una) | Las líneas de la respuesta del bot (60 ms) |
| `parpadeo` | Un cursor de bloque que parpadea | El comando que se escribe en el chat |
| `pulso` | El punto «en vivo» | La cuenta regresiva al próximo reporte |
| `html.calma` | Botón «Pausar movimiento» | Igual, y además respeta la preferencia del sistema |

> [!warning] Cuidado con parecernos demasiado (opinión de Claude)
> Deskathon y MORBEX comparten mucho: español, pintura clásica y láminas numeradas. **Para no parecer una copia:** las pinturas de MORBEX son las del dinero (Stasiak, Pacioli, Baltasar) y no las de Deskathon; la dirección A (el grabado con los números) es solo nuestra; y no usamos su navegación con notas musicales (ut, re, mi…) ni los números romanos.

## Hermes Agent (hermes-agent.nousresearch.com)
| Elemento | Cómo lo adapta MORBEX |
|---|---|
| Bloque de instalación con pestañas (macOS, Linux, Windows) y el comando listo | **Pestañas de comandos del bot** con la respuesta real de hoy |
| Funciones numeradas «#1 Connect, #2 Remember…» | Ya teníamos el método en 4 pasos (01 a 04) |
| Borde que recorre el botón (`hermes-button-border`) | El botón «Ver el dólar de hoy» |
| Preguntas frecuentes | 5 preguntas honestas (¿predice?, ¿de dónde salen los números?, ¿usa IA?) |
| Tabla de planes (Free, Plus, Super) | **Todavía no:** MORBEX no tiene precios. Va cuando haya beta |
