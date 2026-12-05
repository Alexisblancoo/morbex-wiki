---
type: concepto
status: activo
id: gastos-de-transferencia-our-sha-y-ben
titulo: "Gastos de transferencia OUR, SHA y BEN"
ingles: "OUR, SHA, and BEN transfer charge codes"
tipo: concepto
area: "Medios de pago internacionales"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Medios de pago internacionales]]"
autores: []
obras: []
relacionados: ["transferencia-internacional-swift", "banco-corresponsal", "costos-de-transaccion", "pago-anticipado-y-cuenta-abierta"]
sinonimos: ["clausula our", "gastos sha", "gastos ben", "comisiones de transferencia internacional"]
fuentes: []
tags: [biblioteca, medios-de-pago-internacionales]
---
# Gastos de transferencia OUR, SHA y BEN

## En una frase
Códigos que definen si las comisiones bancarias de una transferencia internacional las asume el pagador, el beneficiario o ambos.

## Explicación
En las transferencias cursadas por SWIFT se incluye una instrucción de tres letras que asigna quién paga las comisiones del banco emisor, de los bancos corresponsales y del banco receptor. Bajo la modalidad OUR, el ordenante asume todos los cargos para que el proveedor reciba el importe completo de la factura, aunque en algunas rutas un banco corresponsal puede igual aplicar deducciones según sus políticas. Bajo SHA (compartido), el pagador cubre la comisión de su propio banco, mientras el beneficiario soporta las tarifas de los bancos intermediarios y de su banco receptor. Bajo BEN (beneficiario), la totalidad de las comisiones se descuenta del monto transferido, por lo que el proveedor recibe un importe inferior al valor nominal enviado. Aclarar esta instrucción desde la orden de compra previene saldos pendientes que detengan el envío de documentos de embarque.

## Ejemplo
Supongamos que una tienda de electrónica en Los Pozos paga una factura de 5.000 dólares a un proveedor en Miami, con comisiones ficticias de 40 dólares en el banco local y 25 dólares en corresponsales. Con OUR, el importador desembolsa 5.065 dólares para que lleguen 5.000 dólares. Con BEN, desembolsa 5.000 dólares y al proveedor se le acreditan 4.935 dólares.

## Para su negocio
Permite calcular el desembolso efectivo de cada transferencia y acordar condiciones explícitas con el proveedor. Evita que una diferencia menor por gastos bancarios retrase la liberación de carga o genere reclamos comerciales.

## Relacionados
[[Transferencia internacional SWIFT]] · [[Banco corresponsal]] · [[Costos de transacción]] · [[Pago anticipado y cuenta abierta]]
