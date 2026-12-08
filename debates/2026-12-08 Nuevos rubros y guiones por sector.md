---
type: debate
status: decidido
created: 2026-12-08
tags: [debate, sectores, web, bot]
---
# Nuevos rubros y guiones por sector

Sigue a [[2026-12-08 Cierre con Caravaggio y arquitectura de la portada]] y a [[2026-12-06 Sectores de MORBEX]].

## Pregunta
El fundador pidió más rubros (farmacias, dentistas), mejorar agro, guiones más simples y mejores animaciones en /sectores.

## Qué dijo cada IA
| Rubro | Codex | DeepSeek | Gemini |
|---|---|---|---|
| Celulares y tecnología | 1.º | No (margen fino, informalidad) | 1.º |
| Dentistas y laboratorios | 2.º | 1.º | 3.º |
| Llantas y neumáticos | 3.º | 3.º | 2.º |
| Farmacias | **No ahora** | Sí, con cuidado | **No ahora** |

Vibe no respondió (no pudo leer el archivo del prompt por la codificación).

## Veredicto (Claude Code)
- **Se suman:** dentistas y laboratorios dentales, llantas y neumáticos, celulares y tecnología (2 de 3 IAs a favor de cada uno).
- **Farmacias queda en evaluación:** AGEMED regula los precios de muchos medicamentos y el rubro maneja datos sensibles; MORBEX no debe parecer que fija precios de venta.
- **Dentistas:** solo costos de insumos. La pregunta frecuente es «¿Tengo que cargar datos de mis pacientes?» → «No, nunca». Una prueba lo asegura.
- **Agro:** campañas de verano e invierno (soya, maíz, sorgo, trigo), cobro a la cosecha en bolivianos o en grano, el grano no es efectivo hasta que se vende, y «no pronostica el dólar ni el precio de la soya».
- **Guion fijo en todos los rubros:** «Si usted…, MORBEX calcula con el dólar de hoy…, así…». Va arriba de cada ficha en la web y en el bot. Una prueba exige el formato.
- **Animaciones** (valores de Emil Kowalski, skill improve-animations): una línea «Paga en dólares → Cobra en bolivianos» que se traza al aparecer el rubro y muestra el tiempo de espera del cobro; la respuesta del bot entra fila por fila (70 ms entre filas, ease-out fuerte). Todo quieto con «Pausar movimiento».
- **Portada:** debajo de «Para quién es MORBEX», enlaces directos a cada rubro.
