---
type: concepto
status: activo
id: analisis-lexico-y-analisis-sintactico
titulo: "Análisis léxico y análisis sintáctico"
ingles: "Lexical analysis and parsing"
tipo: concepto
area: "Arquitectura de software"
nivel: básico
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Alfred Aho", "Jeffrey Ullman"]
obras: ["Compilers: Principles, Techniques, and Tools (1986)"]
relacionados: ["compilador", "arbol-de-sintaxis-abstracta", "expresiones-regulares", "automata-finito"]
sinonimos: ["analisis lexico", "analisis sintactico", "tokenizacion", "parseo"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Análisis léxico y análisis sintáctico

## En una frase
Dos pasos iniciales: separar el texto en piezas con significado y verificar que esas piezas sigan un orden válido.

## Explicación
Todo lenguaje, sea de programación o un conjunto de mensajes de clientes, se procesa en dos pasos iniciales. El análisis léxico recorre el texto carácter por carácter y agrupa las piezas con significado: números, palabras, signos. El resultado son fichas pequeñas llamadas tokens. El análisis sintáctico toma esas fichas y verifica que aparezcan en un orden permitido por la gramática; si el orden falla, informa un error de estructura. La comparación cotidiana es leer una oración: primero se identifican las palabras y luego se revisa si la oración está bien armada. Ninguno de los dos pasos juzga todavía si el pedido tiene sentido comercial; solo describen la forma. Ambos alimentan las etapas siguientes y son la base de los asistentes que interpretan mensajes de clientes.

## Ejemplo
Un bot recibe el mensaje «cuánto cuesta pagar 1.000 dólares». El análisis léxico produce las fichas cuánto, cuesta, pagar, 1.000 y dólares. El análisis sintáctico reconoce la estructura: una consulta de precio, con un monto y una moneda. Con esa forma identificada, el sistema puede responder sin confundir el monto con una cantidad de productos.

## Para su negocio
Sirve para entender por qué un asistente falla ante una frase mal escrita o ambigua: el problema puede estar en la separación de palabras o en la estructura, no en la inteligencia del sistema. Esa lectura orienta mejoras concretas en los formularios y mensajes que recibe.

## Referencias
- Autor: Alfred Aho
- Autor: Jeffrey Ullman
- Obra: Compilers: Principles, Techniques, and Tools (1986)

## Relacionados
[[Compilador]] · [[Árbol de sintaxis abstracta]] · [[Expresiones regulares]] · [[Autómata finito]]
