---
type: concepto
status: activo
id: espacios-metricos-y-completitud
titulo: "Espacios métricos y completitud"
ingles: "Metric spaces and completeness"
tipo: concepto
area: "Matemáticas: análisis"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- análisis|Mapa - Matemáticas: análisis]]"
autores: ["Maurice Fréchet", "Felix Hausdorff"]
obras: ["Grundzüge der Mengenlehre (1914)"]
relacionados: ["sucesiones-y-convergencia", "continuidad", "espacios-de-banach", "espacios-de-hilbert"]
sinonimos: ["espacio metrico", "espacio completo", "desigualdad triangular", "distancia matematica"]
fuentes: []
tags: [biblioteca, matematicas-analisis]
---
# Espacios métricos y completitud

## En una frase
Conjuntos equipados con una noción formal de distancia, que se llaman completos cuando ninguna sucesión convergente en sí misma escapa del espacio.

## Explicación
Un espacio métrico es un conjunto cualquiera dotado de una función de distancia d(x, y) que satisface cuatro axiomas básicos: nunca es negativa, vale cero solo si ambos elementos coinciden, es simétrica y cumple la desigualdad triangular (ir directo nunca es más largo que pasar por un tercer punto). Esta abstracción permite hablar de cercanía, límites y continuidad no solo entre números, sino también entre vectores, funciones, textos o imágenes. Un espacio métrico es completo cuando toda sucesión de Cauchy —aquella cuyos términos se aproximan indefinidamente entre sí— converge a un elemento que pertenece al propio espacio, es decir, no tiene agujeros. La completitud es esencial para teoremas como el del punto fijo de Banach, que garantiza soluciones únicas de múltiples ecuaciones.

## Ejemplo
En los números racionales con distancia d(x, y) = |x - y|, la sucesión 1; 1,4; 1,41; 1,414; ... se aproxima a √2. Sus términos se acercan cada vez más entre sí, pero su límite √2 no es racional. Por eso los racionales no son un espacio completo; los números reales sí lo son.

## Para su negocio
En ciencia de datos y aprendizaje automático, definir correctamente la distancia entre clientes, productos o documentos determina la calidad de la segmentación y las recomendaciones. La completitud asegura estabilidad en algoritmos iterativos de cálculo.

## Referencias
- Autor: Maurice Fréchet
- Autor: Felix Hausdorff
- Obra: Grundzüge der Mengenlehre (1914)

## Relacionados
[[Sucesiones y convergencia]] · [[Continuidad]] · [[Espacios de Banach]] · [[Espacios de Hilbert]]
