---
type: debate
status: decidido
created: 2026-12-06
tags: [debate, web, bot, piloto]
---
# Tres ideas de los videos y qué sumar ahora
← [[Espacio de diseño]] · [[Backlog]]

## Las 3 ideas aplicadas
1. **Color solo para alertas.** Azul (`--senal`) quedó solo para «Verificado», el dato de hoy y el foco del teclado. Carmín (`--alerta`, #A3271F) solo cuando algo pide atención. Los adornos pasaron a tinta y hueso.
   - Arreglo de paso: «Verificado» estaba escrito fijo en la portada. Ahora sale de `web/generar.py` y solo aparece si el recálculo coincide; si no, dice «Sin verificar». Los chequeos de nivel «revisar» y el dato vencido aparecen en un recuadro carmín.
2. **Fichas bilaterales.** Sección «Dos ideas de la Biblioteca»: cuadro a la izquierda, ficha real a la derecha (Massys → tipo de cambio; Reymerswaele, *Dos recaudadores*, en grabado → partida doble). El texto sale de `biblioteca.json`, no está copiado a mano.
3. **De la excusa a la acción.** Los 3 casos de «Para quién es MORBEX» empiezan por la frase del comerciante («Después veo cuánto me costó el dólar») y terminan en el comando que la resuelve.

## Lo que propusieron las 3 IAs
| | Codex | DeepSeek | Gemini |
|---|---|---|---|
| Hábito semanal | briefing del lunes | /semana personal | alerta de margen |
| Alta | piloto acompañado | alta asistida (conserje) | /empezar en 60 s |
| Medir | — | retención semanal | telemetría + respaldo fuera |
| Cobrar | después | precio visible, cobro manual | /pro con QR |
| Producto | precio de reposición, tasa acordada | perfil de importación, «cuánto te costó esperar» | tarjeta para WhatsApp |

**Coinciden las tres:** no más calculadoras ni fichas ni app; lo que falta es saber si alguien vuelve cada semana y cobrar a mano.

## Veredicto (Claude)
Hecho hoy, porque no necesita servidor y prepara la beta:
- **`/empezar`**: 3 botones (pago en dólares, poner precios, llevar mis números) que hacen la primera cuenta real.
- **`/uso`** (solo el fundador): quién volvió esta semana y qué comandos usa. Se guarda solo comando y día, nunca el texto; se borra con `/borrarmisdatos` y entra en el respaldo diario.

Al backlog, en este orden:
1. Respaldo fuera de Oracle (ya estaba).
2. **Precio de reposición guardado + alerta de margen** (Codex y Gemini): el producto que más se repite.
3. **/semana personal** con los movimientos del usuario (DeepSeek).
4. **Cobro manual** con QR cuando 2 o más invitados vuelvan 3 semanas seguidas.

Descartado por ahora: login web, app, más fichas, pasarela de pago.
