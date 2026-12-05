---
type: concepto
status: activo
id: ecuaciones-en-derivadas-parciales
titulo: "Ecuaciones en derivadas parciales"
ingles: "Partial differential equations (PDEs)"
tipo: concepto
area: "Matemáticas: análisis"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- análisis|Mapa - Matemáticas: análisis]]"
autores: ["Jean le Rond d'Alembert", "Leonhard Euler", "Pierre-Simon Laplace", "Joseph Fourier"]
obras: ["Théorie analytique de la chaleur (1822)"]
relacionados: ["ecuaciones-diferenciales-ordinarias", "series-de-fourier", "calculo-vectorial-gradiente-divergencia-y-rotacional", "opciones-financieras"]
sinonimos: ["edp", "ecuacion diferencial parcial", "ecuacion del calor", "ecuacion de onda"]
fuentes: []
tags: [biblioteca, matematicas-analisis]
---
# Ecuaciones en derivadas parciales

## En una frase
Ecuaciones que involucran derivadas parciales de una función desconocida que depende simultáneamente de varias variables independientes.

## Explicación
Las ecuaciones en derivadas parciales (EDP) describen fenómenos que cambian a la vez en el espacio y en el tiempo, o respecto a múltiples variables continuas. A diferencia de las ecuaciones diferenciales ordinarias, aquí la incógnita u(x, y, t) varía en varias direcciones y la ecuación impone relaciones entre sus tasas de cambio parciales. Tres prototipos clásicos ilustran su alcance: la ecuación del calor (difusión), la ecuación de onda (vibraciones y propagación) y la ecuación de Laplace (equilibrios estacionarios). Para que una EDP tenga solución única y estable —problema bien planteado en el sentido de Hadamard— requiere condiciones iniciales y de frontera adecuadas. La mayoría de los casos realistas se resuelven numéricamente con diferencias finitas o elementos finitos.

## Ejemplo
La ecuación del calor en una barra unidimensional es ∂u/∂t = k * ∂^2u/∂x^2, donde u(x, t) es la temperatura y k > 0 es la difusividad. Si k = 1 y u(x, 0) = sen(x), la solución es u(x, t) = e^(-t) * sen(x): conserva su forma pero en t = 1 su amplitud cae a 1/e ≈ 36,8 %.

## Para su negocio
En finanzas cuantitativas la célebre ecuación de Black-Scholes es una EDP usada para valorar opciones; en ingeniería sostienen la simulación estructural, térmica y de fluidos. Muestran cómo interactúan simultáneamente tiempo, espacio y restricciones de borde.

## Referencias
- Autor: Jean le Rond d'Alembert
- Autor: Leonhard Euler
- Autor: Pierre-Simon Laplace
- Autor: Joseph Fourier
- Obra: Théorie analytique de la chaleur (1822)

## Relacionados
[[Ecuaciones diferenciales ordinarias]] · [[Series de Fourier]] · [[Cálculo vectorial (gradiente, divergencia y rotacional)]] · [[Opciones financieras]]
