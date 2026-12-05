---
type: concepto
status: activo
id: aprendizaje-supervisado-y-no-supervisado
titulo: "Aprendizaje supervisado y no supervisado"
ingles: "Supervised and unsupervised learning"
tipo: concepto
area: "Inteligencia artificial y datos"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Inteligencia artificial y datos]]"
autores: []
obras: ["The Elements of Statistical Learning (2001)"]
relacionados: ["aprendizaje-automatico-machine-learning", "regresion-y-clasificacion", "arbol-de-decision", "segmentacion-de-mercado", "calidad-de-datos"]
sinonimos: ["aprendizaje supervisado", "aprendizaje no supervisado", "datos etiquetados", "agrupamiento", "clustering"]
fuentes: []
tags: [biblioteca, inteligencia-artificial-y-datos]
---
# Aprendizaje supervisado y no supervisado

## En una frase
Dos modos principales de entrenar modelos: con respuestas conocidas de antemano (supervisado) o buscando grupos ocultos sin etiquetas previas (no supervisado).

## Explicación
Esta distinción describe cómo aprende un algoritmo según la información disponible en los datos. En el aprendizaje supervisado, cada registro histórico incluye la respuesta correcta, llamada etiqueta: por ejemplo, si una factura se cobró a tiempo o cayó en mora. El modelo estudia miles de casos etiquetados para aprender a predecir esa respuesta en clientes nuevos. En el aprendizaje no supervisado, en cambio, no existe una respuesta previa marcada; el algoritmo explora los datos por su cuenta para descubrir similitudes, grupos naturales o comportamientos inusuales. Mientras el enfoque supervisado sirve para pronosticar un valor concreto o asignar una categoría definida, el no supervisado resulta útil para explorar bases grandes y descubrir segmentos que nadie había imaginado. Ambos métodos suelen combinarse en etapas sucesivas dentro de un mismo sistema de análisis.

## Ejemplo
Supongamos una ferretería en Santa Cruz con 1.000 clientes a crédito. Con el historial de 850 cumplidos y 150 atrasados, un modelo supervisado estima el riesgo de mora en solicitudes nuevas. Sin esas etiquetas, un algoritmo no supervisado agrupa los 1.000 registros según monto y frecuencia en 3 perfiles: 200 mayoristas, 500 contratistas y 300 ocasionales.

## Para su negocio
Ayuda a formular bien la pregunta antes de analizar datos: si ya cuenta con resultados pasados verificados, el enfoque supervisado permite estimar eventos futuros; si solo busca entender cómo se parecen sus clientes o productos, el enfoque no supervisado abre pistas iniciales.

## Referencias
- Obra: The Elements of Statistical Learning (2001)

## Relacionados
[[Aprendizaje automático (machine learning)]] · [[Regresión y clasificación]] · [[Árbol de decisión]] · [[Segmentación de mercado]] · [[Calidad de datos]]
