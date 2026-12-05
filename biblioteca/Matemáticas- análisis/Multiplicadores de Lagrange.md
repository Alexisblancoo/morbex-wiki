---
type: concepto
status: activo
id: multiplicadores-de-lagrange
titulo: "Multiplicadores de Lagrange"
ingles: "Lagrange multipliers"
tipo: concepto
area: "Matemáticas: análisis"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- análisis|Mapa - Matemáticas: análisis]]"
autores: ["Joseph-Louis Lagrange"]
obras: ["Mécanique analytique (1788)"]
relacionados: ["derivada", "calculo-vectorial-gradiente-divergencia-y-rotacional", "frontera-eficiente", "teoria-del-consumidor", "utilidad-marginal"]
sinonimos: ["optimizacion con restricciones", "precio sombra", "metodo de lagrange", "lagrangiano"]
fuentes: []
tags: [biblioteca, matematicas-analisis]
---
# Multiplicadores de Lagrange

## En una frase
Método para hallar máximos o mínimos de una función de varias variables sujeta a restricciones de igualdad, revelando el valor marginal de cada restricción.

## Explicación
En muchos problemas reales no se busca optimizar una función libremente, sino respetando límites exactos de presupuesto, espacio o capacidad. El método de los multiplicadores de Lagrange resuelve cómo maximizar o minimizar f(x, y, ...) bajo restricciones g(x, y, ...) = c. Su intuición geométrica es nítida: en un punto óptimo restringido, las curvas de nivel de la función objetivo y de la restricción son tangentes, por lo que sus gradientes apuntan en la misma dirección y cumplen ∇f = λ∇g. La incógnita auxiliar λ —el multiplicador de Lagrange— tiene una interpretación económica valiosísima llamada precio sombra: mide cuánto mejoraría aproximadamente el resultado óptimo si se relajara la restricción en una unidad adicional.

## Ejemplo
Supongamos un depósito en Santa Cruz que busca cercar un patio rectangular de área A = x * y usando exactamente 40 metros de malla (restricción 2x + 2y = 40). Al igualar gradientes (y, x) = λ(2, 2) resulta x = y; con la restricción se obtiene x = 10 y y = 10 metros, logrando el área máxima de 100 metros cuadrados.

## Para su negocio
Se aplica en asignación de presupuestos limitados, optimización de carteras (frontera eficiente), teoría del consumidor y programación de producción. El precio sombra ayuda a identificar qué cuello de botella limita más los resultados del negocio.

## Referencias
- Autor: Joseph-Louis Lagrange
- Obra: Mécanique analytique (1788)

## Relacionados
[[Derivada]] · [[Cálculo vectorial (gradiente, divergencia y rotacional)]] · [[Frontera eficiente]] · [[Teoría del consumidor]] · [[Utilidad marginal]]
