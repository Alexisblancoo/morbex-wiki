---
type: debate
status: decidido
created: 2026-12-06
tags: [debate, bot, redaccion, personalizacion]
---
# Respuestas cortas, perfil y cálculos avanzados
← [[Backlog]] · [[Decisiones]]

Pedido del fundador: «el bot da demasiada información de golpe: demasiado texto, emojis, números y porcentajes; debería ser concreto y directo». También preguntó cómo hacer que MORBEX «se acostumbre» a cada usuario y si debería hacer «cálculos súper complicados a niveles atómicos». Consultados: Codex, Gemini (neon) y DeepSeek, con 5 respuestas reales del bot.

## En qué coincidieron
- **Mensaje corto:**
  - máximo 5 líneas (Gemini aceptaba hasta 8) y unas 3 cifras clave;
  - bolivianos antes que porcentajes («+Bs 20» se entiende mejor que «+0,33 %»);
  - sin tablas en el primer mensaje.
- **Lo demás va detrás de un botón «Ver detalle»:** tablas, historial, supuestos y escenarios.
- **Personalización:**
  - recordar el formato preferido, el margen habitual, el monto habitual, el rubro y la vía preferida (oficial o P2P);
  - **nunca** saldos, cuentas, clientes ni proveedores.
- **Cálculos que sí aportan:**
  - sensibilidad («¿y si el dólar sube?», «¿y si la aduana se atrasa?»);
  - punto de equilibrio;
  - el dólar que borra el margen.
- **Lo que es humo:**
  - pronosticar el dólar;
  - cifras con precisión falsa;
  - modelos que no terminan en una decisión.

## Desacuerdos y veredicto de Claude
| Tema | Codex | Gemini | DeepSeek | Veredicto |
|---|---|---|---|---|
| Emojis | No por defecto | 1 o 2 funcionales | Máximo 1 de estado | **Ninguno**: lo pidió el fundador |
| Aviso legal | Una línea junto al resultado | Solo en /start y /legal | Una línea fija al final | **Una línea corta al final** donde hay montos estimados |
| Monte Carlo | Sí, simple | Humo | Sí, P(caja < 0) | Primero «todavía no»; el fundador pidió desarrollarlo y se hizo sin tendencia: ver [[2026-12-06 Monte Carlo, caja en la web y referencias globales]] |
| `/mate` (álgebra) | — | Humo | Humo | **Se queda** como herramienta de estudio, pero fuera del menú principal |

## Qué se hizo
- `bot/corto.py`: versión corta de `/dolar`, `/cuanto` (también en lenguaje natural), `/precio`, `/importar`, `/caja`, `/arqueo`, `/conciliar` y `/montos`. Son unas 4 veces más cortas y tienen pruebas que vigilan 5 líneas como máximo y ningún emoji.
- **Botón «Ver detalle»:** muestra la respuesta completa de antes, que queda guardada en memoria por chat.
- `/formato corto|largo`: quien quiera siempre todo, lo tiene.
- `/perfil margen 25 monto 3000`:
  - `/cuanto` sin número usa el monto habitual;
  - `/precio 100` usa el margen habitual;
  - `/perfil borrar` y `/borrarmisdatos` lo olvidan.
- **Sin emojis en el reporte diario de las 8:00** ni en el resumen semanal (quedan las marcas técnicas de consola y las casillas ☐ de `/control`).

## Pendiente
- Sensibilidad por variable en `/caja` (dólar, flete, demora, ventas): cuál pesa más en el faltante.
- Punto de equilibrio de ventas en `/caja`.
- Revisar el largo del reporte diario con la misma regla.
