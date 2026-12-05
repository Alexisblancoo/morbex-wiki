---
type: concepto
status: activo
id: maquina-de-turing-y-computabilidad
titulo: "Máquina de Turing y computabilidad"
ingles: "Turing machine and computability"
tipo: teoria
area: "Matemáticas: álgebra, lógica y discreta"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- álgebra, lógica y discreta|Mapa - Matemáticas: álgebra, lógica y discreta]]"
autores: ["Alan Turing", "Alonzo Church", "Kurt Gödel", "Stephen Cole Kleene"]
obras: ["On Computable Numbers, with an Application to the Entscheidungsproblem (1936)", "An Unsolvable Problem of Elementary Number Theory (1936)"]
relacionados: ["teoremas-de-incompletitud-de-godel", "complejidad-computacional-y-p-vs-np", "logica-proposicional-y-de-predicados", "modelos-de-lenguaje-llm-y-alucinaciones"]
sinonimos: ["maquina de turing", "problema de la parada", "tesis de church turing", "teoria de la computabilidad"]
fuentes: []
tags: [biblioteca, matematicas-algebra-logica-y-discreta]
---
# Máquina de Turing y computabilidad

## En una frase
Modelo matemático de una computadora general que define con exactitud qué problemas admiten solución algorítmica y cuáles son intrínsecamente indecidibles.

## Explicación
En 1936, antes de que existieran las computadoras electrónicas, Alan Turing formalizó qué significa calcular mediante un procedimiento mecánico paso a paso. Una máquina de Turing consta de una cinta ilimitada dividida en celdas con símbolos, un cabezal que lee y escribe una celda a la vez moviéndose a izquierda o derecha, y una tabla finita de estados e instrucciones. Turing demostró que existe una máquina de Turing universal capaz de simular cualquier otra máquina si recibe su descripción como datos en la cinta: esa idea de tratar programas como datos es la base de todo computador moderno. Según la tesis de Church-Turing, todo lo calculable por un algoritmo efectivo puede calcularlo una máquina de Turing. Sin embargo, Turing probó que existen problemas no computables, como el problema de la parada: ningún algoritmo general puede decidir siempre si cualquier programa arbitrario terminará o ciclará eternamente.

## Ejemplo
Considere una cinta con la cadena binaria 101 y un cabezal al inicio en estado q_0 con la regla: si lee 0 escribe 1 y avanza a la derecha; si lee 1 escribe 0 y avanza a la derecha; si lee espacio vacío se detiene. En tres pasos transforma 101 en su complemento 010 y para en la cuarta celda.

## Para su negocio
Define la arquitectura de procesadores, lenguajes de programación y hojas de cálculo modernas. En ingeniería de sistemas explica por qué ningún detector universal de fallos, virus o bucles infinitos puede ser infalible para cualquier código arbitrario, haciendo indispensables las pruebas acotadas y el monitoreo.

## Referencias
- Autor: Alan Turing
- Autor: Alonzo Church
- Autor: Kurt Gödel
- Autor: Stephen Cole Kleene
- Obra: On Computable Numbers, with an Application to the Entscheidungsproblem (1936)
- Obra: An Unsolvable Problem of Elementary Number Theory (1936)

## Relacionados
[[Teoremas de incompletitud de Gödel]] · [[Complejidad computacional y P vs NP]] · [[Lógica proposicional y de predicados]] · [[Modelos de lenguaje (LLM) y alucinaciones]]
