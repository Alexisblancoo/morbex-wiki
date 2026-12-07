---
type: concepto
status: activo
id: event-sourcing
titulo: "Event sourcing (registro de eventos)"
ingles: "Event sourcing"
tipo: concepto
area: "Arquitectura de software"
nivel: avanzado
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Martin Fowler", "Greg Young"]
obras: ["Event Sourcing (2005)"]
relacionados: ["idempotencia", "monolito-y-microservicios", "registro-de-decisiones-de-arquitectura"]
sinonimos: ["registro de eventos", "event sourcing", "fuente de eventos"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Event sourcing (registro de eventos)

## En una frase
Guarda la lista completa de hechos ocurridos en lugar de solo el estado final del sistema.

## Explicación
El registro de eventos, o event sourcing, consiste en almacenar cada hecho que ocurrió, en orden, y reconstruir el estado actual a partir de ellos. En lugar de guardar que hay cuarenta unidades en depósito, se guarda cada entrada y cada salida; el saldo se calcula sumando. La analogía contable es el libro diario frente al saldo de la cuenta. La ventaja es la trazabilidad: siempre se puede responder qué pasó, cuándo y en qué orden, y corregir interpretaciones sin perder historia. También permite construir vistas distintas sobre los mismos hechos. La desventaja es la complejidad: hay que versionar los eventos, controlar su tamaño, definir qué se hace cuando una regla cambia y cuidar los datos personales que quedan registrados por mucho tiempo. No es apropiado para cualquier sistema.

## Ejemplo
Un depósito de repuestos registra cada movimiento con fecha, código y cantidad. El stock disponible no se sobrescribe: se calcula sumando los movimientos. Si aparece un conteo físico distinto, se agrega un movimiento de ajuste y queda documentado quién lo hizo y cuándo.

## Para su negocio
Sirve cuando la pregunta central es qué ocurrió y quién lo hizo. Un sistema que solo guarda el saldo responde cuánto hay; uno que guarda los hechos también responde cómo se llegó a ese número.

## Referencias
- Autor: Martin Fowler
- Autor: Greg Young
- Obra: Event Sourcing (2005)

## Relacionados
[[Idempotencia]] · [[Monolito y microservicios]] · [[Registro de decisiones de arquitectura (ADR)]]
