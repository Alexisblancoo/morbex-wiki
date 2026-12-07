---
type: concepto
status: activo
id: estructuras-de-datos
titulo: "Estructuras de datos"
ingles: "Data structures"
tipo: concepto
area: "Arquitectura de software"
nivel: básico
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Donald Knuth"]
obras: ["The Art of Computer Programming (1968)"]
relacionados: ["notacion-o-grande", "algoritmos-de-busqueda-y-ordenamiento", "arbol-de-sintaxis-abstracta", "programacion-dinamica"]
sinonimos: ["estructura de datos", "colecciones de datos", "tipos abstractos de datos"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Estructuras de datos

## En una frase
Manera organizada de guardar datos para que las operaciones necesarias resulten rápidas y ordenadas.

## Explicación
Una estructura de datos es una forma organizada de guardar información para que las operaciones necesarias resulten eficientes. Una lista conserva un orden; una pila atiende lo último que llegó; una cola atiende lo primero; una tabla de búsqueda asocia claves con valores; un árbol organiza jerarquías; un grafo representa relaciones. La elección no es un detalle: determina la velocidad de búsqueda, el orden de atención y la memoria consumida. Un sistema que debe consultar precios por código de producto necesita una estructura distinta de la que usa para registrar la secuencia de pedidos. La teoría de estructuras de datos estudia sus costos y sus garantías, y suele enseñarse junto al análisis de algoritmos. En la práctica, muchas mejoras de rendimiento no vienen de cambiar el lenguaje, sino de cambiar la forma en que se guardan los datos.

## Ejemplo
Un importador de repuestos guarda 5.000 productos. Si los tiene en una lista sin orden, cada consulta recorre el catálogo. Si los guarda en una tabla que asocia código con precio, la consulta encuentra el dato casi de inmediato. El catálogo es el mismo; cambia la organización y, con ella, el tiempo de respuesta en mostrador.

## Para su negocio
Ofrece una pregunta útil al evaluar un sistema: dónde se guarda cada dato y qué tan rápido se llega a él. Esa pregunta explica demoras que no dependen de la conexión ni del equipo, sino de cómo está ordenada la información.

## Referencias
- Autor: Donald Knuth
- Obra: The Art of Computer Programming (1968)

## Relacionados
[[Notación O grande]] · [[Algoritmos de búsqueda y ordenamiento]] · [[Árbol de sintaxis abstracta]] · [[Programación dinámica]]
