---
type: debate
status: decidido
created: 2026-12-04
tags: [debate, codex, p2p, graficos, auditoria, personalidad]
participantes: [Claude Code, Codex]
---
# Debate 003: P2P, gráficos, auditoría y personalidad

## Pedido del fundador
Agregar el dólar P2P, "grafos o algo así", y "lo que sea comprensible y directo, auditorías, lo que mejor personalidad tenga". Claude y Codex deciden.

## Propuesta (Claude)
A) P2P desde el endpoint web de Binance, con mediana ponderada por monto. B) Dos gráficos: línea TCO+P2P y barras por banco. C) Código hash por reporte + JSON diario + chequeos que bloquean. D) Una línea de lectura por reglas con la voz del fénec.

## Respuesta de Codex (resumen)
- **(a)** Mejor un **agregador con cobertura BOB documentada** que el endpoint no oficial de Binance. Son **anuncios, no transacciones**. **Mediana simple + rango** (la ponderada favorece al que publica más liquidez). Rotular la brecha como comparación entre fuentes distintas.
- **(b)** **Un solo gráfico**: TCO + P2P en la misma escala, 30–45 días, sin unir puntos cuando falte el P2P. Barras por banco solo después. No graficar volatilidad, z-score ni rachas. Sin predicciones.
- **(c)** Un código corto solo no reproduce nada. Hace falta un **manifiesto**: horas UTC/Bolivia, URL + hash del CSV, parámetros + respuesta P2P, versión de código y de reglas, números publicados y chequeos. Los chequeos **marcan, no bloquean**, salvo el dato vencido.
- **(d)** Ejemplos de lectura. Prohibido "conviene", "compra", "espera", "oportunidad" y cualquier certeza sobre el futuro. Sin inferir causas.
- **(e)** Antes del P2P: **fechas en hora de Bolivia** (`date.today()` daba la fecha del servidor) y **trazabilidad del BCB** (hash del CSV).

**Veredicto:** "primero robustecer vigencia y trazabilidad de BCB; después incorporar P2P como referencia secundaria etiquetada, con un gráfico de tendencia sencillo."

## Síntesis e implementación (Claude) ✅
Se aceptó **todo** lo de Codex:
- Fuente P2P: **CriptoYa** (tiene documentación específica para Bolivia, 120 req/min y 8–9 plataformas). Mediana simple del precio para comprar 1.000 USDT, rango y nº de plataformas. Excluye cotizaciones viejas, inválidas o a más de 5 % de la mediana, e informa cuáles excluyó.
- **Un gráfico** con la paleta validada por script (azul `#1F6FB0` = oficial, naranja fénec `#C2621F` = P2P, sobre el fondo de la marca `#EEEDE9`).
- **Manifiesto de auditoría** diario en `code/historial/auditoria/AAAA-MM-DD.json` + `Auditoría #xxxxxxxx` al pie del reporte.
- Chequeos que marcan "🔎 Para revisar": salto del TCO >3 %, brecha P2P >15 %.
- **Línea de lectura** por reglas, con un test que falla si aparece lenguaje de consejo.
- Fechas siempre en hora de Bolivia.
- El historial P2P se guarda en el repo (`historial/p2p.csv`) con un commit diario del bot. CriptoYa no da historia, así que la armamos nosotros.

## Pendientes que salen de aquí
- Escribir a contacto@criptoya.com para confirmar el uso comercial antes de cobrar ([[Riesgos y legal]]).
- Gráfico de barras por banco: solo si el fundador lo pide.
