---
type: concepto
status: activo
id: teorema-fundamental-de-la-aritmetica
titulo: "Teorema fundamental de la aritmética"
ingles: "Fundamental theorem of arithmetic"
tipo: teoria
area: "Matemáticas: álgebra, lógica y discreta"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- álgebra, lógica y discreta|Mapa - Matemáticas: álgebra, lógica y discreta]]"
autores: ["Euclides", "Carl Friedrich Gauss"]
obras: ["Disquisitiones Arithmeticae (1801)"]
relacionados: ["numeros-primos", "induccion-matematica", "anillos-y-cuerpos", "criptografia-de-clave-publica", "teoremas-de-incompletitud-de-godel"]
sinonimos: ["factorizacion prima", "descomposicion en factores primos", "factorizacion unica"]
fuentes: []
tags: [biblioteca, matematicas-algebra-logica-y-discreta]
---
# Teorema fundamental de la aritmética

## En una frase
Todo número entero mayor que uno se expresa de manera única como producto de números primos, salvo el orden de los factores.

## Explicación
El teorema fundamental de la aritmética afirma que cualquier entero mayor que 1 o bien es un número primo, o bien puede descomponerse como un producto de potencias de primos p_1^a_1 * p_2^a_2 * ... * p_k^a_k, y que esa combinación de primos y exponentes es única si se ordenan los factores de menor a mayor. Esta propiedad convierte a los primos en el equivalente aritmético de los átomos químicos: cada entero posee una huella digital multiplicativa irrepetible. La demostración consta de dos partes: la existencia se prueba por inducción al dividir sucesivamente el número, y la unicidad se apoya en el lema de Euclides, según el cual si un primo divide al producto a * b, forzosamente divide a a o divide a b. Carl Friedrich Gauss formuló y demostró rigurosamente ambas partes en 1801.

## Ejemplo
Las factorizaciones primas únicas de 360 y 150 son 360 = 2^3 * 3^2 * 5 y 150 = 2 * 3 * 5^2. Con los menores exponentes comunes se obtiene el máximo común divisor: 2 * 3 * 5 = 30; con los mayores, el mínimo común múltiplo: 2^3 * 3^2 * 5^2 = 1.800.

## Para su negocio
En criptografía asimétrica, multiplicar dos primos enormes es casi instantáneo, pero recuperar esa factorización única exige recursos computacionales prohibitivos, lo que protege pagos y certificados digitales. En operaciones e ingeniería, permite sincronizar ciclos de reposición o mantenimiento mediante múltiplos comunes exactos.

## Referencias
- Autor: Euclides
- Autor: Carl Friedrich Gauss
- Obra: Disquisitiones Arithmeticae (1801)

## Relacionados
[[Números primos]] · [[Inducción matemática]] · [[Anillos y cuerpos]] · [[Criptografía de clave pública]] · [[Teoremas de incompletitud de Gödel]]
