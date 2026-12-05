---
type: concepto
status: activo
id: archivo-csv
titulo: "Archivo CSV"
ingles: "CSV file"
tipo: concepto
area: "Ciencia de datos y Python"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Ciencia de datos y Python]]"
autores: ["Yakov Shafranovich"]
obras: ["RFC 4180 (2005)"]
relacionados: ["limpieza-de-datos", "valores-faltantes", "biblioteca-pandas", "sql-y-bases-de-datos"]
sinonimos: ["csv", "archivo separado por comas", "fichero csv"]
fuentes: []
tags: [biblioteca, ciencia-de-datos-y-python]
---
# Archivo CSV

## En una frase
Un archivo CSV guarda datos en forma de tabla usando filas y columnas separadas por comas.

## Explicación
Un archivo CSV es un archivo de texto que representa una tabla: cada línea suele corresponder a una fila y las columnas se separan mediante comas u otro delimitador. La primera línea contiene normalmente los nombres de las columnas. El formato es simple y ampliamente usado para intercambiar datos entre planillas, sistemas contables y programas de análisis, pero no es completamente uniforme. Los campos con comas, comillas o saltos de línea requieren reglas de entrecomillado; además, distintos países usan coma o punto como separador decimal. La codificación de caracteres también puede alterar tildes y símbolos. El RFC 4180, publicado en 2005, describió una convención común, aunque muchas herramientas agregan variantes. Antes de calcular totales, es necesario revisar encabezados, tipos de datos, separadores y filas vacías, porque un CSV no impone por sí mismo validaciones ni relaciones entre tablas.

## Ejemplo
Supongamos que un importador de repuestos en Santa Cruz recibe un CSV con tres filas: 10, 20 y 30 unidades, todas a 5 dólares. La suma es 60 unidades y el costo total, 300 dólares. Si una fila trae una coma decimal o un encabezado distinto, el cálculo puede desviarse. La revisión del archivo antes de sumar evita confundir texto con números.

## Para su negocio
Ayuda a reconocer el formato de intercambio más común entre proveedores, planillas y sistemas, y a revisar encabezados, separadores y decimales antes de confiar en una suma.

## Referencias
- Autor: Yakov Shafranovich
- Obra: RFC 4180 (2005)

## Relacionados
[[Limpieza de datos]] · [[Valores faltantes]] · [[Biblioteca pandas]] · [[SQL y bases de datos]]
