---
type: concepto
status: activo
id: agrupar-y-resumir-groupby
titulo: "Agrupar y resumir (groupby)"
ingles: "Group by and summarize"
tipo: concepto
area: "Ciencia de datos y Python"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Ciencia de datos y Python]]"
autores: ["Hadley Wickham"]
obras: ["The Split-Apply-Combine Strategy for Data Analysis (2011)"]
relacionados: ["dataframe", "biblioteca-pandas", "visualizacion-de-datos", "series-de-tiempo"]
sinonimos: ["groupby", "agrupar", "resumir por grupos", "agregacion"]
fuentes: []
tags: [biblioteca, ciencia-de-datos-y-python]
---
# Agrupar y resumir (groupby)

## En una frase
Operación que separa las filas por claves, calcula un resumen para cada grupo y une los resultados.

## Explicación
Agrupar y resumir consiste en dividir una tabla según una o varias columnas, aplicar un cálculo a cada grupo y reunir los resultados. Es la base de preguntas como ventas por sucursal, costo por proveedor o unidades por mes. En pandas, groupby organiza ese proceso y permite sumar, contar, promediar o calcular varias medidas a la vez. La clave está en elegir una unidad de análisis coherente, es decir, qué representa cada fila: si se agrupa por producto pero hay filas por lote, el total puede duplicarse. También importa decidir qué hacer con valores faltantes y con grupos pequeños. Un resumen no reemplaza la revisión de los datos de origen; una categoría mal escrita crea un grupo separado. Documentar la regla de agrupación y el cálculo aplicado hace que dos personas obtengan la misma cifra.

## Ejemplo
Un importador de repuestos en Santa Cruz agrupa 600 filas de ventas por categoría. Tres categorías venden 4.000, 3.000 y 3.000 dólares; el total es 10.000. Con 200, 150 y 250 filas, los promedios son 20, 20 y 12 dólares. La tercera vende más unidades, pero con menor ticket promedio.

## Para su negocio
Ayuda a formular preguntas por categoría, sucursal o período, y a comprobar que la clave de agrupación no mezcle unidades distintas ni multiplique registros.

## Referencias
- Autor: Hadley Wickham
- Obra: The Split-Apply-Combine Strategy for Data Analysis (2011)

## Relacionados
[[DataFrame]] · [[Biblioteca pandas]] · [[Visualización de datos]] · [[Series de tiempo]]
