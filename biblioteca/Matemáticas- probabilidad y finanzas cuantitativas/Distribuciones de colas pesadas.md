---
type: concepto
status: activo
id: distribuciones-de-colas-pesadas
titulo: "Distribuciones de colas pesadas"
ingles: "Heavy-tailed distributions"
tipo: concepto
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Vilfredo Pareto", "Paul Lévy", "Benoit Mandelbrot"]
obras: []
relacionados: ["distribucion-normal", "ley-de-potencias", "cisne-negro", "valor-en-riesgo-var"]
sinonimos: ["colas pesadas", "colas gruesas", "fat tails"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Distribuciones de colas pesadas

## En una frase
Son modelos de probabilidad donde los eventos extremos ocurren con mucha mayor frecuencia e impacto de lo que predice una distribución normal.

## Explicación
En una distribución normal, los valores alejados más de cinco desviaciones estándar son prácticamente imposibles; en una distribución de colas pesadas, la probabilidad de esos extremos decae mucho más lento, siguiendo a menudo funciones polinomiales en lugar de exponenciales. Ejemplos clásicos son las distribuciones de Pareto, Cauchy o t de Student con pocos grados de libertad. Cuando las colas son muy pesadas, la varianza —e incluso la media teórica— puede ser infinita, lo que vuelve inestables los promedios muestrales habituales. Esto implica que un solo evento extremo puede dominar el resultado acumulado de años enteros. En finanzas, seguros y logística, ignorar la presencia de colas pesadas lleva a subestimar gravemente pérdidas máximas, incumplimientos simultáneos o retrasos catastróficos en la cadena de suministro.

## Ejemplo
Supongamos una cartera de 100 clientes donde 99 compran por 100 dólares y 1 cliente compra por 10.100 dólares. El promedio es (9.900 + 10.100) / 100 = 200 dólares, aunque casi nadie gasta esa cifra y más de la mitad del ingreso (10.100 de 20.000 dólares) depende de un único valor extremo.

## Para su negocio
Se usa en gestión de riesgos bancarios, reaseguros, ciberseguridad y planificación de contingencias. Entrena el criterio para no confiar ciegamente en promedios históricos cuando un solo evento raro puede comprometer la continuidad operativa.

## Referencias
- Autor: Vilfredo Pareto
- Autor: Paul Lévy
- Autor: Benoit Mandelbrot

## Relacionados
[[Distribución normal]] · [[Ley de potencias]] · [[Cisne negro]] · [[Valor en riesgo (VaR)]]
