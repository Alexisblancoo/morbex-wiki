---
type: concepto
status: activo
id: programacion-dinamica
titulo: "Programación dinámica"
ingles: "Dynamic programming"
tipo: concepto
area: "Arquitectura de software"
nivel: avanzado
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Richard Bellman"]
obras: ["Dynamic Programming (1957)"]
relacionados: ["algoritmos-de-busqueda-y-ordenamiento", "notacion-o-grande", "estructuras-de-datos"]
sinonimos: ["dp", "memoizacion", "programacion dinamica"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Programación dinámica

## En una frase
Técnica que guarda resultados parciales para no repetir cálculos en problemas con partes recurrentes.

## Explicación
La programación dinámica es una técnica para resolver problemas que se descomponen en partes repetidas. En lugar de recalcular cada parte, se guarda el resultado de cada subproblema y se reutiliza. Funciona cuando el problema tiene subestructura óptima, es decir, cuando la mejor solución total se arma con las mejores soluciones de sus partes, y cuando esas partes se repiten. Se aplica en planificación de rutas, comparación de textos, asignación de recursos y cálculo de secuencias. Su costo es la memoria adicional y el diseño cuidadoso del orden de cálculo. El nombre no se refiere a escribir programas dinámicos, sino a una manera de organizar el cálculo por etapas. Fue formulada a mediados del siglo veinte en el contexto de la investigación de operaciones y luego se volvió un tema estándar de los algoritmos.

## Ejemplo
Un importador compara dos listas ordenadas de productos para detectar cambios en la secuencia. Si usa una variante de programación dinámica para calcular la subsecuencia común más larga, guarda resultados parciales y evita recalcularlos. La tabla de resultados permite reconstruir qué productos aparecen en ambas listas y cuáles cambiaron de posición.

## Para su negocio
Sugiere una pregunta al revisar procesos repetitivos: qué cálculos se hacen una y otra vez sin necesidad. Identificar esas repeticiones ayuda a entender por qué ciertas tareas se vuelven pesadas y qué tipo de rediseño las aliviana.

## Referencias
- Autor: Richard Bellman
- Obra: Dynamic Programming (1957)

## Relacionados
[[Algoritmos de búsqueda y ordenamiento]] · [[Notación O grande]] · [[Estructuras de datos]]
