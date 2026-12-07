---
type: concepto
status: activo
id: jerarquia-de-chomsky
titulo: "Jerarquía de Chomsky"
ingles: "Chomsky hierarchy"
tipo: teoria
area: "Arquitectura de software"
nivel: intermedio
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Noam Chomsky"]
obras: ["Three Models for the Description of Language (1956)", "On Certain Formal Properties of Grammars (1959)"]
relacionados: ["automata-finito", "expresiones-regulares", "noam-chomsky", "analisis-lexico-y-analisis-sintactico"]
sinonimos: ["jerarquia de chomsky", "tipos de lenguajes formales", "clasificacion de chomsky"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Jerarquía de Chomsky

## En una frase
Clasificación de los lenguajes formales en cuatro niveles según la complejidad de las reglas que pueden describir.

## Explicación
La jerarquía de Chomsky es una clasificación de los lenguajes formales en cuatro niveles, del más general al más restrictivo: recursivamente enumerable, sensible al contexto, libre de contexto y regular. Cada nivel se asocia a un tipo de máquina capaz de reconocerlo y a un tipo de gramática capaz de generarlo. Los lenguajes regulares se reconocen con autómatas finitos; los libres de contexto, con autómatas de pila; los sensibles al contexto, con autómatas linealmente acotados; los recursivamente enumerables, con máquinas de Turing. La clasificación de cuatro niveles se formalizó en un artículo de 1959, a partir de un trabajo previo de 1956, y ordenó un campo que antes mezclaba intuiciones. Su utilidad práctica es doble: indica qué herramienta basta para una tarea y muestra cuándo una tarea excede lo que esa herramienta puede hacer. Los analizadores sintácticos de lenguajes de programación suelen ubicarse en el nivel libre de contexto.

## Ejemplo
Supongamos que un importador quiere validar códigos de producto con letras y números en un orden fijo. Basta un lenguaje regular. Si además necesita verificar paréntesis equilibrados en una plantilla, hace falta un lenguaje libre de contexto. La jerarquía dice qué tipo de herramienta corresponde a cada exigencia, antes de escribir una sola línea de código.

## Para su negocio
Ayuda a calibrar expectativas: hay reglas que se resuelven con validaciones simples y otras que exigen motores más complejos. Saber en qué nivel está un problema evita pedir a una herramienta sencilla algo que no puede hacer.

## Referencias
- Autor: Noam Chomsky
- Obra: Three Models for the Description of Language (1956)
- Obra: On Certain Formal Properties of Grammars (1959)

## Relacionados
[[Autómata finito]] · [[Expresiones regulares]] · [[Noam Chomsky]] · [[Análisis léxico y análisis sintáctico]]
