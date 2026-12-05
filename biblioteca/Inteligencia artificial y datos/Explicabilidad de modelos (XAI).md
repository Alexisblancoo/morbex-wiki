---
type: concepto
status: activo
id: explicabilidad-de-modelos-xai
titulo: "Explicabilidad de modelos (XAI)"
ingles: "Explainable artificial intelligence (XAI)"
tipo: concepto
area: "Inteligencia artificial y datos"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Inteligencia artificial y datos]]"
autores: ["Marco Tulio Ribeiro", "Scott Lundberg"]
obras: ["Why Should I Trust You?: Explaining the Predictions of Any Classifier (2016)", "A Unified Approach to Interpreting Model Predictions (2017)"]
relacionados: ["red-neuronal", "arbol-de-decision", "sesgo-algoritmico", "auditoria-de-sistemas-de-informacion", "gobernanza-de-datos"]
sinonimos: ["explicabilidad de modelos", "xai", "ia explicable", "interpretabilidad", "caja negra"]
fuentes: []
tags: [biblioteca, inteligencia-artificial-y-datos]
---
# Explicabilidad de modelos (XAI)

## En una frase
Conjunto de métodos que permiten entender y justificar en términos humanos por qué un modelo de inteligencia artificial llegó a una predicción o puntaje.

## Explicación
Algunos modelos, como una regresión simple o un árbol de decisión pequeño, muestran con claridad qué reglas siguieron para llegar a un resultado. Otros, como las redes neuronales profundas, combinan millones de operaciones y funcionan como una caja negra: arrojan un número o una alerta, pero no dicen por qué. La explicabilidad de modelos, conocida como XAI por sus siglas en inglés, busca abrir esa caja negra mediante herramientas que miden cuánto pesó cada variable en una decisión global o en un caso puntual. Esto permite verificar si el sistema se apoya en factores lógicos del negocio o en coincidencias absurdas. En áreas sensibles como crédito, auditoría, precios o cumplimiento normativo, poder explicar una decisión automática es tan importante como su tasa de acierto, pues facilita corregir fallas y rendir cuentas ante clientes y reguladores.

## Ejemplo
Supongamos una importadora en Santa Cruz cuyo sistema asigna 80 puntos de riesgo sobre 100 a un cliente habitual. Sin explicabilidad, el equipo solo ve el rechazo. Con un reporte explicable, descubre que 50 puntos provienen de dos facturas vencidas, 20 de un pedido inusualmente alto y 10 de menor frecuencia de pago, lo que permite revisar el caso con criterio.

## Para su negocio
Ayuda a decidir cuándo basta un modelo sencillo y transparente frente a uno complejo de caja negra. También permite exigir a proveedores de software que muestren los motivos detrás de cada alerta o calificación antes de usarla en decisiones relevantes.

## Referencias
- Autor: Marco Tulio Ribeiro
- Autor: Scott Lundberg
- Obra: Why Should I Trust You?: Explaining the Predictions of Any Classifier (2016)
- Obra: A Unified Approach to Interpreting Model Predictions (2017)

## Relacionados
[[Red neuronal]] · [[Árbol de decisión]] · [[Sesgo algorítmico]] · [[Auditoría de sistemas de información]] · [[Gobernanza de datos]]
