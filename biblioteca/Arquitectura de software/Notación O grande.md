---
type: concepto
status: activo
id: notacion-o-grande
titulo: "Notación O grande"
ingles: "Big O notation"
tipo: concepto
area: "Arquitectura de software"
nivel: intermedio
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Paul Bachmann"]
obras: ["Die analytische Zahlentheorie (1894)"]
relacionados: ["estructuras-de-datos", "algoritmos-de-busqueda-y-ordenamiento", "programacion-dinamica"]
sinonimos: ["big o", "o grande", "complejidad algoritmica", "notacion asintotica"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Notación O grande

## En una frase
Forma de describir cómo crece el costo de un algoritmo cuando aumenta el tamaño de los datos.

## Explicación
La notación O grande describe cómo crece el tiempo o el espacio que consume un algoritmo cuando aumenta el tamaño de la entrada. No mide segundos ni equipos: compara ritmos. Un algoritmo O(1) tarda lo mismo sin importar el volumen; uno O(n) crece en proporción directa; uno O(n log n) crece algo más rápido; uno O(n²) se vuelve inviable con datos grandes. La notación ignora constantes y detalles menores para concentrarse en la tendencia, lo que permite comparar alternativas antes de programarlas. Nació en la teoría de números a fines del siglo diecinueve y se adoptó en el análisis de algoritmos a mediados del veinte. Su lectura correcta exige recordar que es una cota asintótica: un algoritmo con peor O puede ser más rápido en entradas pequeñas. Por eso se combina con mediciones reales.

## Ejemplo
Supongamos que una tienda busca un cliente entre 100 registros. Una búsqueda lineal revisa uno por uno; con 100.000 registros el tiempo crece en la misma proporción. Una búsqueda sobre datos ordenados reduce el trabajo a la mitad en cada paso. La diferencia no se nota con pocos clientes, pero sí cuando el padrón crece cada temporada.

## Para su negocio
Ayuda a interpretar por qué un sistema que funcionaba bien con poco volumen se vuelve lento al crecer. También permite comparar propuestas técnicas preguntando cómo se comportan cuando los datos se multiplican, en lugar de mirar solo una demostración pequeña.

## Referencias
- Autor: Paul Bachmann
- Obra: Die analytische Zahlentheorie (1894)

## Relacionados
[[Estructuras de datos]] · [[Algoritmos de búsqueda y ordenamiento]] · [[Programación dinámica]]
