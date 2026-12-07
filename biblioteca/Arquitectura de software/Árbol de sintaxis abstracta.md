---
type: concepto
status: activo
id: arbol-de-sintaxis-abstracta
titulo: "Árbol de sintaxis abstracta"
ingles: "Abstract syntax tree (AST)"
tipo: concepto
area: "Arquitectura de software"
nivel: intermedio
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: []
obras: []
relacionados: ["compilador", "analisis-lexico-y-analisis-sintactico", "estructuras-de-datos", "expresiones-regulares"]
sinonimos: ["ast", "arbol sintactico", "arbol de sintaxis"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Árbol de sintaxis abstracta

## En una frase
Representación en forma de árbol que muestra la estructura de una frase o programa, sin detalles irrelevantes.

## Explicación
Un árbol de sintaxis abstracta es una representación en forma de árbol de la estructura de una frase o de un programa. Cada nodo interno representa una operación y sus ramas son los elementos que esa operación necesita; las hojas contienen los valores. El adjetivo abstracta indica que se descartan detalles irrelevantes, como espacios, comas o paréntesis, y se conserva solo lo que cambia el significado. Gracias a esa forma, un programa puede recorrer el árbol y aplicar reglas nodo por nodo: calcular, validar o traducir. Es una pieza central de los compiladores, de las herramientas que revisan estilo de código y de los asistentes que deben interpretar pedidos. Su ventaja es que separa la forma del texto de la lógica que se aplica después, lo que hace el análisis más ordenado y verificable.

## Ejemplo
Un bot recibe «pagar 1.000 dólares en dos cuotas». El árbol resultante tiene una operación principal, pagar, con tres datos colgando: monto 1.000, moneda dólares y cuotas 2. Si el mensaje dijera «en dos cuotas pagar dólares 1.000», el árbol sería equivalente y el bot respondería igual.

## Para su negocio
Muestra por qué dos mensajes escritos de forma distinta pueden entenderse como el mismo pedido. También explica por qué un asistente puede revisar cada parte de una solicitud por separado antes de responder, en lugar de tratar el texto como un bloque indivisible.

## Relacionados
[[Compilador]] · [[Análisis léxico y análisis sintáctico]] · [[Estructuras de datos]] · [[Expresiones regulares]]
