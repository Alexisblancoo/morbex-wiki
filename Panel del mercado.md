---
type: moc
status: activo
created: 2026-12-05
tags: [moc, mercado]
cssclasses: [page-blueprint, pen-white]
---
# Panel del mercado
Una nota por día en `mercado/AAAA/`. **La escribe MORBEX sola** cada vez que el bot refresca los datos, mientras la PC está prendida. También se puede forzar con `uv run morbex obsidian`. ← [[Atlas]]

![[Mercado.base#Últimos días]]

## Días con brecha P2P mayor a 1 %
![[Mercado.base#Días con brecha mayor a 1 %]]

## Por mes
[[Mercado por mes]]: un índice por mes, con enlace a cada día.

## Qué significa cada columna
- **Oficial:** el tipo de cambio oficial (TCO) del BCB que rige ese día.
- **Var. %:** cambio frente a la publicación anterior.
- **P2P:** la mediana de lo que cuesta comprar USDT en plataformas P2P (CriptoYa).
- **Brecha:** cuánto más caro está el P2P que el oficial.
- **Verificado:** MORBEX recalculó el oficial con las operaciones del BCB y coincide.
- **Banco top %:** cuánto pesó el banco con más volumen ese día (ver [[Auditoria de datos BCB - Benford y concentracion]]).

Los gráficos de la evolución los manda el bot: `/grafico`.
