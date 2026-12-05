---
type: concepto
status: activo
id: espacios-de-hilbert
titulo: "Espacios de Hilbert"
ingles: "Hilbert spaces"
tipo: concepto
area: "Matemáticas: análisis"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- análisis|Mapa - Matemáticas: análisis]]"
autores: ["David Hilbert", "John von Neumann"]
obras: ["Mathematische Grundlagen der Quantenmechanik (1932)"]
relacionados: ["espacios-de-banach", "series-de-fourier", "integral-de-lebesgue", "regresion-lineal"]
sinonimos: ["espacio con producto interno", "espacio l2", "ortogonalidad", "proyeccion ortogonal"]
fuentes: []
tags: [biblioteca, matematicas-analisis]
---
# Espacios de Hilbert

## En una frase
Espacios de Banach provistos de un producto interno que permite definir ángulos, perpendicularidad y proyecciones incluso en infinitas dimensiones.

## Explicación
Un espacio de Hilbert es un tipo especial de espacio de Banach cuya norma proviene de un producto interno ⟨x, y⟩. Gracias a esa estructura adicional, se generalizan a espacios de funciones de dimensión infinita conceptos geométricos clásicos del espacio euclidiano: ángulos, ortogonalidad (perpendicularidad), el teorema de Pitágoras y las proyecciones ortogonales. Una propiedad sobresaliente es que, dado cualquier subespacio cerrado, siempre existe una única mejor aproximación —la proyección ortogonal— que minimiza la distancia cuadrática. Los espacios de Hilbert permiten descomponer funciones complejas en bases ortonormales, como las series de Fourier en el espacio L^2 de funciones de cuadrado integrable, y constituyen el lenguaje matemático estándar de la mecánica cuántica y el procesamiento moderno de señales.

## Ejemplo
En R^3 con el producto interno usual, u = (1, 2, 0) y v = (-2, 1, 0) cumplen u·v = 1(-2) + 2(1) + 0(0) = 0, así que son ortogonales. Sus normas al cuadrado son ||u||^2 = 5 y ||v||^2 = 5, verificando Pitágoras: ||u + v||^2 = ||(-1, 3, 0)||^2 = 1 + 9 = 10 = 5 + 5.

## Para su negocio
Sustentan la regresión por mínimos cuadrados, el análisis de componentes principales, las máquinas de vectores de soporte (kernels) y el filtrado óptimo de señales. En términos prácticos, formalizan cómo hallar la mejor aproximación a datos ruidosos.

## Referencias
- Autor: David Hilbert
- Autor: John von Neumann
- Obra: Mathematische Grundlagen der Quantenmechanik (1932)

## Relacionados
[[Espacios de Banach]] · [[Series de Fourier]] · [[Integral de Lebesgue]] · [[Regresión lineal]]
