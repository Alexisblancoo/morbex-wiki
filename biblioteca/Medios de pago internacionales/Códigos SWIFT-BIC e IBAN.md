---
type: concepto
status: activo
id: codigos-swift-bic-e-iban
titulo: "Códigos SWIFT/BIC e IBAN"
ingles: "SWIFT/BIC and IBAN codes"
tipo: concepto
area: "Medios de pago internacionales"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Medios de pago internacionales]]"
autores: []
obras: []
relacionados: ["transferencia-internacional-swift", "banco-corresponsal", "verificacion-del-beneficiario-antes-de-pagar", "control-interno"]
sinonimos: ["codigo swift", "codigo bic", "numero iban", "identificador bancario internacional"]
fuentes: []
tags: [biblioteca, medios-de-pago-internacionales]
---
# Códigos SWIFT/BIC e IBAN

## En una frase
Identificadores estandarizados que señalan con precisión el banco receptor y la cuenta bancaria de destino en transferencias internacionales.

## Explicación
Para dirigir correctamente una transferencia internacional se emplean dos códigos con funciones distintas. El código BIC (Business Identifier Code), conocido habitualmente como código SWIFT y definido por el estándar ISO 9362, identifica a la institución financiera y, opcionalmente, a una sucursal específica mediante 8 u 11 caracteres alfanuméricos que indican banco, país, ciudad y oficina. El IBAN (International Bank Account Number, estándar ISO 13616) identifica una cuenta bancaria individual e integra el código de país, dígitos de verificación y el número de cuenta local. El IBAN es habitual en Europa y diversos países de Medio Oriente y otras regiones, mientras que destinos como Estados Unidos o China emplean otros sistemas de número de cuenta y código de ruteo. Un error en cualquiera de estos códigos puede provocar rechazos, demoras o cargos adicionales por corrección.

## Ejemplo
Supongamos que una importadora de maquinaria agrícola en Santa Cruz paga 20.000 euros a un fabricante en Alemania. En la instrucción bancaria registra el BIC de 8 caracteres del banco alemán y el IBAN de 22 caracteres del proveedor. Si uno de los dígitos del IBAN se teclea mal, el dígito de verificación permite detectar el fallo antes de despachar el pago.

## Para su negocio
Facilita revisar con rigor las facturas proforma antes de autorizar pagos al exterior. Distinguir qué identificador corresponde al banco y cuál a la cuenta evita devoluciones, retrasos en embarques y comisiones innecesarias por enmiendas.

## Relacionados
[[Transferencia internacional SWIFT]] · [[Banco corresponsal]] · [[Verificación del beneficiario antes de pagar]] · [[Control interno]]
