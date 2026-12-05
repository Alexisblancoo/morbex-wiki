---
type: concepto
status: activo
id: metodo-de-newton-raphson
titulo: "Método de Newton-Raphson"
ingles: "Newton-Raphson method"
tipo: concepto
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Isaac Newton", "Joseph Raphson", "Thomas Simpson"]
obras: ["Analysis aequationum universalis (1690)"]
relacionados: ["tasa-interna-de-retorno", "optimizacion-convexa", "modelo-de-black-scholes-merton"]
sinonimos: ["metodo de newton", "busqueda de raices", "algoritmo tangente"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Método de Newton-Raphson

## En una frase
Es un algoritmo iterativo rápido que encuentra raíces de ecuaciones aproximando la curva con su recta tangente en cada paso.

## Explicación
Cuando una ecuación no puede despejarse con álgebra elemental —como ocurre al buscar la tasa interna de retorno de un proyecto largo o la volatilidad implícita de una opción—, se recurre a métodos numéricos. El método de Newton-Raphson parte de un valor inicial x_0 y traza la recta tangente a la función f(x) en ese punto; el lugar donde esa tangente corta el eje horizontal se convierte en la siguiente aproximación: x_(n+1) = x_n - f(x_n) / f'(x_n), donde f'(x_n) es la derivada. Si el punto inicial está suficientemente cerca de la solución y la derivada no es nula, la precisión suele duplicarse en cada iteración (convergencia cuadrática). Sin embargo, puede fallar o divergir si la tangente queda casi horizontal o si existen múltiples soluciones.

## Ejemplo
Para hallar √10 resolvemos f(x) = x^2 - 10 = 0, con derivada f'(x) = 2x. Partiendo de x_0 = 3, f(3) = -1 y f'(3) = 6, así que x_1 = 3 - (-1)/6 = 3,1667. En el siguiente paso, x_2 = 3,1667 - (3,1667^2 - 10) / (2 × 3,1667) ≈ 3,1623, ya exacto hasta tres decimales (√10 ≈ 3,16228).

## Para su negocio
Se emplea en calculadoras financieras para hallar la TIR, en motores de optimización, simulación de circuitos y aprendizaje automático. Ilustra cómo resolver problemas complejos mediante aproximaciones sucesivas bien guiadas.

## Referencias
- Autor: Isaac Newton
- Autor: Joseph Raphson
- Autor: Thomas Simpson
- Obra: Analysis aequationum universalis (1690)

## Relacionados
[[Tasa interna de retorno (TIR)]] · [[Optimización convexa]] · [[Modelo de Black-Scholes-Merton]]
