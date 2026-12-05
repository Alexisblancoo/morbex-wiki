---
type: concepto
status: borrador
created: 2026-12-05
tags: [importacion, tributos, calculadora]
---
# Importar a Bolivia: cómo estima MORBEX los tributos

Código: `code/src/morbex/importacion.py` · comando del bot: `/importar 8000 flete 600 arancel 15`

## Fórmula usada
- **CIF** = FOB + flete + seguro
- **GA** (gravamen arancelario) = CIF × alícuota. Depende de la partida arancelaria (fuentes: 0 % a 40 %). **Supuesto por defecto: 10 %** (visible en la respuesta).
- **ICE** = (CIF + GA) × alícuota (solo ciertos productos; por defecto 0).
- **IVA importación** = (CIF + GA + ICE) × **14,94 %** (tasa efectiva del 13 % "por dentro").
- Tributos a Bs con el **TCO vigente**. Seguro no indicado: **supuesto 2 % del FOB**.

## Fuentes y nivel de confianza
| Dato | Fuente | Confianza |
|---|---|---|
| IVA efectivo 14,94 % sobre CIF + GA | [boliviaimpuestos.com](https://boliviaimpuestos.com/impuestos-para-importacion-en-bolivia/amp/), [DS 24440 (OMC)](https://importlicensing.wto.org/sites/default/files/members/14/Decreto%20Supremo%20No.24440%20-%20R%C3%A9gimen%20Arancelario%20de%20Importaciones_13.12.1996.pdf), [DS 25870](https://www.lexivox.org//norms/BO-RE-DS25870.html) | media (fuentes antiguas o secundarias) |
| GA sobre CIF frontera (terrestre) o CIF aduana (aéreo) | [DS 22775](https://www.lexivox.org//norms/BO-RE-DS22775.html) (1991) | media |
| GA entre 5 % y 40 % según producto | [Stackry](https://www.stackry.com/duties-and-taxes/bolivia), [trade.gov](https://trade.gov/country-commercial-guides/bolivia-import-tariff) | media |
| Seguro 2 % del FOB si no se declara | **sin fuente boliviana verificada** (regla chilena análoga) | baja: es un supuesto editable |

## Pendiente
- [ ] Verificar en aduana.gob.bo las alícuotas vigentes y la regla de seguro presunto
- [ ] Otros cargos (verificación, CAINCO) no incluidos: confirmar si siguen vigentes
- [ ] Revisión por un despachante de aduana real antes de mostrarlo a clientes
