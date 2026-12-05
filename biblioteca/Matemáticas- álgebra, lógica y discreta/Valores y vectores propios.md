---
type: concepto
status: activo
id: valores-y-vectores-propios
titulo: "Valores y vectores propios"
ingles: "Eigenvalues and eigenvectors"
tipo: concepto
area: "Matemáticas: álgebra, lógica y discreta"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- álgebra, lógica y discreta|Mapa - Matemáticas: álgebra, lógica y discreta]]"
autores: ["Augustin-Louis Cauchy", "Camille Jordan", "David Hilbert", "James H. Wilkinson"]
obras: ["Grundzüge einer allgemeinen Theorie der linearen Integralgleichungen (1912)", "The Algebraic Eigenvalue Problem (1965)"]
relacionados: ["matrices-y-determinantes", "espacios-vectoriales", "descomposicion-en-valores-singulares-svd", "frontera-eficiente"]
sinonimos: ["autovalores y autovectores", "eigenvalores", "eigenvectores", "ecuacion caracteristica"]
fuentes: []
tags: [biblioteca, matematicas-algebra-logica-y-discreta]
---
# Valores y vectores propios

## En una frase
Direcciones privilegiadas que una transformación lineal cuadrada no desvía, junto con los factores numéricos en que las estira o encoge.

## Explicación
Cuando una matriz cuadrada A multiplica a un vector común, por lo general cambia tanto su longitud como su dirección. Sin embargo, ciertos vectores no nulos v conservan exactamente su línea de acción y solo se reescalan por un factor numérico λ, cumpliendo la ecuación A*v = λ*v. A v se lo denomina vector propio (o autovector) y a λ, su valor propio (o autovalor). Los valores propios se hallan resolviendo la ecuación característica det(A - λ*I) = 0, donde I es la matriz identidad. Su suma siempre coincide con la traza de la matriz (la suma de su diagonal principal) y su producto coincide con el determinante det(A). Si una matriz admite una base completa de vectores propios, sus potencias sucesivas A^k se calculan elevando únicamente cada λ a λ^k, lo que simplifica el análisis de sistemas dinámicos.

## Ejemplo
Para A = [[2, 1], [1, 2]] y v_1 = [1, 1], resulta A*v_1 = [3, 3] = 3*v_1 (valor propio λ_1 = 3). Con v_2 = [1, -1], resulta A*v_2 = [1, -1] = 1*v_2 (λ_2 = 1). Su suma 3 + 1 = 4 iguala la traza y 3 * 1 = 3 el determinante.

## Para su negocio
Se emplea en el análisis de componentes principales (PCA) para resumir decenas de variables financieras o comerciales en pocos factores clave, en cadenas de Markov para hallar cuotas de mercado de equilibrio, en el algoritmo PageRank y en el cálculo de vibraciones estructurales.

## Referencias
- Autor: Augustin-Louis Cauchy
- Autor: Camille Jordan
- Autor: David Hilbert
- Autor: James H. Wilkinson
- Obra: Grundzüge einer allgemeinen Theorie der linearen Integralgleichungen (1912)
- Obra: The Algebraic Eigenvalue Problem (1965)

## Relacionados
[[Matrices y determinantes]] · [[Espacios vectoriales]] · [[Descomposición en valores singulares (SVD)]] · [[Frontera eficiente]]
