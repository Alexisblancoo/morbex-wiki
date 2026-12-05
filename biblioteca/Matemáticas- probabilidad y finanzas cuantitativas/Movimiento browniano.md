---
type: concepto
status: activo
id: movimiento-browniano
titulo: "Movimiento browniano"
ingles: "Brownian motion"
tipo: concepto
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Robert Brown", "Louis Bachelier", "Albert Einstein", "Norbert Wiener"]
obras: ["Théorie de la spéculation (1900)"]
relacionados: ["procesos-estocasticos", "calculo-de-ito", "distribucion-normal", "modelo-de-black-scholes-merton"]
sinonimos: ["proceso de wiener", "caminata aleatoria continua", "ruido browniano"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Movimiento browniano

## En una frase
Es un proceso aleatorio de tiempo continuo con trayectorias continuas pero tan irregulares que nunca son diferenciables en ningún punto.

## Explicación
Observado originalmente por el botánico Robert Brown en granos de polen suspendidos en agua, y formalizado matemáticamente por Louis Bachelier, Albert Einstein y Norbert Wiener, el movimiento browniano estándar W(t) es el bloque constructivo fundamental de las finanzas cuantitativas en tiempo continuo. Comienza en W(0) = 0 y cumple tres reglas clave: sus trayectorias son continuas (no dan saltos bruscos), sus incrementos en intervalos disjuntos son independientes, y cada incremento W(t + Δt) - W(t) sigue una distribución normal con media 0 y varianza igual al tiempo transcurrido Δt. Como la desviación estándar crece con √Δt y no con Δt, al hacer zoom sobre la gráfica la curva mantiene una rugosidad fractal infinita. En modelos financieros suele combinarse con una tendencia fija para describir la evolución aleatoria de precios.

## Ejemplo
Supongamos un movimiento browniano estándar que parte en W(0) = 0. Tras Δt = 4 días, la varianza acumulada es 4 y la desviación estándar es √4 = 2. Si luego transcurren otros 5 días más (total 9 días), la desviación estándar desde el inicio sube a √9 = 3, creciendo con la raíz del tiempo y no linealmente.

## Para su negocio
Es la base de modelos de valoración de derivados, física estadística y simulación de ruido en ingeniería. Enseña que la incertidumbre acumulada suele crecer más lento que el tiempo lineal, pero genera trayectorias impredecibles en cada instante.

## Referencias
- Autor: Robert Brown
- Autor: Louis Bachelier
- Autor: Albert Einstein
- Autor: Norbert Wiener
- Obra: Théorie de la spéculation (1900)

## Relacionados
[[Procesos estocásticos]] · [[Cálculo de Itô]] · [[Distribución normal]] · [[Modelo de Black-Scholes-Merton]]
