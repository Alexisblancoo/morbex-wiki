---
type: concepto
status: activo
id: idempotencia
titulo: "Idempotencia"
ingles: "Idempotency"
tipo: concepto
area: "Arquitectura de software"
nivel: intermedio
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: []
obras: []
relacionados: ["event-sourcing", "pruebas-automatizadas", "monolito-y-microservicios"]
sinonimos: ["idempotente", "operacion idempotente", "reintentos seguros"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Idempotencia

## En una frase
Propiedad por la cual repetir la misma operación deja el sistema igual que haberla ejecutado una sola vez.

## Explicación
Una operación es idempotente cuando ejecutarla dos veces produce el mismo efecto que ejecutarla una. En sistemas que se comunican por red, los mensajes se pierden y se reenvían; sin esta propiedad, un reintento puede cobrar dos veces o descontar stock dos veces. La analogía es el botón de llamada de un ascensor: pulsarlo varias veces produce el mismo resultado que pulsarlo una sola vez. Se consigue de varias formas: identificando cada pedido con un código único que el sistema recuerda, definiendo la operación como una asignación de valor en lugar de una suma, o guardando un registro de operaciones ya procesadas. Es un requisito cotidiano en pagos, reservas, envíos y actualizaciones de precios. Su costo es pequeño comparado con el de corregir duplicados, y su ausencia suele aparecer recién cuando el sistema falla en producción.

## Ejemplo
Un bot de precios envía una actualización y la conexión se corta antes de recibir la respuesta. Al reintentar, manda el mismo identificador de envío. El sistema lo reconoce, no aplica el cambio dos veces y responde con el resultado de la primera vez.

## Para su negocio
Es la pregunta adecuada cuando un proceso automático toca dinero o inventario: qué ocurre si el mensaje se envía dos veces. Los duplicados suelen descubrirse tarde, en la conciliación, y cuestan horas de revisión manual.

## Relacionados
[[Event sourcing (registro de eventos)]] · [[Pruebas automatizadas]] · [[Monolito y microservicios]]
