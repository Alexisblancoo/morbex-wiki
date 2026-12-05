---
type: concepto
status: activo
id: valoracion-neutral-al-riesgo
titulo: "Valoración neutral al riesgo"
ingles: "Risk-neutral valuation"
tipo: teoria
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["John C. Cox", "Stephen A. Ross", "J. Michael Harrison", "David M. Kreps"]
obras: ["The valuation of options for alternative stochastic processes (1976)", "Martingales and arbitrage in multiperiod securities markets (1979)"]
relacionados: ["martingala", "modelo-de-black-scholes-merton", "modelo-binomial-de-valoracion-de-opciones", "contrato-forward"]
sinonimos: ["medida neutral al riesgo", "probabilidad q", "medida martingala equivalente"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Valoración neutral al riesgo

## En una frase
Es el principio matemático que permite calcular el precio justo de un derivado usando probabilidades ajustadas como si nadie exigiera prima por riesgo.

## Explicación
Uno de los resultados más sorprendentes de las finanzas cuantitativas es que, si no existen oportunidades de arbitraje en un mercado completo, los derivados pueden valorarse exactamente igual que en un mundo hipotético donde todos los participantes son neutrales al riesgo. En ese mundo artificial no hace falta estimar el rendimiento real ni la aversión al riesgo del mercado: todos los activos crecen en promedio a la tasa libre de riesgo r, y las probabilidades físicas se reemplazan por probabilidades neutrales al riesgo (medida Q). El precio actual de cualquier derivado se obtiene entonces calculando el valor esperado de sus pagos futuros bajo esa medida Q y descontándolo a la tasa libre de riesgo. Esto no significa que las personas sean realmente neutrales al riesgo, sino que las primas de riesgo ya quedan absorbidas en el precio del activo subyacente.

## Ejemplo
Supongamos una acción en 100 dólares que en un año sube a 115 o baja a 95, con tasa libre de riesgo del 5 %. Aunque en la realidad la acción tuviera 70 % de probabilidad de subir, para replicar un derivado se usa la probabilidad neutral al riesgo q = (105 - 95) / (115 - 95) = 10 / 20 = 0,50, descontando luego al 5 %.

## Para su negocio
Es la base teórica para fijar precios de coberturas cambiarias, forwards, swaps y opciones bancarias. Muestra la diferencia crucial entre pronosticar el futuro real y calcular el costo exacto de replicar o cubrir un contrato hoy.

## Referencias
- Autor: John C. Cox
- Autor: Stephen A. Ross
- Autor: J. Michael Harrison
- Autor: David M. Kreps
- Obra: The valuation of options for alternative stochastic processes (1976)
- Obra: Martingales and arbitrage in multiperiod securities markets (1979)

## Relacionados
[[Martingala]] · [[Modelo de Black-Scholes-Merton]] · [[Modelo binomial de valoración de opciones]] · [[Contrato forward]]
