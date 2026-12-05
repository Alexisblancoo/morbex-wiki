---
type: concepto
status: activo
id: induccion-matematica
titulo: "Inducción matemática"
ingles: "Mathematical induction"
tipo: concepto
area: "Matemáticas: álgebra, lógica y discreta"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- álgebra, lógica y discreta|Mapa - Matemáticas: álgebra, lógica y discreta]]"
autores: ["Francesco Maurolico", "Blaise Pascal", "Augustus De Morgan", "Richard Dedekind", "Giuseppe Peano"]
obras: ["Arithmeticorum libri duo (1575)", "Arithmetices principia, nova methodo exposita (1889)"]
relacionados: ["logica-proposicional-y-de-predicados", "teorema-fundamental-de-la-aritmetica", "interes-simple-y-compuesto", "pensamiento-de-primeros-principios"]
sinonimos: ["principio de induccion", "paso inductivo", "caso base", "induccion fuerte"]
fuentes: []
tags: [biblioteca, matematicas-algebra-logica-y-discreta]
---
# Inducción matemática

## En una frase
Método deductivo riguroso para demostrar que una propiedad vale en infinitos casos enteros mediante un caso base y un paso inductivo.

## Explicación
A pesar de su nombre, la inducción matemática no es una generalización empírica aproximada a partir de ejemplos, sino una demostración deductiva exacta para enunciados que dependen de un número natural n. Funciona como una fila infinita de fichas de dominó mediante dos verificaciones: primero, el caso base comprueba directamente que la afirmación es verdadera para el valor inicial (como n = 1); segundo, el paso inductivo demuestra que, suponiendo cierta la afirmación para un entero cualquiera k (hipótesis inductiva), necesariamente también es cierta para el siguiente entero k + 1. Al cumplirse ambas condiciones, la verdad se propaga sin excepción a todos los enteros desde el valor inicial en adelante. Su variante llamada inducción fuerte asume que la propiedad se cumple para todos los valores desde el inicio hasta k para deducir el caso k + 1.

## Ejemplo
Para probar que los primeros n impares suman 1 + 3 + ... + (2n - 1) = n^2: en n = 1 se cumple 1 = 1^2. Si vale para k, al sumar el siguiente impar 2k + 1 resulta k^2 + 2k + 1 = (k + 1)^2. Por ejemplo, para n = 5 suman 25.

## Para su negocio
En ingeniería de software garantiza la exactitud de algoritmos recursivos y ciclos de cálculo; en finanzas explica fórmulas de interés compuesto, rentas y tablas de amortización periodo tras periodo. Entrena el hábito de no confundir unos pocos casos favorables con una regla universal.

## Referencias
- Autor: Francesco Maurolico
- Autor: Blaise Pascal
- Autor: Augustus De Morgan
- Autor: Richard Dedekind
- Autor: Giuseppe Peano
- Obra: Arithmeticorum libri duo (1575)
- Obra: Arithmetices principia, nova methodo exposita (1889)

## Relacionados
[[Lógica proposicional y de predicados]] · [[Teorema fundamental de la aritmética]] · [[Interés simple y compuesto]] · [[Pensamiento de primeros principios]]
