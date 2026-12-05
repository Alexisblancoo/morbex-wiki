---
type: concepto
status: activo
id: cadenas-de-markov
titulo: "Cadenas de Markov"
ingles: "Markov chains"
tipo: concepto
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Andrey Markov"]
obras: []
relacionados: ["procesos-estocasticos", "riesgo-de-credito", "retencion-y-churn", "simulacion-de-monte-carlo"]
sinonimos: ["propiedad de markov", "matriz de transicion", "proceso markoviano"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Cadenas de Markov

## En una frase
Son modelos de transición entre estados donde la probabilidad del siguiente paso depende únicamente del estado actual y no del historial previo.

## Explicación
Una cadena de Markov es un proceso estocástico con una propiedad simplificadora muy potente llamada falta de memoria o propiedad markoviana: dado el presente, el futuro es independiente del pasado. El sistema se describe mediante un conjunto de estados posibles y una matriz de transición P, donde cada celda p_ij indica la probabilidad de pasar del estado i al estado j en un paso; por coherencia, cada fila de la matriz suma 1. Multiplicando repetidamente la distribución inicial por la matriz P, se proyecta cómo evoluciona el sistema en varios períodos. Si la cadena cumple ciertas condiciones de conectividad y regularidad, alcanza un estado estacionario: proporciones estables a largo plazo que ya no dependen de dónde empezó el proceso.

## Ejemplo
Supongamos una cartera donde cada mes 90 % de clientes al día sigue igual y 10 % cae en mora; entre morosos, 40 % se recupera y 60 % sigue en mora. Partiendo con 100 al día, al mes 1 hay 90 al día y 10 en mora; al mes 2, 85 al día y 15 en mora.

## Para su negocio
Se aplica en modelos de morosidad crediticia, retención de clientes, algoritmos de búsqueda web y fiabilidad de equipos. Ayuda a analizar transiciones dinámicas y estimar proporciones de equilibrio sin requerir historiales infinitos.

## Referencias
- Autor: Andrey Markov

## Relacionados
[[Procesos estocásticos]] · [[Riesgo de crédito]] · [[Retención y tasa de abandono (churn)]] · [[Simulación de Monte Carlo]]
