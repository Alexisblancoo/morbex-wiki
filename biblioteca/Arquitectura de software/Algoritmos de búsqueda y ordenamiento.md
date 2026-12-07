---
type: concepto
status: activo
id: algoritmos-de-busqueda-y-ordenamiento
titulo: "Algoritmos de búsqueda y ordenamiento"
ingles: "Search and sorting algorithms"
tipo: concepto
area: "Arquitectura de software"
nivel: básico
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["John von Neumann", "Tony Hoare", "Donald Knuth"]
obras: ["The Art of Computer Programming, Volume 3: Sorting and Searching (1973)"]
relacionados: ["notacion-o-grande", "estructuras-de-datos", "programacion-dinamica"]
sinonimos: ["busqueda binaria", "ordenamiento", "algoritmos de ordenacion", "sort"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Algoritmos de búsqueda y ordenamiento

## En una frase
Conjunto de métodos para encontrar un elemento en una colección y para acomodarla según un criterio.

## Explicación
Buscar y ordenar son dos operaciones básicas sobre colecciones de datos. La búsqueda puede revisar elemento por elemento, lo que funciona con poco volumen, o aprovechar un orden previo para descartar mitades sucesivas, lo que reduce mucho el trabajo. El ordenamiento acomoda los elementos según un criterio; existen métodos simples, adecuados para listas pequeñas, y métodos por división que logran mejor comportamiento en volúmenes grandes. La teoría compara estos métodos con notación asintótica y también considera memoria, estabilidad y comportamiento en casos desfavorables. En la práctica, casi ningún equipo escribe estos algoritmos: los usa desde una biblioteca estándar. Aun así, entenderlos ayuda a elegir el criterio de orden, a interpretar demoras y a saber cuándo mantener los datos ordenados resulta mejor que ordenarlos en cada consulta.

## Ejemplo
Una tienda en Los Pozos atiende consultas de precio por código. Si el listado está ordenado por código, el sistema descarta la mitad en cada paso y llega al producto en pocos intentos. Si el listado está desordenado, revisa fila por fila. Con 200 productos la diferencia es mínima; con 20.000 se vuelve evidente en cada atención.

## Para su negocio
Ayuda a entender por qué mantener un catálogo ordenado y con criterios claros ahorra tiempo en mostrador. También explica por qué dos sistemas con la misma información pueden responder a velocidades muy distintas según cómo la recorren.

## Referencias
- Autor: John von Neumann
- Autor: Tony Hoare
- Autor: Donald Knuth
- Obra: The Art of Computer Programming, Volume 3: Sorting and Searching (1973)

## Relacionados
[[Notación O grande]] · [[Estructuras de datos]] · [[Programación dinámica]]
