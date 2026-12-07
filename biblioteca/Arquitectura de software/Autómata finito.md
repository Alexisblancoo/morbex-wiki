---
type: concepto
status: activo
id: automata-finito
titulo: "Autómata finito"
ingles: "Finite automaton"
tipo: concepto
area: "Arquitectura de software"
nivel: básico
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Stephen Cole Kleene", "Michael Rabin", "Dana Scott", "John Hopcroft", "Jeffrey Ullman"]
obras: ["Introduction to Automata Theory, Languages, and Computation (1979)"]
relacionados: ["maquina-de-estados-en-software", "expresiones-regulares", "jerarquia-de-chomsky", "analisis-lexico-y-analisis-sintactico"]
sinonimos: ["automata", "maquina de estados finita", "dfa", "nfa"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Autómata finito

## En una frase
Modelo de máquina con estados limitados que cambia según los símbolos recibidos y decide si acepta una secuencia.

## Explicación
Un autómata finito es un modelo abstracto de máquina con un número limitado de estados. Recibe símbolos de entrada uno por uno y, según el estado en que se encuentra y el símbolo recibido, pasa a otro estado. Al terminar la entrada, la aceptación o el rechazo depende del estado alcanzado. Existen versiones deterministas, donde cada combinación lleva a un único estado, y no deterministas, donde hay varias alternativas posibles. Su atractivo es que consume muy pocos recursos y su comportamiento es fácil de auditar. Se usa en validadores de formatos, en el análisis léxico de los compiladores, en protocolos de comunicación y en cualquier sistema que deba reaccionar a una secuencia de eventos. Su límite es la memoria: no puede contar sin fin ni recordar estructuras anidadas de profundidad arbitraria.

## Ejemplo
Una tienda en Los Pozos valida números de pedido con seis dígitos. Un autómata recorre el texto: mientras llegan dígitos avanza; si aparece una letra o se supera el largo, cae en un estado de rechazo. No necesita recordar el pedido completo, solo en qué punto del formato se encuentra.

## Para su negocio
Explica por qué algunas validaciones son instantáneas y confiables: el sistema solo necesita saber en qué paso está, no guardar todo el historial. También aclara por qué ciertas reglas simples no pueden detectar errores más profundos.

## Referencias
- Autor: Stephen Cole Kleene
- Autor: Michael Rabin
- Autor: Dana Scott
- Autor: John Hopcroft
- Autor: Jeffrey Ullman
- Obra: Introduction to Automata Theory, Languages, and Computation (1979)

## Relacionados
[[Máquina de estados en software]] · [[Expresiones regulares]] · [[Jerarquía de Chomsky]] · [[Análisis léxico y análisis sintáctico]]
