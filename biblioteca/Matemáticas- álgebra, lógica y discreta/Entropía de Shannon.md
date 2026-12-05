---
type: concepto
status: activo
id: entropia-de-shannon
titulo: "Entropía de Shannon"
ingles: "Shannon entropy"
tipo: concepto
area: "Matemáticas: álgebra, lógica y discreta"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- álgebra, lógica y discreta|Mapa - Matemáticas: álgebra, lógica y discreta]]"
autores: ["Claude E. Shannon"]
obras: ["A Mathematical Theory of Communication (1948)"]
relacionados: ["escala-logaritmica", "pensamiento-probabilistico", "arbol-de-decision", "criptografia-de-clave-publica", "modelos-de-lenguaje-llm-y-alucinaciones"]
sinonimos: ["teoria de la informacion", "entropia de la informacion", "incertidumbre de shannon", "bits de informacion"]
fuentes: []
tags: [biblioteca, matematicas-algebra-logica-y-discreta]
---
# Entropía de Shannon

## En una frase
Medida matemática de la incertidumbre promedio de una fuente de datos y del número mínimo teórico de bits necesarios para codificar sus mensajes.

## Explicación
Formulada en 1948 por Claude E. Shannon al fundar la teoría de la información, la entropía cuantifica cuánta sorpresa o incertidumbre promedio encierra una variable aleatoria discreta antes de observar su resultado, con total independencia del significado humano del mensaje. Si un fenómeno tiene n desenlaces posibles con probabilidades p_1, p_2, ..., p_n, su entropía en bits se define como H = - ∑ p_i * log_2(p_i). Cuando un resultado es seguro (p = 1), no hay sorpresa y la entropía vale exactamente 0 bits; por el contrario, la entropía alcanza su máximo log_2(n) cuando todas las opciones son equiprobables, es decir, bajo máxima incertidumbre. El primer teorema de codificación de Shannon demuestra que H representa el límite inferior infranqueable de bits promedio por símbolo requerido para comprimir datos sin perder información.

## Ejemplo
Con 4 resultados equiprobables (1/4 cada uno), la entropía es H = 4 * (1/4 * 2) = 2 bits. Si sus probabilidades son 1/2, 1/4, 1/8 y 1/8, baja a H = (1/2)*1 + (1/4)*2 + (1/8)*3 + (1/8)*3 = 1,75 bits, pues el sistema es más predecible.

## Para su negocio
Sustenta la compresión de archivos (ZIP, PNG), las telecomunicaciones, la evaluación de aleatoriedad en claves criptográficas, la selección de variables en árboles de decisión estadísticos y la función de pérdida (entropía cruzada) con que se entrenan los modelos modernos de lenguaje e inteligencia artificial.

## Referencias
- Autor: Claude E. Shannon
- Obra: A Mathematical Theory of Communication (1948)

## Relacionados
[[Escala logarítmica]] · [[Pensamiento probabilístico]] · [[Árbol de decisión]] · [[Criptografía de clave pública]] · [[Modelos de lenguaje (LLM) y alucinaciones]]
