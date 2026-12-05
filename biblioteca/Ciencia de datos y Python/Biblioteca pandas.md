---
type: concepto
status: activo
id: biblioteca-pandas
titulo: "Biblioteca pandas"
ingles: "pandas library"
tipo: concepto
area: "Ciencia de datos y Python"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Ciencia de datos y Python]]"
autores: ["Wes McKinney"]
obras: ["Python for Data Analysis (2012)"]
relacionados: ["dataframe", "limpieza-de-datos", "archivo-csv", "agrupar-y-resumir-groupby"]
sinonimos: ["pandas", "libreria pandas"]
fuentes: []
tags: [biblioteca, ciencia-de-datos-y-python]
---
# Biblioteca pandas

## En una frase
Biblioteca de Python para manipular datos tabulares mediante Series y DataFrame.

## Explicación
pandas es una biblioteca de código abierto para el análisis de datos en Python, creada por Wes McKinney y difundida desde finales de la década de 2000. Su unidad central es el DataFrame, una tabla con filas y columnas etiquetadas, complementada por la Series, que representa una columna o secuencia. Permite leer archivos CSV y Excel, filtrar filas, crear columnas calculadas, agrupar, combinar tablas y tratar fechas. Está construida sobre NumPy, la biblioteca de cálculo numérico, y se integra con herramientas de visualización y aprendizaje automático. Su sintaxis reduce el código necesario, pero no garantiza datos correctos: tipos mal definidos, duplicados o fechas ambiguas producen resultados engañosos. También exige cuidar la memoria en archivos grandes. Su valor está en repetir una transformación sobre datos nuevos y dejar rastro de las reglas.

## Ejemplo
Una tienda de Los Pozos usa pandas para leer 1.000 ventas, filtrar 50 devoluciones y sumar importes. Quedan 950 ventas válidas; si el promedio es 20 dólares, el total es 950 × 20 = 19.000 dólares. La misma rutina se aplica al archivo siguiente.

## Para su negocio
Ayuda a pensar qué transformaciones se repiten cada semana y cuáles pueden quedar escritas como reglas sobre tablas, en lugar de depender de copiar y pegar.

## Referencias
- Autor: Wes McKinney
- Obra: Python for Data Analysis (2012)

## Relacionados
[[DataFrame]] · [[Limpieza de datos]] · [[Archivo CSV]] · [[Agrupar y resumir (groupby)]]
