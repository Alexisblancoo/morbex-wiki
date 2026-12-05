---
type: concepto
status: activo
id: conjunto-de-entrenamiento-validacion-y-prueba
titulo: "Conjunto de entrenamiento, validación y prueba"
ingles: "Training, validation, and test sets"
tipo: concepto
area: "Inteligencia artificial y datos"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Inteligencia artificial y datos]]"
autores: []
obras: ["The Elements of Statistical Learning (2001)"]
relacionados: ["aprendizaje-automatico-machine-learning", "sobreajuste", "fuga-de-datos-data-leakage", "prueba-retrospectiva-backtesting", "calidad-de-datos"]
sinonimos: ["entrenamiento validacion y prueba", "train validation test", "division de datos", "validacion de modelos", "conjunto de prueba"]
fuentes: []
tags: [biblioteca, inteligencia-artificial-y-datos]
---
# Conjunto de entrenamiento, validación y prueba

## En una frase
División de los datos históricos en tres partes separadas para construir un modelo, ajustar sus opciones y medir su desempeño real sin autoengaño.

## Explicación
Evaluar un modelo predictivo con los mismos datos que usó para aprender equivale a tomar un examen con preguntas ya memorizadas: la nota parece perfecta, pero no demuestra comprensión. Para evitar ese engaño, llamado sobreajuste, los registros históricos se dividen en tres subconjuntos independientes. El conjunto de entrenamiento sirve para que el algoritmo aprenda los patrones y calcule sus parámetros internos. El conjunto de validación se utiliza durante el desarrollo para comparar modelos distintos y elegir ajustes sin tocar el examen final. Por último, el conjunto de prueba permanece guardado hasta el final y se usa una sola vez para estimar cómo responderá el modelo frente a casos verdaderamente nuevos. En datos ordenados en el tiempo, como ventas mensuales, la división debe respetar el orden cronológico para no evaluar el pasado con información del futuro.

## Ejemplo
Supongamos una cadena de tiendas en Santa Cruz con 10.000 ventas registradas. Separa 7.000 registros (70 %) para entrenar un modelo de demanda, 1.500 (15 %) para ajustar variables y 1.500 (15 %) como prueba final. En entrenamiento el error es del 4 %, pero en la prueba intacta alcanza el 12 %, mostrando una precisión realista.

## Para su negocio
Brinda una pregunta decisiva al revisar cualquier herramienta predictiva: si sus métricas de acierto se calcularon sobre datos que el modelo ya conocía o sobre un conjunto de prueba separado y reciente. Sin esa separación, un resultado llamativo puede ocultar baja utilidad operativa.

## Referencias
- Obra: The Elements of Statistical Learning (2001)

## Relacionados
[[Aprendizaje automático (machine learning)]] · [[Sobreajuste]] · [[Fuga de datos (data leakage)]] · [[Prueba retrospectiva (backtesting)]] · [[Calidad de datos]]
