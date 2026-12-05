---
type: concepto
status: activo
id: modelo-de-black-scholes-merton
titulo: "Modelo de Black-Scholes-Merton"
ingles: "Black-Scholes-Merton model"
tipo: teoria
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Fischer Black", "Myron Scholes", "Robert C. Merton"]
obras: ["The Pricing of Options and Corporate Liabilities (1973)", "Theory of Rational Option Pricing (1973)"]
relacionados: ["opciones-financieras", "calculo-de-ito", "valoracion-neutral-al-riesgo", "modelo-binomial-de-valoracion-de-opciones"]
sinonimos: ["ecuacion de black scholes", "formula black scholes", "bsm"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Modelo de Black-Scholes-Merton

## En una frase
Es la fórmula clásica que estima el precio teórico de una opción financiera europea mediante replicación continua sin arbitraje.

## Explicación
Publicado en 1973 por Fischer Black, Myron Scholes y ampliado por Robert Merton, este modelo revolucionó las finanzas al mostrar que el valor de una opción no depende de las preferencias de riesgo ni del rendimiento esperado del activo, sino de construir una cartera dinámica con el activo subyacente y efectivo libre de riesgo que replique exactamente los pagos de la opción. La ecuación requiere cinco datos: precio actual del activo (S), precio de ejercicio (K), tiempo hasta el vencimiento (T), tasa libre de riesgo (r) y volatilidad (σ). Asume que el precio sigue un movimiento browniano geométrico con volatilidad constante, sin costos de transacción ni saltos bruscos. Aunque sus supuestos ideales fallan en crisis extremas, sigue siendo el lenguaje estándar para cotizar volatilidad implícita en mercados derivados.

## Ejemplo
Supongamos una opción de compra europea sobre una acción que vale 100 dólares, con precio de ejercicio de 100 dólares, vencimiento a 1 año, tasa libre de riesgo del 5 % y volatilidad del 20 %. El modelo arroja un precio teórico cercano a 10,45 dólares; si la volatilidad sube al 30 %, el valor teórico sube alrededor de 14,23 dólares.

## Para su negocio
Se usa en mesas de derivados, valoración de opciones reales y compensación corporativa. Ayuda a entender cómo la incertidumbre (volatilidad) y el plazo crean valor en derechos flexibles, pero también recuerda los límites de asumir mercados sin fricciones.

## Referencias
- Autor: Fischer Black
- Autor: Myron Scholes
- Autor: Robert C. Merton
- Obra: The Pricing of Options and Corporate Liabilities (1973)
- Obra: Theory of Rational Option Pricing (1973)

## Relacionados
[[Opciones financieras]] · [[Cálculo de Itô]] · [[Valoración neutral al riesgo]] · [[Modelo binomial de valoración de opciones]]
