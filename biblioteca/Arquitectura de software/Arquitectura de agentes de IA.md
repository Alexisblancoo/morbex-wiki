---
type: concepto
status: activo
id: arquitectura-de-agentes-de-ia
titulo: "Arquitectura de agentes de IA"
ingles: "AI agent architecture"
tipo: concepto
area: "Arquitectura de software"
nivel: intermedio
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: []
obras: []
relacionados: ["llamada-a-herramientas-tool-use-en-modelos-de-lenguaje", "sistemas-multiagente-y-orquestacion", "evaluaciones-de-modelos-de-ia", "nucleo-determinista-y-modelo-de-lenguaje-como-redactor"]
sinonimos: ["agente de ia", "agente llm", "arquitectura de agentes"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Arquitectura de agentes de IA

## En una frase
Combinación de modelo de lenguaje, herramientas y memoria que permite actuar en varios pasos sobre una tarea.

## Explicación
Un agente de inteligencia artificial combina tres piezas: un modelo de lenguaje que interpreta y redacta, un conjunto de herramientas que ejecutan acciones concretas y una memoria que conserva el contexto. El agente opera en un ciclo: recibe un pedido, decide qué herramienta usar, observa el resultado y continúa hasta cerrar la tarea. La memoria puede ser breve, limitada a la conversación, o persistente, con registros de lo ocurrido. La arquitectura define qué puede hacer el agente, qué no puede hacer y quién revisa sus acciones. Sus puntos delicados son la acumulación de errores en cadenas largas, el costo de cada paso, la necesidad de permisos acotados y la trazabilidad de lo actuado. Un diseño sobrio prefiere tareas acotadas, resultados verificables y límites claros antes que autonomía amplia sin control.

## Ejemplo
Un bot de una pyme recibe «cuánto cuesta pagar 1.000 dólares». El modelo interpreta la intención, una herramienta consulta la tabla de comisiones y otra calcula el total; la memoria conserva la moneda y el monto para la respuesta siguiente. El agente no inventa la cifra: la obtiene de una herramienta y solo la explica.

## Para su negocio
Ayuda a evaluar asistentes preguntando qué herramientas tienen, qué recuerdan y qué límites respetan. Un agente con acciones acotadas y registro de lo hecho es más fácil de supervisar que uno que promete resolver todo sin mostrar de dónde salen sus respuestas.

## Relacionados
[[Llamada a herramientas (tool use) en modelos de lenguaje]] · [[Sistemas multiagente y orquestación]] · [[Evaluaciones de modelos de IA]] · [[Núcleo determinista y modelo de lenguaje como redactor]]
