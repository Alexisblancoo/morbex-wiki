---
type: concepto
status: activo
id: dataframe
titulo: "DataFrame"
ingles: "DataFrame"
tipo: concepto
area: "Ciencia de datos y Python"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Ciencia de datos y Python]]"
autores: ["John M. Chambers", "Wes McKinney"]
obras: ["Statistical Models in S (1992)", "Python for Data Analysis (2012)"]
relacionados: ["biblioteca-pandas", "variable-y-tipo-de-dato", "limpieza-de-datos", "archivo-csv", "agrupar-y-resumir-groupby"]
sinonimos: ["dataframe", "tabla de datos"]
fuentes: []
tags: [biblioteca, ciencia-de-datos-y-python]
---
# DataFrame

## En una frase
Tabla de datos con filas y columnas etiquetadas que reúne valores del mismo tipo por columna.

## Explicación
Un DataFrame es una estructura bidimensional organizada en filas y columnas con etiquetas. Cada columna funciona como una serie de valores y suele tener un tipo predominante, como número, texto o fecha; cada fila representa un caso. En pandas se crea desde archivos, consultas o diccionarios y permite filtrar, ordenar, calcular columnas y unir tablas. Su parecido con una hoja de cálculo facilita la lectura, pero su lógica es la de un programa: las operaciones se aplican por columnas completas y el índice identifica filas. Un índice duplicado o desordenado puede producir uniones incorrectas. También importa que los nombres de columna sean únicos y estables. Un DataFrame bien construido conserva una fila por unidad de análisis, por ejemplo una venta, y evita mezclar totales con detalles.

## Ejemplo
Un importador de repuestos en Santa Cruz arma un DataFrame con una fila por producto. Supongamos 30 filas y un costo puesto en almacén de 60 dólares por unidad. Si cada producto tiene 5 unidades, el costo de esa línea es 300 dólares. La tabla permite sumar las 30 líneas sin confundir productos con unidades.

## Para su negocio
Ayuda a precisar qué representa cada fila y cada columna antes de calcular totales, y a detectar tablas que mezclan ventas, productos y resúmenes.

## Referencias
- Autor: John M. Chambers
- Autor: Wes McKinney
- Obra: Statistical Models in S (1992)
- Obra: Python for Data Analysis (2012)

## Relacionados
[[Biblioteca pandas]] · [[Variable y tipo de dato]] · [[Limpieza de datos]] · [[Archivo CSV]] · [[Agrupar y resumir (groupby)]]
