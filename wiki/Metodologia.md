---
type: concepto
status: activo
created: 2026-12-04
tags: [metodologia, transparencia]
---
# Metodología de MORBEX (v2026.12.04)

> Cada número del reporte sale de este procedimiento. Código: `code/src/morbex/`. Versión de reglas: `2026.12.05-1` (va en cada manifiesto de auditoría).

## 1. Dólar oficial (TCO)
- **Fuente:** CSV público del Banco Central de Bolivia, con la serie desde el 26-jun-2026 (`fuentes/bcb.py`).
- **Qué es:** según la RD 142/2026, la **mediana ponderada por monto** de las compras de USD de los bancos a sus clientes (sin operaciones entre bancos), publicada cada día hábil a las 23:30 ([[Bolivia - contexto cambiario]]). MORBEX **no lo recalcula**: usa el valor publicado. Rige en la fecha de **vigencia** (si cae en fin de semana, cubre varios días).
- **TCO por banco:** el que el BCB reporta para cada banco. **Es una referencia observada de sus compras de USD, no una cotización a la que un cliente pueda comprar.** Solo se muestran los bancos con ≥ 5 operaciones y ≥ USD 10.000 ese día.
- **Verificación independiente (`verificacion.py`):** MORBEX recalcula el TCO cada día con todas las operaciones del CSV: **promedio ponderado** por monto hasta el corte del 24-sep-2026 (RD 88/2026) y **mediana ponderada** desde el 25-sep (RD 142/2026), redondeando 0,005 hacia arriba como el BCB. Coincidió en los 112 días del régimen. Si un día no coincide, aparece en "Para revisar"; si coincide, el reporte lo dice ("✔ Verificado").

## 2. Referencia P2P (USDT/BOB)
- **Fuente:** API pública de CriptoYa: el mejor precio por plataforma para **comprar 1.000 USDT** (`fuentes/p2p.py`).
- **Cálculo:** **mediana simple** entre plataformas válidas, más el rango (mín. y máx.) y el número de plataformas.
- **Exclusiones (informadas, nunca silenciosas):** cotizaciones con más de 2 h de antigüedad, precios no positivos o inválidos, y plataformas a más de 5 % de la mediana. Con menos de 3 plataformas válidas, se muestra "no disponible".
- **Límite:** son **anuncios, no transacciones**. La brecha P2P vs oficial compara dos fuentes con mecanismos distintos.

## 3. Métricas del oficial (`metricas.py`)
- Variación vs el corte anterior, a 7 y a 30 publicaciones, y desde el inicio del régimen.
- "Cambio típico" = desviación estándar de los cambios % entre publicaciones (no por día calendario).
- Racha = publicaciones seguidas en la misma dirección. "Inusual" = z-score ≥ 2 frente a los 30 cambios previos.

## 4. Calculadora (`calculadora.py`)
- Oficial y bancos: `monto USD × tasa`.
- P2P: `monto USD × 1 (USD = USDT) × tasa × (1 + 0,5 %) + 0 Bs fijos`. La comisión supuesta se puede ajustar.
- Es una **estimación informativa**: no garantiza precio ni disponibilidad.

## 5. Chequeos (`calidad.py`). Marcan, no borran
Dato vencido · salto del TCO > 3 % · brecha P2P > 15 % · huecos de más de 4 días o fechas duplicadas · total ≠ suma por banco · TCO fuera del rango de bancos · CSV más de 10 % más chico que el día anterior.

## 6. Auditoría (`auditoria.py`)
Cada envío deja `code/historial/auditoria/AAAA-MM-DD.json` con: horas (UTC y Bolivia), versión del código y de las reglas, URL y sha256 del CSV del BCB, respuesta P2P cruda (solo precios), números publicados y resultado de los chequeos. El reporte termina con **Auditoría #xxxxxxxx** (huella del manifiesto).

## 7. Lo que MORBEX NO hace
No predice el tipo de cambio. No recomienda comprar, vender ni esperar (un test lo hace cumplir). No infiere causas. La "línea de lectura" la generan reglas, no una IA.

Relacionado: [[Fuentes de datos]] · [[Riesgos y legal]] · [[debates/2026-12-04 Claude vs Codex - calculadora validaciones]]
