---
type: concepto
status: activo
id: modelos-garch
titulo: "Modelos GARCH"
ingles: "GARCH models"
tipo: teoria
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Robert F. Engle", "Tim Bollerslev"]
obras: ["Autoregressive Conditional Heteroscedasticity with Estimates of the Variance of United Kingdom Inflation (1982)", "Generalized Autoregressive Conditional Heteroskedasticity (1986)"]
relacionados: ["series-de-tiempo", "desviacion-estandar", "valor-en-riesgo-var", "cointegracion"]
sinonimos: ["modelo arch", "agrupamiento de volatilidad", "volatilidad condicional"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Modelos GARCH

## En una frase
Son modelos de series temporales que capturan cómo la volatilidad financiera cambia en el tiempo formando rachas de calma y turbulencia.

## Explicación
Muchos modelos estadísticos suponen que la varianza del ruido es constante (homocedasticidad), pero las series financieras muestran lo contrario: los días de grandes variaciones suelen ir seguidos de otros días agitados, fenómeno llamado agrupamiento de volatilidad. Para modelarlo, Robert Engle introdujo los modelos ARCH en 1982 y Tim Bollerslev los generalizó en 1986 con GARCH (Heterocedasticidad Condicional Autorregresiva Generalizada). En un modelo básico GARCH(1,1), la varianza esperada de mañana es σ_t^2 = ω + α × ε_(t-1)^2 + β × σ_(t-1)^2. Es decir, combina una varianza base de largo plazo (ω), el impacto de la sorpresa o choque de ayer (α × ε^2) y la persistencia de la volatilidad de ayer (β × σ^2), donde α + β < 1 asegura estabilidad.

## Ejemplo
Supongamos un modelo GARCH(1,1) con ω = 0,1, α = 0,2 y β = 0,7. Si ayer la varianza estimada era σ^2 = 1 y ocurrió un choque fuerte de ε = 3 (ε^2 = 9), la varianza prevista para hoy sube a 0,1 + (0,2 × 9) + (0,7 × 1) = 0,1 + 1,8 + 0,7 = 2,6.

## Para su negocio
Se aplican en gestión de tesorería, cálculo dinámico de Valor en Riesgo (VaR) y cobertura de precios de materias primas. Enseñan que el nivel de incertidumbre no es estático y tiende a persistir tras sobresaltos recientes.

## Referencias
- Autor: Robert F. Engle
- Autor: Tim Bollerslev
- Obra: Autoregressive Conditional Heteroscedasticity with Estimates of the Variance of United Kingdom Inflation (1982)
- Obra: Generalized Autoregressive Conditional Heteroskedasticity (1986)

## Relacionados
[[Series de tiempo]] · [[Desviación estándar]] · [[Valor en riesgo (VaR)]] · [[Cointegración]]
