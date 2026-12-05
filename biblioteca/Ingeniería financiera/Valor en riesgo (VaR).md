---
type: concepto
status: activo
id: valor-en-riesgo-var
titulo: "Valor en riesgo (VaR)"
ingles: "Value at Risk (VaR)"
tipo: concepto
area: "Ingeniería financiera"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Ingeniería financiera]]"
autores: ["Till Guldimann", "Philippe Jorion"]
obras: []
relacionados: ["desviacion-estandar", "percentiles", "prueba-de-estres", "simulacion-de-monte-carlo", "riesgo-y-rendimiento"]
sinonimos: ["var", "value at risk", "perdida maxima probable", "valor en riesgo"]
fuentes: []
tags: [biblioteca, ingenieria-financiera]
---
# Valor en riesgo (VaR)

## En una frase
Umbral de pérdida estimada para una posición, un horizonte y un nivel de confianza determinados, bajo los supuestos del modelo.

## Explicación
El valor en riesgo (conocido por su sigla en inglés, VaR) sintetiza en una sola cifra monetaria la exposición al riesgo de mercado bajo condiciones normales. Toda estimación de VaR requiere definir tres parámetros: el monto expuesto, el horizonte temporal (un día, una semana o un mes) y el nivel de confianza estadístico (habitualmente 95 % o 99 %). Por ejemplo, un VaR mensual de cierta suma al 95 % significa que, según el comportamiento de los precios, en 95 de cada 100 meses las pérdidas no superarán ese umbral. Suele calcularse mediante desviaciones estándar, datos históricos o simulaciones computacionales. Su limitación crítica radica en lo que calla: el VaR marca una frontera probabilística, pero no informa cuán grave sería la pérdida en ese 5 % o 1 % de escenarios extremos restantes, ni anticipa rupturas abruptas respecto del pasado.

## Ejemplo
Una empresa agroindustrial en Santa Cruz mantiene inventarios de granos valorados, supongamos, en 200.000 dólares y calcula un VaR mensual de 12.000 dólares al 95 % de confianza. Esto indica que en un mes habitual la caída de valor no excedería 12.000 dólares, aunque en un mes extraordinario podría superarla ampliamente.

## Para su negocio
Ayuda a traducir la volatilidad abstracta de insumos, divisas o materias primas en un monto concreto de pérdida probable, recordando siempre complementarlo con pruebas de estrés porque las crisis ocurren precisamente fuera de los días normales.

## Referencias
- Autor: Till Guldimann
- Autor: Philippe Jorion

## Relacionados
[[Desviación estándar]] · [[Percentiles]] · [[Prueba de estrés]] · [[Simulación de Monte Carlo]] · [[Riesgo y rendimiento]]
