---
type: concepto
status: activo
id: calculo-de-ito
titulo: "Cálculo de Itô"
ingles: "Itô calculus"
tipo: teoria
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Kiyosi Itô"]
obras: ["On stochastic differential equations (1951)"]
relacionados: ["movimiento-browniano", "modelo-de-black-scholes-merton", "procesos-estocasticos", "martingala"]
sinonimos: ["lema de ito", "integral de ito", "calculo estocastico"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Cálculo de Itô

## En una frase
Es una extensión del cálculo diferencial e integral diseñada para operar con funciones aleatorias tan irregulares como el movimiento browniano.

## Explicación
El cálculo clásico de Newton y Leibniz falla cuando intenta derivar o integrar respecto a un movimiento browniano, porque su trayectoria oscila demasiado rápido: la suma de los incrementos al cuadrado no tiende a cero, sino al tiempo transcurrido, expresado simbólicamente como (dW)^2 = dt. En la década de 1940, el matemático japonés Kiyosi Itô resolvió este obstáculo creando una integral estocástica que solo usa información disponible hasta cada instante (sin anticipar el futuro) y formulando el célebre lema de Itô. Este lema actúa como la regla de la cadena del mundo aleatorio: al diferenciar una función f(x, t) que depende de un proceso estocástico, aparece un término adicional proporcional a la segunda derivada de f multiplicada por la varianza del proceso. Sin este ajuste cuadrático, las ecuaciones financieras darían resultados erróneos.

## Ejemplo
Supongamos f(W) = W^2, donde W es un movimiento browniano que parte en 0. En cálculo clásico, d(W^2) sería 2W dW y su esperanza sería 0. Con el lema de Itô aparece el término extra de segunda derivada (f'' = 2): d(W^2) = 2W dW + dt, cuya esperanza en t = 1 vale 1, coincidiendo con la varianza real.

## Para su negocio
Es la herramienta matemática detrás de la ingeniería financiera, la valoración de derivados y el control estocástico en robótica y aeronáutica. Muestra cómo la volatilidad modifica el crecimiento promedio de un sistema no lineal.

## Referencias
- Autor: Kiyosi Itô
- Obra: On stochastic differential equations (1951)

## Relacionados
[[Movimiento browniano]] · [[Modelo de Black-Scholes-Merton]] · [[Procesos estocásticos]] · [[Martingala]]
