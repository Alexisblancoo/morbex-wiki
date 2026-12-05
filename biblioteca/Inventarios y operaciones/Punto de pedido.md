---
type: concepto
status: activo
id: punto-de-pedido
titulo: "Punto de pedido"
ingles: "Reorder point"
tipo: concepto
area: "Inventarios y operaciones"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Inventarios y operaciones]]"
autores: []
obras: []
relacionados: ["gestion-de-inventarios-stock-de-seguridad", "tiempo-de-reposicion-lead-time", "lote-economico-de-compra-eoq", "quiebre-de-stock", "nivel-de-servicio"]
sinonimos: ["reorder point", "nivel de reposicion", "punto de reorden", "cuando pedir"]
fuentes: []
tags: [biblioteca, inventarios-y-operaciones]
---
# Punto de pedido

## En una frase
Cantidad de existencias que marca el momento de emitir una orden de compra para que llegue antes de agotarse el stock.

## Explicación
El punto de pedido responde a una pregunta operativa: en qué nivel de existencias hay que lanzar la orden de reposición para no quedarse sin producto. Su cálculo combina el consumo previsto durante el tiempo de reposición y una reserva adicional, el stock de seguridad, que absorbe variaciones de demanda y demoras del proveedor. La fórmula habitual es punto de pedido = demanda media por período × tiempo de reposición + stock de seguridad. Si la demanda es de 50 unidades por semana y el proveedor tarda tres semanas, el consumo durante la reposición es 150 unidades; con 40 de reserva, el punto queda en 190. El resultado es una señal, no una predicción: si la demanda o el plazo cambian, el umbral también. Para importadores es sensible porque el plazo incluye producción, tránsito, aduana y transporte interno. Revisarlo con datos propios evita llegar tarde y también inmovilizar capital de más.

## Ejemplo
Supongamos que un importador de repuestos en Santa Cruz vende 60 filtros por semana y su proveedor tarda 4 semanas en reponer, contando tránsito y aduana. El consumo durante la reposición es 60 × 4 = 240 filtros. Si reserva 60 unidades para cubrir demoras, el punto de pedido es 300. Cuando el inventario baja a 300, emite la orden.

## Para su negocio
Obliga a mirar dos datos que suelen estar dispersos: cuánto consume por semana y cuánto tarda realmente el proveedor. Con ese umbral escrito, la reposición deja de depender de la memoria y se puede discutir con números.

## Relacionados
[[Gestión de inventarios (stock de seguridad)]] · [[Tiempo de reposición (lead time)]] · [[Lote económico de compra (EOQ)]] · [[Quiebre de stock]] · [[Nivel de servicio]]
