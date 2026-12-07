---
type: concepto
status: activo
id: llamada-a-herramientas-tool-use-en-modelos-de-lenguaje
titulo: "Llamada a herramientas (tool use) en modelos de lenguaje"
ingles: "Tool use / function calling"
tipo: concepto
area: "Arquitectura de software"
nivel: intermedio
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: []
obras: []
relacionados: ["arquitectura-de-agentes-de-ia", "sistemas-multiagente-y-orquestacion", "nucleo-determinista-y-modelo-de-lenguaje-como-redactor", "evaluaciones-de-modelos-de-ia"]
sinonimos: ["tool use", "function calling", "uso de herramientas", "llamada de funciones"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Llamada a herramientas (tool use) en modelos de lenguaje

## En una frase
Mecanismo por el cual el modelo pide a un programa ejecutar una acción y recibe el resultado antes de responder.

## Explicación
La llamada a herramientas es un mecanismo por el cual un modelo de lenguaje no responde con texto libre, sino que emite una solicitud estructurada para que un programa ejecute una acción: consultar una base, calcular un total, enviar un correo. El programa valida la solicitud, la ejecuta y devuelve el resultado al modelo, que entonces redacta la respuesta final. Este intercambio separa lo que el modelo sabe de lo que el sistema puede comprobar. Es la base de los asistentes que consultan datos reales y de los flujos que combinan varios pasos. Sus requisitos son esquemas claros, permisos limitados y manejo de errores, porque una herramienta mal definida produce respuestas confiadas pero equivocadas. También exige decidir qué acciones quedan fuera del alcance del modelo y requieren aprobación humana.

## Ejemplo
El cliente escribe «cuánto cuesta pagar 1.000 dólares». El modelo no multiplica de memoria: pide a la herramienta de comisiones el porcentaje vigente, recibe el dato y encarga el cálculo a otra función. La respuesta final muestra el número calculado y la regla aplicada. Si la herramienta falla, el sistema lo informa en lugar de completar la cifra por su cuenta.

## Para su negocio
Permite distinguir un asistente que consulta datos de uno que improvisa. Al preguntar qué herramientas usa y qué hace cuando fallan, se obtiene una idea más realista de su confiabilidad que la que deja una demostración vistosa.

## Relacionados
[[Arquitectura de agentes de IA]] · [[Sistemas multiagente y orquestación]] · [[Núcleo determinista y modelo de lenguaje como redactor]] · [[Evaluaciones de modelos de IA]]
