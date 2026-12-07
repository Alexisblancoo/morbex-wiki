---
type: concepto
status: activo
id: evaluaciones-de-modelos-de-ia
titulo: "Evaluaciones de modelos de IA"
ingles: "AI model evaluations (evals)"
tipo: concepto
area: "Arquitectura de software"
nivel: intermedio
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: []
obras: []
relacionados: ["arquitectura-de-agentes-de-ia", "sistemas-multiagente-y-orquestacion", "nucleo-determinista-y-modelo-de-lenguaje-como-redactor", "llamada-a-herramientas-tool-use-en-modelos-de-lenguaje"]
sinonimos: ["eval", "evaluacion de modelos", "benchmark", "pruebas de modelos"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Evaluaciones de modelos de IA

## En una frase
Pruebas sistemáticas con casos y criterios definidos para medir el comportamiento de un sistema de inteligencia artificial.

## Explicación
Una evaluación de modelos de inteligencia artificial es un conjunto de pruebas diseñado para medir su comportamiento en tareas concretas. Se define un conjunto de casos con respuestas esperadas o con criterios de calidad, se ejecuta el sistema y se comparan los resultados. Las métricas pueden ser exactitud, porcentaje de respuestas correctas, tiempo, costo o valoración humana con rúbricas. Las evaluaciones sirven para comparar versiones, detectar retrocesos antes de publicar cambios y documentar límites. No son una garantía: un conjunto pequeño puede no representar el uso real, y un modelo puede responder bien en la prueba y mal en producción. Por eso se combinan con revisión de casos reales, pruebas adversariales y seguimiento posterior. En herramientas de negocio, lo más útil suele ser evaluar con los propios mensajes y documentos de la empresa.

## Ejemplo
Un bot que responde consultas de pago se prueba con 200 mensajes reales anonimizados. Se mide si identifica el monto y la moneda, si cita la regla correcta y si evita inventar cifras. Supongamos que acierta en 180 casos. Los 20 restantes se revisan uno por uno para saber si falla el texto, la herramienta o la regla de negocio.

## Para su negocio
Ofrece una forma concreta de exigir pruebas antes de adoptar un asistente: casos propios, resultados comparables y revisión de los errores. Sin ese paso, la calidad se juzga por impresiones aisladas y los problemas aparecen cuando el sistema ya se usa a diario.

## Relacionados
[[Arquitectura de agentes de IA]] · [[Sistemas multiagente y orquestación]] · [[Núcleo determinista y modelo de lenguaje como redactor]] · [[Llamada a herramientas (tool use) en modelos de lenguaje]]
