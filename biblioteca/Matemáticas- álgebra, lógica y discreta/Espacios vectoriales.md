---
type: concepto
status: activo
id: espacios-vectoriales
titulo: "Espacios vectoriales"
ingles: "Vector spaces"
tipo: concepto
area: "Matemáticas: álgebra, lógica y discreta"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- álgebra, lógica y discreta|Mapa - Matemáticas: álgebra, lógica y discreta]]"
autores: ["Hermann Grassmann", "Giuseppe Peano", "Stefan Banach", "Paul Halmos"]
obras: ["Théorie des opérations linéaires (1932)", "Finite-Dimensional Vector Spaces (1942)"]
relacionados: ["matrices-y-determinantes", "valores-y-vectores-propios", "anillos-y-cuerpos", "regresion-lineal", "generacion-aumentada-por-recuperacion-rag"]
sinonimos: ["algebra lineal", "vectores", "independencia lineal", "base y dimension"]
fuentes: []
tags: [biblioteca, matematicas-algebra-logica-y-discreta]
---
# Espacios vectoriales

## En una frase
Conjunto de objetos llamados vectores que admiten sumarse entre sí y multiplicarse por escalares cumpliendo reglas lineales consistentes.

## Explicación
Un espacio vectorial es el escenario central del álgebra lineal: un conjunto cuyos elementos, llamados vectores, pueden sumarse entre sí y escalarse multiplicándolos por números de un cuerpo (habitualmente reales o complejos), respetando ocho propiedades de conmutatividad, asociatividad y distributividad. Un vector no es solo una flecha geométrica; también puede ser una lista ordenada de precios, una cartera de activos, una serie temporal o una función continua. Un grupo de vectores es linealmente independiente cuando ninguno de ellos puede obtenerse como combinación lineal de los demás (c_1*v_1 + ... + c_k*v_k). Un conjunto linealmente independiente capaz de generar cualquier vector del espacio se denomina base, y la cantidad exacta de vectores que contiene esa base define la dimensión del espacio, medida intrínseca de sus grados reales de libertad.

## Ejemplo
En R^2, los vectores e_1 = (1, 0) y e_2 = (0, 1) forman una base de dimensión 2: el vector (7, -3) se expresa únicamente como 7*e_1 - 3*e_2. En cambio, u = (2, 4) y w = (1, 2) son dependientes porque u = 2*w.

## Para su negocio
En ciencia de datos e inteligencia artificial, clientes, productos y textos se representan como vectores numéricos (embeddings) para medir similitud en buscadores semánticos y sistemas RAG. En finanzas y econometría, la independencia lineal evita variables redundantes (multicolinealidad) en modelos predictivos.

## Referencias
- Autor: Hermann Grassmann
- Autor: Giuseppe Peano
- Autor: Stefan Banach
- Autor: Paul Halmos
- Obra: Théorie des opérations linéaires (1932)
- Obra: Finite-Dimensional Vector Spaces (1942)

## Relacionados
[[Matrices y determinantes]] · [[Valores y vectores propios]] · [[Anillos y cuerpos]] · [[Regresión lineal]] · [[Generación aumentada por recuperación (RAG)]]
