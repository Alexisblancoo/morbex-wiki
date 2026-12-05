---
type: concepto
status: activo
id: teorema-central-del-limite
titulo: "Teorema central del límite"
ingles: "Central limit theorem"
tipo: teoria
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Abraham de Moivre", "Pierre-Simon Laplace", "Aleksandr Lyapunov"]
obras: ["Théorie analytique des probabilités (1812)"]
relacionados: ["distribucion-normal", "ley-de-los-grandes-numeros", "intervalo-de-confianza", "distribuciones-de-colas-pesadas"]
sinonimos: ["teorema del limite central", "tcl", "convergencia a la normal"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Teorema central del límite

## En una frase
Establece que el promedio de muchas variables aleatorias independientes tiende a seguir una distribución normal, sin importar la forma original de los datos.

## Explicación
Este teorema es uno de los pilares de la estadística moderna. Explica que, si se suman o promedian n variables aleatorias independientes e idénticamente distribuidas con media μ y varianza finita σ^2, la distribución de ese promedio se aproxima cada vez más a una distribución normal a medida que n crece. Lo notable es que este resultado se cumple incluso cuando los datos originales siguen formas muy distintas, como distribuciones uniformes o asimétricas. Además, la desviación estándar del promedio disminuye proporcionalmente a 1/√n, es decir, σ/√n: cuadruplicar el tamaño de la muestra reduce a la mitad la dispersión del promedio. El teorema deja de cumplirse cuando la varianza es infinita, como ocurre en ciertas distribuciones de colas muy pesadas, o cuando las observaciones dependen fuertemente unas de otras.

## Ejemplo
Supongamos que las ventas diarias de un comercio tienen una distribución irregular con desviación estándar de 400 dólares. Si se analiza el promedio de 100 días independientes, la desviación estándar de ese promedio muestral cae a 400 / √100 = 400 / 10 = 40 dólares, y su comportamiento se aproxima a una campana normal.

## Para su negocio
Es la base de las encuestas de mercado, las pruebas estadísticas A/B y los intervalos de confianza en análisis de datos. Ayuda a evaluar qué tamaño de muestra aporta estabilidad real a una medición antes de sacar conclusiones.

## Referencias
- Autor: Abraham de Moivre
- Autor: Pierre-Simon Laplace
- Autor: Aleksandr Lyapunov
- Obra: Théorie analytique des probabilités (1812)

## Relacionados
[[Distribución normal]] · [[Ley de los grandes números]] · [[Intervalo de confianza]] · [[Distribuciones de colas pesadas]]
