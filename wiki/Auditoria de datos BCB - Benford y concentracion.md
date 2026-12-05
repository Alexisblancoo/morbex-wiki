---
type: concepto
status: borrador
created: 2026-12-05
tags: [auditoria, datos, bcb, benford, tco]
---
# Auditoría de datos del BCB: Benford y concentración

Análisis **interno y exploratorio** (debate 007 con Codex: Benford no es un detector de fraude). Datos: tabla `tco_operacion` (CSV oficial del BCB agrupado por fecha, banco y tipo de cambio), 112 publicaciones del 26 jun al 4 dic 2026, 14 bancos, 12.872 grupos con monto positivo.

## 1. Ley de Benford (primer dígito)
| Dígito | Observado | Benford |
|---|---|---|
| 1 | 30,9 % | 30,1 % |
| 2 | 17,6 % | 17,6 % |
| 3 | 11,4 % | 12,5 % |
| 4 | 10,0 % | 9,7 % |
| 5 | **9,6 %** | 7,9 % |
| 6 | 5,7 % | 6,7 % |
| 7 | 5,4 % | 5,8 % |
| 8 | 4,4 % | 5,1 % |
| 9 | 5,2 % | 4,6 % |

- **MAD = 0,0073.** En la escala de Nigrini para el primer dígito esto es "conformidad aceptable" (0,006–0,012). El chi-cuadrado (105,9) sale significativo, como es habitual con miles de datos.
- **El exceso en el dígito 5** se explica de forma razonable por montos redondos (5.000, 50.000…). No sugiere ninguna anomalía.
- **Límites:** son sumas por grupo, no operaciones individuales, y hay montos redondeados y operaciones seleccionadas. Benford es solo una señal exploratoria de calidad de datos.

## 2. Concentración: pocas operaciones pueden fijar el oficial
Desde el 25 sep 2026 el TCO es la **mediana ponderada por monto** (RD 142/2026, ver [[Metodologia]]). Si un solo grupo (banco + tipo de cambio) supera el 50 % del volumen del día, **ese grupo fija por sí solo el TCO**.

| Indicador (112 días) | Resultado |
|---|---|
| Días en que **un solo grupo** pesó más del 50 % del volumen | **5** |
| Días en que **un solo banco** pesó más del 50 % | **12** |
| Participación mediana del banco con más volumen | 31 % |
| Bancos que más veces fueron el de mayor volumen | BISA (49 días), Ganadero (42), Mercantil Santa Cruz (14) |
| Mayor grupo registrado | BISA, 4 ago 2026: 2 operaciones a 12,035 por USD 99.999.970 (de USD 159,9 M del día) |

Nota: los conteos abarcan los 112 días. Antes del 25 sep la regla era el promedio ponderado (RD 88/2026): ahí un grupo dominante no fija el TCO exacto, pero lo arrastra hacia su precio.

## 3. Rarezas de formato
- **13 grupos con monto 0** que igual cuentan operaciones (19 operaciones en total). Puede ser el formato del BCB o montos menores al redondeo; queda por confirmar.

## Qué podría hacer MORBEX (pendiente de debate con Codex)
- Mostrar un indicador de **concentración del día**: "el banco con más volumen explicó el X % del monto". Ayuda a leer qué tan representativo es el oficial de ese día, sin acusar a nadie.
- Avisar en "Para revisar" cuando un solo grupo supere el 50 %.
