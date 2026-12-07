---
type: concepto
status: activo
id: nucleo-determinista-y-modelo-de-lenguaje-como-redactor
titulo: "Núcleo determinista y modelo de lenguaje como redactor"
ingles: "Deterministic core with an LLM as writer"
tipo: teoria
area: "Arquitectura de software"
nivel: intermedio
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: []
obras: []
relacionados: ["llamada-a-herramientas-tool-use-en-modelos-de-lenguaje", "evaluaciones-de-modelos-de-ia", "arquitectura-de-agentes-de-ia", "compilador"]
sinonimos: ["nucleo determinista", "llm como redactor", "calculo determinista"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Núcleo determinista y modelo de lenguaje como redactor

## En una frase
Patrón donde el código calcula las cifras con exactitud y el modelo de lenguaje solo redacta sobre ellas.

## Explicación
Este patrón separa dos responsabilidades. El núcleo determinista es código que calcula con exactitud y produce el mismo resultado ante los mismos datos; el modelo de lenguaje solo redacta sobre esas cifras ya calculadas. La razón es simple: un modelo de lenguaje genera texto probable, no aritmética verificable, y puede equivocarse en una suma sin advertirlo. Al fijar los números en código, cada cifra queda trazable a una fórmula y a una fuente, y la redacción se limita a explicar. El enfoque reduce errores y alucinaciones porque la parte factual no depende del modelo. Sus límites también importan: el texto aún puede describir mal un número correcto, por lo que se agregan verificaciones y pruebas. Es una aplicación del principio de separar cálculo de presentación.

## Ejemplo
El cliente pregunta cuánto cuesta pagar 1.000 dólares. El código consulta la tabla de comisiones, aplica la fórmula y obtiene 1.025 dólares; el modelo recibe ese resultado y redacta una explicación breve. Si el modelo cometiera un error de redacción, el número calculado sigue disponible para revisión. Nunca se pide al modelo que haga la cuenta.

## Para su negocio
Aporta un criterio para evaluar asistentes financieros: preguntar de dónde sale cada cifra y si puede reproducirse. Un sistema que muestra el cálculo y la fuente es más fácil de auditar que uno que solo entrega una respuesta bien redactada.

## Relacionados
[[Llamada a herramientas (tool use) en modelos de lenguaje]] · [[Evaluaciones de modelos de IA]] · [[Arquitectura de agentes de IA]] · [[Compilador]]
