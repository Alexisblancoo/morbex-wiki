---
type: concepto
status: activo
id: red-neuronal
titulo: "Red neuronal"
ingles: "Neural network"
tipo: concepto
area: "Inteligencia artificial y datos"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Inteligencia artificial y datos]]"
autores: ["Warren McCulloch", "Walter Pitts", "Frank Rosenblatt", "Geoffrey Hinton"]
obras: ["A Logical Calculus of the Ideas Immanent in Nervous Activity (1943)", "Learning representations by back-propagating errors (1986)"]
relacionados: ["aprendizaje-automatico-machine-learning", "modelos-de-lenguaje-llm-y-alucinaciones", "embeddings", "explicabilidad-de-modelos-xai", "sobreajuste"]
sinonimos: ["red neuronal", "red neuronal artificial", "deep learning", "aprendizaje profundo", "neural network"]
fuentes: []
tags: [biblioteca, inteligencia-artificial-y-datos]
---
# Red neuronal

## En una frase
Modelo matemático formado por capas de nodos conectados que ajustan pesos numéricos para reconocer patrones complejos en texto, imágenes o tablas.

## Explicación
Una red neuronal artificial se inspira de manera muy simplificada en cómo se comunican las neuronas biológicas. Está organizada en capas: una capa de entrada recibe los datos, una o varias capas intermedias combinan esa información mediante sumas ponderadas y funciones no lineales, y una capa de salida entrega el resultado. Cuando una red tiene muchas capas intermedias se habla de aprendizaje profundo o deep learning. Durante el entrenamiento, la red compara su respuesta con el resultado real y corrige millones de pesos internos hacia atrás, proceso llamado retropropagación, para equivocarse menos en la siguiente ronda. Este diseño brilla en datos no estructurados como imágenes, audios y lenguaje natural, donde las reglas manuales fracasan. Su contrapartida es que exige grandes volúmenes de datos, mayor capacidad de cómputo y resulta mucho más difícil de interpretar que un modelo estadístico sencillo.

## Ejemplo
Supongamos una distribuidora de insumos en Santa Cruz que recibe 1.000 facturas escaneadas al mes con formatos variados. Una red neuronal entrenada para leer imágenes extrae montos y fechas de 950 facturas sin intervención manual, un 95 %, y deriva las 50 facturas borrosas restantes, el 5 %, a revisión humana.

## Para su negocio
Ayuda a entender por qué la inteligencia artificial moderna procesa bien fotos, documentos escaneados y mensajes de texto, pero no siempre supera a modelos simples en planillas pequeñas. También alerta sobre el equilibrio entre precisión y dificultad para auditar decisiones.

## Referencias
- Autor: Warren McCulloch
- Autor: Walter Pitts
- Autor: Frank Rosenblatt
- Autor: Geoffrey Hinton
- Obra: A Logical Calculus of the Ideas Immanent in Nervous Activity (1943)
- Obra: Learning representations by back-propagating errors (1986)

## Relacionados
[[Aprendizaje automático (machine learning)]] · [[Modelos de lenguaje (LLM) y alucinaciones]] · [[Embeddings]] · [[Explicabilidad de modelos (XAI)]] · [[Sobreajuste]]
