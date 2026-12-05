---
type: concepto
status: activo
id: lote-economico-de-compra-eoq
titulo: "Lote económico de compra (EOQ)"
ingles: "Economic Order Quantity"
tipo: teoria
area: "Inventarios y operaciones"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Inventarios y operaciones]]"
autores: ["Ford W. Harris", "R. H. Wilson"]
obras: ["How Many Parts to Make at Once (1913)"]
relacionados: ["punto-de-pedido", "costo-de-mantener-inventario", "rotacion-de-inventario", "gestion-de-inventarios-stock-de-seguridad", "costos-de-transaccion"]
sinonimos: ["eoq", "cantidad economica de pedido", "lote optimo", "tamano de lote"]
fuentes: []
tags: [biblioteca, inventarios-y-operaciones]
---
# Lote económico de compra (EOQ)

## En una frase
Modelo que calcula la cantidad por pedido que minimiza la suma de los costos de ordenar y de mantener inventario.

## Explicación
También llamado cantidad económica de pedido, el modelo busca el tamaño de orden que minimiza la suma de dos costos que se mueven en direcciones opuestas: pedir muchas veces en lotes pequeños encarece la gestión de cada orden, mientras que pedir pocas veces en lotes grandes eleva el inventario promedio y su costo de mantenimiento. Con esos dos supuestos, el óptimo aparece cuando ambos costos se igualan y se calcula como la raíz cuadrada de dos veces la demanda anual por el costo de emitir una orden, dividida entre el costo anual de mantener una unidad. Fue formulado por Ford W. Harris en 1913 y difundido por R. H. Wilson en la década de 1930. Sus supuestos son estrictos: demanda conocida y constante, costos estables, sin descuentos por volumen ni restricciones de espacio. Por eso se usa como referencia de orden de magnitud, no como respuesta automática; con demanda estacional o plazos largos, el resultado se contrasta con otras herramientas.

## Ejemplo
Supongamos que una tienda de ferretería en Los Pozos vende 12.000 unidades al año de un artículo, gasta 50 dólares en emitir cada orden y calcula 2 dólares al año por mantener una unidad. El lote económico es la raíz de (2 × 12.000 × 50) ÷ 2 = 600.000, es decir, unas 775 unidades por pedido.

## Para su negocio
Da un orden de magnitud para discutir cuánto pedir cada vez. Ayuda a ver que cada orden tiene un costo administrativo y que el inventario también cuesta, de modo que la decisión deja de ser solo una negociación de precio.

## Referencias
- Autor: Ford W. Harris
- Autor: R. H. Wilson
- Obra: How Many Parts to Make at Once (1913)

## Relacionados
[[Punto de pedido]] · [[Costo de mantener inventario]] · [[Rotación de inventario]] · [[Gestión de inventarios (stock de seguridad)]] · [[Costos de transacción]]
