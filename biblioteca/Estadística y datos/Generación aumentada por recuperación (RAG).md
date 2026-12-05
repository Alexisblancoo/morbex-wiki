---
type: concepto
status: activo
id: generacion-aumentada-por-recuperacion-rag
titulo: "Generación aumentada por recuperación (RAG)"
ingles: "Retrieval-augmented generation (RAG)"
tipo: concepto
area: "Estadística y datos"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Estadística y datos]]"
autores: ["Patrick Lewis"]
obras: ["Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (2020)"]
relacionados: ["modelos-de-lenguaje-llm-y-alucinaciones", "calidad-de-datos", "fuentes-primarias-y-secundarias-de-datos"]
sinonimos: ["rag", "busqueda con ia", "ia sobre documentos propios", "recuperacion aumentada"]
fuentes: []
tags: [biblioteca, estadistica-y-datos]
---
# Generación aumentada por recuperación (RAG)

## En una frase
Arquitectura que conecta un modelo de lenguaje con documentos propios verificados para que responda apoyándose en fuentes concretas.

## Explicación
La generación aumentada por recuperación, conocida como RAG por sus siglas en inglés, es un método técnico diseñado para reducir las alucinaciones de los modelos de lenguaje y adaptarlos a información actualizada o privada. En lugar de responder únicamente con lo que memorizó durante su entrenamiento general, el sistema ejecuta primero una búsqueda sobre una biblioteca documental controlada —como catálogos, manuales técnicos, listas de precios o reglamentos internos—. Luego recupera los fragmentos más pertinentes y los entrega como contexto al modelo para que redacte la respuesta basándose en ellos y citando su origen. Aunque mejora notablemente la trazabilidad y evita reentrenar el modelo cada vez que cambia un dato, su precisión sigue dependiendo de la calidad y actualización de los documentos cargados.

## Ejemplo
Supongamos una comercializadora de maquinaria en Santa Cruz con 500 manuales técnicos en PDF. Al implementar un sistema RAG, sus vendedores consultan en segundos la compatibilidad exacta de un repuesto y el asistente responde citando la página exacta del catálogo oficial.

## Para su negocio
Permite entender cómo aprovechar la inteligencia artificial sobre procedimientos internos, catálogos o políticas propias con respaldo documental, evitando depender de respuestas genéricas sin fuente verificable.

## Referencias
- Autor: Patrick Lewis
- Obra: Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (2020)

## Relacionados
[[Modelos de lenguaje (LLM) y alucinaciones]] · [[Calidad de datos]] · [[Fuentes primarias y secundarias de datos]]
