---
type: concepto
status: activo
id: modelo-binomial-de-valoracion-de-opciones
titulo: "Modelo binomial de valoración de opciones"
ingles: "Binomial options pricing model"
tipo: teoria
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["John C. Cox", "Stephen A. Ross", "Mark Rubinstein"]
obras: ["Option Pricing: A Simplified Approach (1979)"]
relacionados: ["modelo-de-black-scholes-merton", "valoracion-neutral-al-riesgo", "opciones-financieras", "arbol-de-decision"]
sinonimos: ["arbol binomial", "modelo cox ross rubinstein", "crr"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Modelo binomial de valoración de opciones

## En una frase
Es un método discreto que representa los movimientos posibles de un activo en un árbol de pasos binarios para valorar opciones por inducción hacia atrás.

## Explicación
Propuesto en 1979 por John Cox, Stephen Ross y Mark Rubinstein, el modelo binomial divide el plazo hasta el vencimiento en pequeños intervalos de tiempo. En cada paso, el precio del activo solo puede subir a un factor u o bajar a un factor d. Esta simplificación permite construir un árbol de precios futuros y valorar cualquier opción retrocediendo desde el vencimiento hasta el presente mediante probabilidades neutrales al riesgo y la tasa libre de riesgo. Aunque parece más elemental que la fórmula de Black-Scholes-Merton, converge hacia ella cuando el número de pasos tiende a infinito. Su gran ventaja práctica es la flexibilidad: permite valorar opciones americanas, que pueden ejercerse antes del vencimiento, y proyectos empresariales con decisiones secuenciales (opciones reales).

## Ejemplo
Supongamos una acción en 100 dólares que en un paso sube a 120 o baja a 80, con tasa libre de riesgo del 0 %. Una opción de compra con ejercicio en 100 pagará 20 si sube y 0 si baja. Con probabilidad neutral de subida de 0,5, su valor hoy es (0,5 × 20) + (0,5 × 0) = 10 dólares.

## Para su negocio
Se aplica en valoración de derivados complejos, análisis de contratos flexibles y evaluación de proyectos por etapas. Enseña a descomponer decisiones futuras complejas en árboles paso a paso, evaluando cada bifurcación desde el desenlace hacia hoy.

## Referencias
- Autor: John C. Cox
- Autor: Stephen A. Ross
- Autor: Mark Rubinstein
- Obra: Option Pricing: A Simplified Approach (1979)

## Relacionados
[[Modelo de Black-Scholes-Merton]] · [[Valoración neutral al riesgo]] · [[Opciones financieras]] · [[Árbol de decisión]]
