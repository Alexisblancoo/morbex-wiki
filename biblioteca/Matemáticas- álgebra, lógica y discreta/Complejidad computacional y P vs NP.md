---
type: concepto
status: activo
id: complejidad-computacional-y-p-vs-np
titulo: "Complejidad computacional y P vs NP"
ingles: "Computational complexity and P vs NP"
tipo: teoria
area: "Matemáticas: álgebra, lógica y discreta"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- álgebra, lógica y discreta|Mapa - Matemáticas: álgebra, lógica y discreta]]"
autores: ["Juris Hartmanis", "Richard E. Stearns", "Stephen A. Cook", "Leonid Levin", "Richard M. Karp"]
obras: ["On the Computational Complexity of Algorithms (1965)", "The Complexity of Theorem-Proving Procedures (1971)", "Computers and Intractability: A Guide to the Theory of NP-Completeness (1979)"]
relacionados: ["maquina-de-turing-y-computabilidad", "teoria-de-grafos", "combinatoria", "criptografia-de-clave-publica", "problemas-del-milenio"]
sinonimos: ["p vs np", "complejidad algoritmica", "notacion big o", "np completo"]
fuentes: []
tags: [biblioteca, matematicas-algebra-logica-y-discreta]
---
# Complejidad computacional y P vs NP

## En una frase
Clasificación de problemas según el tiempo o memoria que exigen sus algoritmos y la gran pregunta abierta sobre resolver frente a verificar soluciones.

## Explicación
Mientras la computabilidad pregunta si un problema puede resolverse con algún algoritmo, la complejidad computacional mide cuántos pasos de tiempo o cuánta memoria demanda a medida que crece el tamaño de los datos n, usando la notación asintótica O(...). La clase P agrupa los problemas de decisión resolubles en tiempo polinómico (como O(n^2)), considerados tratables en la práctica. La clase NP reúne aquellos en los que, si alguien entrega una solución candidata, resulta rápido verificar en tiempo polinómico si es correcta, aunque hallarla desde cero pueda requerir una búsqueda exponencial como O(2^n). Dentro de NP, los problemas NP-completos —como el viajante de comercio en su versión de decisión o la satisfacibilidad booleana— son los más difíciles: un algoritmo rápido para uno solo resolvería rápidamente todos los demás. Saber si P = NP o P != NP es uno de los problemas del milenio y sigue sin resolverse.

## Ejemplo
Compare el crecimiento para n = 30 elementos en una computadora que ejecuta 1.000.000 de operaciones por segundo. Un algoritmo polinómico de n^2 pasos realiza 30^2 = 900 operaciones (menos de un milisegundo). Uno exponencial de 2^n pasos requiere 2^30 = 1.073.741.824 operaciones (más de 1.073 segundos), y con n = 60 tardaría más de 36.000 años.

## Para su negocio
En logística, producción y carga de contenedores, problemas como el ruteo con múltiples paradas o el acomodo óptimo de cajas son NP-difíciles: explica por qué el software empresarial emplea heurísticas y aproximaciones rápidas en vez de buscar la perfección exacta cuando la escala crece.

## Referencias
- Autor: Juris Hartmanis
- Autor: Richard E. Stearns
- Autor: Stephen A. Cook
- Autor: Leonid Levin
- Autor: Richard M. Karp
- Obra: On the Computational Complexity of Algorithms (1965)
- Obra: The Complexity of Theorem-Proving Procedures (1971)
- Obra: Computers and Intractability: A Guide to the Theory of NP-Completeness (1979)

## Relacionados
[[Máquina de Turing y computabilidad]] · [[Teoría de grafos]] · [[Combinatoria]] · [[Criptografía de clave pública]] · [[Problemas del milenio]]
