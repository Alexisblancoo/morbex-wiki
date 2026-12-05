---
type: concepto
status: activo
id: matrices-y-determinantes
titulo: "Matrices y determinantes"
ingles: "Matrices and determinants"
tipo: concepto
area: "Matemáticas: álgebra, lógica y discreta"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- álgebra, lógica y discreta|Mapa - Matemáticas: álgebra, lógica y discreta]]"
autores: ["Gottfried Wilhelm Leibniz", "Augustin-Louis Cauchy", "James Joseph Sylvester", "Arthur Cayley"]
obras: ["A Memoir on the Theory of Matrices (1858)"]
relacionados: ["espacios-vectoriales", "valores-y-vectores-propios", "descomposicion-en-valores-singulares-svd", "regresion-lineal", "diversificacion"]
sinonimos: ["matriz", "determinante", "multiplicacion de matrices", "matriz inversa"]
fuentes: []
tags: [biblioteca, matematicas-algebra-logica-y-discreta]
---
# Matrices y determinantes

## En una frase
Arreglos rectangulares de números que representan sistemas y transformaciones lineales, cuyo determinante mide invertibilidad y cambio de escala en matrices cuadradas.

## Explicación
Una matriz de orden m x n es una tabla rectangular de números dispuestos en m filas y n columnas que codifica de forma compacta sistemas de ecuaciones lineales (A*x = b), redes de relaciones o transformaciones geométricas entre espacios vectoriales. Dos matrices se multiplican combinando cada fila de la primera con cada columna de la segunda; a diferencia de los números ordinarios, el producto matricial no suele ser conmutativo (A*B != B*A). Cuando una matriz A es cuadrada (n x n), se le asocia un número único llamado determinante, escrito det(A). Geométricamente, su valor absoluto indica cuánto estira o encoge la matriz las áreas o volúmenes, y su signo revela si cambia la orientación. Algebraicamente, A posee matriz inversa A^-1 y el sistema A*x = b tiene solución única si y solo si det(A) != 0.

## Ejemplo
Supongamos una tienda en Santa Cruz con dos sucursales cuyas ventas de dos ítems forman A = [[10, 20], [5, 15]], con precios unitarios p = [30, 10] dólares. El ingreso por sucursal es A*p = [10*30 + 20*10, 5*30 + 15*10] = [500, 300] dólares, y det(A) = 10*15 - 20*5 = 50.

## Para su negocio
Permite calcular costos de producción multipropósito, matrices de covarianza de riesgo en carteras financieras, modelos insumo-producto de cadenas de suministro y los pesos internos de redes neuronales. Consolidar operaciones en matrices reduce errores manuales en hojas de cálculo complejas.

## Referencias
- Autor: Gottfried Wilhelm Leibniz
- Autor: Augustin-Louis Cauchy
- Autor: James Joseph Sylvester
- Autor: Arthur Cayley
- Obra: A Memoir on the Theory of Matrices (1858)

## Relacionados
[[Espacios vectoriales]] · [[Valores y vectores propios]] · [[Descomposición en valores singulares (SVD)]] · [[Regresión lineal]] · [[Diversificación]]
