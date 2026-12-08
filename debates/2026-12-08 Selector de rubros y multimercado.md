---
type: debate
status: decidido
created: 2026-12-08
tags: [debate, sectores, web, ux, multimercado]
---
# Selector de rubros y multimercado

Sigue a [[2026-12-08 Arquitectura, agro y salud con 7 IAs]].

## Pedido
/sectores más intuitiva (elegir el rubro directo), quitar la lista de rubros que se repetía y adaptar MORBEX al multimercado.

## El duplicado
La tabla de rubros («Cómo elegimos cada rubro») y el índice de enlaces justo debajo listaban los mismos 7 rubros: cada rubro aparecía dos veces seguidas.

## Qué propusieron (Codex alto, Gemini Neon alto, Nemotron Ultra alto, GLM, MiMo; DeepSeek no acepta «xhigh»)
- 5/5: elegir arriba y mostrar una ficha a la vez, con la URL #rubro.
- Codex: enlaces con `aria-current`, no pestañas ARIA. GLM: cuadrícula de 2 columnas en celular. MiMo: «Elegir otro rubro» al final de cada ficha. Gemini: `<select>` en celular (descartado: esconde las opciones).

## Veredicto e implementación
- Selector «Elija su rubro» bajo la bajada: 8 tarjetas con nombre y un lema corto (4 columnas en compu, 2 en celular, 1 en pantallas muy angostas). Una sola ficha visible; sin JavaScript se ven todas.
- Se quitaron la tabla y el índice: queda una sola lista.
- Llegar con `/sectores#llantas` abre esa ficha justo bajo la cabecera fija.
- Revisión de Codex, 4 errores corregidos: hash mal formado (`#%`), foco al título de la ficha para el lector de pantalla, «Elegir otro rubro» sin borrar el rubro de la URL, botón Atrás con `pushState`/`popstate`.
- Entrada de la ficha: 240 ms, cubic-bezier(0.23, 1, 0.32, 1); quieta con «Pausar movimiento».
- Guiones reescritos más cortos (máx. ~35 palabras, con test).
- **Multimercado** como octavo rubro (supermercados de barrio, minimarkets, mayoristas de abarrotes): el riesgo es que la distribuidora sube su lista con el dólar y en el estante sigue el precio viejo. MORBEX no ve listas de nadie; con /producto avisa qué productos quedaron bajo el margen. Los comandos del ejemplo los calcula el bot (test).
