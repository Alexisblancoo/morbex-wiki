---
type: concepto
status: activo
id: expresiones-regulares
titulo: "Expresiones regulares"
ingles: "Regular expressions"
tipo: concepto
area: "Arquitectura de software"
nivel: básico
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Stephen Cole Kleene"]
obras: ["Representation of Events in Nerve Nets and Finite Automata (1956)"]
relacionados: ["automata-finito", "analisis-lexico-y-analisis-sintactico", "jerarquia-de-chomsky", "maquina-de-estados-en-software"]
sinonimos: ["regex", "regexp", "patron de texto", "expresion regular"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Expresiones regulares

## En una frase
Notación breve para describir patrones de texto, equivalente en alcance a un autómata finito.

## Explicación
Una expresión regular es una notación compacta para describir patrones de texto. Con pocos símbolos se indica qué secuencias se aceptan: un código que empieza con dos letras, un monto con separador de miles, un correo con arroba. En teoría formal equivalen a un autómata finito y describen lenguajes regulares, aunque muchas implementaciones modernas añaden extensiones que superan ese límite. Su fuerza está en la búsqueda y la validación rápida; su debilidad, en que las expresiones regulares puras no pueden recordar estructuras anidadas ni contar profundidades arbitrarias. También exige cuidado: un patrón mal escrito puede aceptar de más, rechazar de menos o consumir tiempo excesivo. La notación fue formalizada en los años cincuenta y llegó a las herramientas cotidianas de edición y programación. Hoy aparece en filtros, formularios, registros de actividad y reglas de limpieza de datos.

## Ejemplo
Un bot debe reconocer montos escritos como «1.000 dólares» o «USD 1.000». Una expresión regular captura ambas formas y extrae el número y la moneda. Si el texto dijera «mil dólares con cincuenta», el patrón no lo reconocería, y el sistema necesitaría otro mecanismo además del patrón.

## Para su negocio
Sirve para entender el alcance y los límites de los filtros automáticos que clasifican mensajes o validan datos. Un patrón bien definido ahorra trabajo manual; uno mal definido deja pasar errores o bloquea casos legítimos sin que nadie lo note.

## Referencias
- Autor: Stephen Cole Kleene
- Obra: Representation of Events in Nerve Nets and Finite Automata (1956)

## Relacionados
[[Autómata finito]] · [[Análisis léxico y análisis sintáctico]] · [[Jerarquía de Chomsky]] · [[Máquina de estados en software]]
