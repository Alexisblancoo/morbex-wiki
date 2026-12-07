---
type: concepto
status: activo
id: sistemas-multiagente-y-orquestacion
titulo: "Sistemas multiagente y orquestación"
ingles: "Multi-agent systems and orchestration"
tipo: concepto
area: "Arquitectura de software"
nivel: avanzado
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Michael Wooldridge"]
obras: ["An Introduction to MultiAgent Systems (2002)"]
relacionados: ["arquitectura-de-agentes-de-ia", "llamada-a-herramientas-tool-use-en-modelos-de-lenguaje", "evaluaciones-de-modelos-de-ia", "nucleo-determinista-y-modelo-de-lenguaje-como-redactor"]
sinonimos: ["multiagente", "orquestacion de agentes", "sistema multiagente"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Sistemas multiagente y orquestación

## En una frase
Reparto de una tarea entre agentes especializados, con un coordinador que ordena pasos y reúne resultados.

## Explicación
Un sistema multiagente reparte una tarea entre varios agentes especializados y coordina sus aportes. Cada agente tiene un papel, herramientas propias y un criterio de terminación; un orquestador decide el orden, distribuye el trabajo y reúne los resultados. La coordinación puede ser secuencial, en paralelo o por turnos con revisión. La ventaja es dividir problemas amplios en partes manejables y permitir revisiones cruzadas. Los riesgos son conocidos: bucles sin salida, costo creciente por cada paso, pérdida de contexto entre agentes y dificultad para saber dónde se originó un error. Por eso los diseños maduros fijan límites de iteraciones, registran cada intervención y definen qué decisiones requieren aprobación humana. La orquestación es, en el fondo, un problema de arquitectura y de control, no solo de modelos.

## Ejemplo
Supongamos que una importadora recibe una consulta compleja sobre un pedido. Un agente revisa el estado logístico, otro calcula costos y un tercero redacta la respuesta; el orquestador fija el orden y detiene el proceso si falta un dato. Si los agentes se contradicen, el sistema escala el caso a una persona en lugar de elegir una versión al azar.

## Para su negocio
Ayuda a leer con criterio las propuestas de automatización con varios asistentes: resulta útil preguntar quién coordina, cuántos pasos permite y cómo se detiene un proceso trabado. Esos detalles definen si el sistema se puede operar y auditar con tranquilidad.

## Referencias
- Autor: Michael Wooldridge
- Obra: An Introduction to MultiAgent Systems (2002)

## Relacionados
[[Arquitectura de agentes de IA]] · [[Llamada a herramientas (tool use) en modelos de lenguaje]] · [[Evaluaciones de modelos de IA]] · [[Núcleo determinista y modelo de lenguaje como redactor]]
