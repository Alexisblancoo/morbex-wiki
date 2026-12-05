---
type: concepto
status: activo
id: minimos-cuadrados
titulo: "Mínimos cuadrados"
ingles: "Least squares"
tipo: concepto
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Adrien-Marie Legendre", "Carl Friedrich Gauss"]
obras: ["Nouvelles méthodes pour la détermination des orbites des comètes (1805)"]
relacionados: ["regresion-lineal", "optimizacion-convexa", "valores-atipicos", "sobreajuste"]
sinonimos: ["minimos cuadrados ordinarios", "mco", "ajuste por minimos cuadrados"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Mínimos cuadrados

## En una frase
Es un procedimiento matemático que ajusta una línea o curva a datos observados minimizando la suma de las distancias verticales al cuadrado.

## Explicación
Formulado de manera independiente por Adrien-Marie Legendre y Carl Friedrich Gauss a comienzos del siglo XIX para calcular órbitas astronómicas, el método de mínimos cuadrados busca la fórmula que mejor resume una nube de puntos con ruido. Si y_i es el valor real y ŷ_i es el valor predicho por el modelo, el error o residuo es e_i = y_i - ŷ_i. En lugar de sumar errores simples —donde los positivos y negativos se cancelarían—, el método minimiza la suma de los cuadrados ∑ (y_i - ŷ_i)^2. Elevar al cuadrado garantiza que todos los desvíos sumen positivamente, penaliza más los errores grandes y produce una función suave y convexa con solución algebraica exacta en modelos lineales. Su principal vulnerabilidad es la sensibilidad a valores atípicos extremos.

## Ejemplo
Supongamos tres puntos (1, 2), (2, 4) y (3, 5). Si probamos la recta y = 2x, las predicciones son 2, 4 y 6; los errores son 0, 0 y -1, y la suma de cuadrados es 0^2 + 0^2 + (-1)^2 = 1. Al ajustar por mínimos cuadrados se obtiene y = 1,5x + 0,67, bajando la suma de cuadrados a unos 0,17.

## Para su negocio
Es el motor detrás de la regresión lineal en econometría, proyección de ventas, calibración de sensores y ciencia de datos. Enseña a medir el error global de un modelo y muestra por qué los datos atípicos distorsionan un ajuste.

## Referencias
- Autor: Adrien-Marie Legendre
- Autor: Carl Friedrich Gauss
- Obra: Nouvelles méthodes pour la détermination des orbites des comètes (1805)

## Relacionados
[[Regresión lineal]] · [[Optimización convexa]] · [[Valores atípicos]] · [[Sobreajuste]]
