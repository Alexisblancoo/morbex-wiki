---
type: concepto
status: activo
id: compilador
titulo: "Compilador"
ingles: "Compiler"
tipo: concepto
area: "Arquitectura de software"
nivel: básico
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Grace Hopper", "John Backus", "Alfred Aho", "Ravi Sethi", "Jeffrey Ullman"]
obras: ["Compilers: Principles, Techniques, and Tools (1986)"]
relacionados: ["analisis-lexico-y-analisis-sintactico", "arbol-de-sintaxis-abstracta", "expresiones-regulares", "maquina-de-estados-en-software"]
sinonimos: ["compilacion", "compilador de codigo", "traductor de programas"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Compilador

## En una frase
Programa que traduce un texto completo a instrucciones ejecutables antes de usarlo, en lugar de traducir frase por frase mientras se ejecuta.

## Explicación
Un compilador es un programa que recibe un texto escrito en un lenguaje y lo transforma, antes de usarlo, en instrucciones que otra máquina puede ejecutar. Trabaja en etapas: separa palabras, revisa la gramática, comprueba el sentido, genera código y lo optimiza. Su rasgo distintivo es que hace ese trabajo una sola vez y entrega un resultado listo para repetir. El intérprete, en cambio, traduce mientras el programa se ejecuta. La analogía útil es la de un traductor que entrega el libro completo en otro idioma, frente a alguien que traduce en vivo cada frase. Esa diferencia cambia la velocidad, la forma de detectar errores y el modo de distribuir el resultado. Los compiladores también se usan para validar reglas de negocio escritas por personas y para convertir plantillas en procesos ejecutables.

## Ejemplo
Supongamos que un importador de repuestos de Santa Cruz escribe sus reglas de descuento en un lenguaje sencillo. Un compilador revisa esas reglas una vez, detecta incoherencias y las convierte en un programa que arma cotizaciones. Al usarlo, la computadora no vuelve a interpretar el texto original: solo ejecuta el resultado ya preparado.

## Para su negocio
Ayuda a separar las herramientas que preparan el trabajo una vez de las que lo repiten en cada uso. Esa distinción explica por qué algunos sistemas responden rápido y otros se vuelven lentos cuando crece el volumen de operaciones.

## Referencias
- Autor: Grace Hopper
- Autor: John Backus
- Autor: Alfred Aho
- Autor: Ravi Sethi
- Autor: Jeffrey Ullman
- Obra: Compilers: Principles, Techniques, and Tools (1986)

## Relacionados
[[Análisis léxico y análisis sintáctico]] · [[Árbol de sintaxis abstracta]] · [[Expresiones regulares]] · [[Máquina de estados en software]]
