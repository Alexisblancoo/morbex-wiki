---
type: concepto
status: borrador
created: 2026-12-04
tags: [datos, bolivia]
---
# Fuentes de datos (Bolivia)

| Fuente | Qué da | Cómo se obtiene | Riesgo | Prioridad |
|---|---|---|---|---|
| **BCB**: bcb.gob.bo | ✅ **Verificado 2026-12-04**: TCO diario **por banco** + cada operación (TC, nº, monto USD) desde el 26-jun-2026 | CSV público: `https://www.bcb.gob.bo/bcb_tco_publico_descargar_csv.php?desde=AAAA-MM-DD&hasta=AAAA-MM-DD`. Ya implementado en `code/src/morbex/fuentes/bcb.py` | Bajo. Es dato público oficial | **1 ✅** |
| **CriptoYa** (USDT/BOB, 8–9 plataformas P2P) | ✅ **Implementado 2026-12-04**: mejor precio para comprar/vender 1.000 USDT por plataforma | API pública documentada para Bolivia: `https://criptoya.com/api/USDT/BOB/1000` (120 req/min). En `code/src/morbex/fuentes/p2p.py` | Medio: no publica términos de uso → escribir a contacto@criptoya.com antes de cobrar | **1 ✅** |
| Binance P2P (directo) | Anuncios USDT/BOB | Endpoint web no documentado | Medio/alto: no es API oficial | respaldo (no usado) |
| Otros P2P (Bybit, El Dorado, AirTM) | Para una mediana más robusta | Por investigar | Medio | 2 |
| Tarifario de bancos (Unión, FIE, BNB…) | Tipo de cambio real de compra y venta por banco | Webs de los bancos | Medio (scraping) | 2 |
| INE Bolivia | Inflación, comercio exterior | CSV/Excel | Bajo | 3 |
| Prensa (El Deber, Red Uno, Los Tiempos) | Noticias para dar contexto | RSS / web | Bajo, solo con cita y enlace | 3 |

## Reglas
- Cada dato se guarda con **fuente, URL y fecha y hora de captura**.
- Si una fuente falla, el bot **no inventa**: publica "dato no disponible".
- Revisar los términos de uso de cada fuente antes de cobrar → tarea en [[Backlog]].

Relacionado: [[Bolivia - contexto cambiario]] · [[Arquitectura]]
