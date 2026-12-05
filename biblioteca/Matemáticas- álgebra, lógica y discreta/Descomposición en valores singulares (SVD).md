---
type: concepto
status: activo
id: descomposicion-en-valores-singulares-svd
titulo: "Descomposición en valores singulares (SVD)"
ingles: "Singular value decomposition (SVD)"
tipo: concepto
area: "Matemáticas: álgebra, lógica y discreta"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- álgebra, lógica y discreta|Mapa - Matemáticas: álgebra, lógica y discreta]]"
autores: ["Eugenio Beltrami", "Camille Jordan", "Carl Eckart", "Gale Young", "Gene H. Golub"]
obras: ["The approximation of one matrix by another of lower rank (1936)", "Matrix Computations (1983)"]
relacionados: ["matrices-y-determinantes", "valores-y-vectores-propios", "espacios-vectoriales", "regresion-lineal", "modelos-de-lenguaje-llm-y-alucinaciones"]
sinonimos: ["svd", "valores singulares", "descomposicion matricial", "aproximacion de bajo rango"]
fuentes: []
tags: [biblioteca, matematicas-algebra-logica-y-discreta]
---
# Descomposición en valores singulares (SVD)

## En una frase
Factorización universal que expresa cualquier matriz rectangular como rotación, estiramiento por valores no negativos y segunda rotación, revelando su información esencial.

## Explicación
Mientras los valores propios solo existen para matrices cuadradas y a veces no forman una base completa, la descomposición en valores singulares (SVD) funciona para cualquier matriz real o compleja A de tamaño m × n. La SVD factoriza A = UΣV*, donde U y V son ortogonales si A es real y unitarias si es compleja; Σ es diagonal rectangular y sus entradas no negativas σ₁ ≥ σ₂ ≥ … ≥ 0 son los valores singulares. La cantidad de valores singulares positivos coincide con el rango de A. Por el teorema de Eckart–Young (1936), conservar los k mayores valores singulares y anular los restantes produce una aproximación de rango k óptima en norma espectral y en norma de Frobenius.

## Ejemplo
Una imagen en escala de grises de 1.000 x 1.000 píxeles es una matriz de 1.000.000 de números. Si mediante SVD se retienen solo los k = 50 mayores valores singulares con sus vectores en U y V, basta almacenar 50 * (1.000 + 1.000 + 1) = 100.050 números (cerca del 10 %), preservando casi toda la nitidez visual.

## Para su negocio
Impulsa los motores de recomendación en comercio electrónico (descubriendo afinidades latentes entre clientes y catálogos), la compresión de datos, el ajuste numérico estable de regresiones por mínimos cuadrados y las técnicas LoRA usadas para adaptar modelos de lenguaje con bajo costo computacional.

## Referencias
- Autor: Eugenio Beltrami
- Autor: Camille Jordan
- Autor: Carl Eckart
- Autor: Gale Young
- Autor: Gene H. Golub
- Obra: The approximation of one matrix by another of lower rank (1936)
- Obra: Matrix Computations (1983)

## Relacionados
[[Matrices y determinantes]] · [[Valores y vectores propios]] · [[Espacios vectoriales]] · [[Regresión lineal]] · [[Modelos de lenguaje (LLM) y alucinaciones]]
