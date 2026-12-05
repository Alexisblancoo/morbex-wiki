---
type: concepto
status: activo
id: inferencia-bayesiana
titulo: "Inferencia bayesiana"
ingles: "Bayesian inference"
tipo: teoria
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Thomas Bayes", "Pierre-Simon Laplace"]
obras: ["An Essay towards solving a Problem in the Doctrine of Chances (1763)"]
relacionados: ["razonamiento-bayesiano", "axiomas-de-kolmogorov", "significancia-estadistica-y-valor-p", "riesgo-de-credito"]
sinonimos: ["estadistica bayesiana", "actualizacion bayesiana", "distribucion posterior"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Inferencia bayesiana

## En una frase
Es un método estadístico que actualiza formalmente las probabilidades de una hipótesis a medida que se recopila nueva evidencia.

## Explicación
A diferencia de la estadística frecuentista clásica, que trata los parámetros desconocidos como números fijos sin probabilidad propia, la inferencia bayesiana modela la incertidumbre sobre cualquier parámetro mediante una distribución de probabilidad que se actualiza con los datos. Se apoya en el teorema de Bayes: P(H | D) = [P(D | H) × P(H)] / P(D). Aquí, P(H) es la distribución previa (creencia inicial antes de ver datos), P(D | H) es la verosimilitud (qué tan probable es observar los datos si la hipótesis fuera cierta) y P(H | D) es la distribución posterior, resultado actualizado tras observar la evidencia. Cuando llegan nuevos datos, la posterior de hoy se convierte en la previa de mañana, creando un ciclo continuo de aprendizaje cuantitativo.

## Ejemplo
Supongamos que un importador estima una probabilidad previa de 10 % de que un lote venga con fallas. Una prueba rápida detecta el defecto el 90 % de las veces cuando existe, pero da 10 % de falsos positivos. Si el lote da positivo, la probabilidad posterior sube a (0,9 × 0,1) / [(0,9 × 0,1) + (0,1 × 0,9)] = 0,09 / 0,18 = 50 %.

## Para su negocio
Se emplea en filtros antispam, pruebas clínicas, detección de fraude y calibración de riesgo crediticio con pocos datos históricos. Entrena la disciplina de ponderar cuánto pesa una señal nueva frente a la tasa base previa.

## Referencias
- Autor: Thomas Bayes
- Autor: Pierre-Simon Laplace
- Obra: An Essay towards solving a Problem in the Doctrine of Chances (1763)

## Relacionados
[[Razonamiento bayesiano]] · [[Axiomas de Kolmogorov]] · [[Significancia estadística y valor p]] · [[Riesgo de crédito]]
