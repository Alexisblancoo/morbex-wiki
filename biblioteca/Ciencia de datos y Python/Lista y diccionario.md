---
type: concepto
status: activo
id: lista-y-diccionario
titulo: "Lista y diccionario"
ingles: "List and dictionary"
tipo: concepto
area: "Ciencia de datos y Python"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Ciencia de datos y Python]]"
autores: []
obras: []
relacionados: ["variable-y-tipo-de-dato", "archivo-csv", "biblioteca-pandas", "dataframe"]
sinonimos: ["lista y diccionario", "lista en python", "diccionario en python"]
fuentes: []
tags: [biblioteca, ciencia-de-datos-y-python]
---
# Lista y diccionario

## En una frase
Una lista ordena valores por posición; un diccionario los guarda bajo claves para buscarlos por nombre.

## Explicación
En Python, una lista es una colección ordenada de valores a los que se accede por su posición. Puede contener números, textos, otras listas o elementos repetidos, y su contenido puede modificarse. Un diccionario, en cambio, guarda pares de clave y valor: cada clave identifica un dato y permite recuperarlo por nombre en lugar de por posición. Las claves de un diccionario son únicas y, en las versiones modernas del lenguaje, conservan el orden de inserción. La lista resulta útil para secuencias de ventas, movimientos o productos; el diccionario, para fichas con campos como código, precio y stock. Elegir una u otra estructura afecta la claridad del programa y la forma de buscar información. También influye en el rendimiento cuando el volumen de datos crece, porque la búsqueda por clave y la búsqueda por posición no se comportan igual.

## Ejemplo
Supongamos que una tienda en Los Pozos anota las ventas de tres días en una lista: 1.200, 1.500 y 900 bolivianos; la suma es 3.600. Para un producto, usa un diccionario con código, precio y stock: 40 bolivianos y 25 unidades, es decir, 1.000 bolivianos de inventario. La lista conserva el orden de los días; el diccionario permite buscar el precio por su clave.

## Para su negocio
Ayuda a distinguir entre una secuencia de movimientos y una ficha de producto, lo que facilita ordenar ventas, buscar códigos y evitar confundir posición con identidad.

## Relacionados
[[Variable y tipo de dato]] · [[Archivo CSV]] · [[Biblioteca pandas]] · [[DataFrame]]
