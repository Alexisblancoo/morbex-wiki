---
type: debate
status: decidido
created: 2026-12-07
tags: [web, diseno, rea]
---
# Biblioteca sin pinturas: REA de Hermes y Basis, y consenso de las 3 IAs

**Pedido del fundador:** quitar las pinturas de Reymerswaele y Hokusai, porque no le gustaba ese sector. Antes de rediseñarlo había que analizar hermesagent.com y getbasis.ai con REA, y que las tres IAs debatieran hasta ponerse de acuerdo.

**Fuente:** [[raw/2026-12-07 REA hermesagent y getbasis]]. Lo más llamativo: Basis usa casi la misma paleta y las mismas letras que MORBEX, y pone a Pacioli en su pie de página.

## Ronda 1 (cada una propuso por su cuenta)
- **Codex** (gpt-6-luna, esfuerzo alto): dos preguntas del negocio, una salida a `/aprende` y una línea que se dibuja.
- **DeepSeek**: «920 fichas. Una abierta.»: una sola ficha y tres áreas debajo. Avisó que la página decía «casi 800».
- **Gemini**: dos tarjetas con números de ficha, enlace a la calculadora y un rayado de 4 px que corre en bucle.

## Ronda 2 (consenso)
- **Una ficha abierta**, sin tarjetas gemelas: lo firmaron las tres.
- **Datos reales** contados por el código, nunca escritos a mano.
- **Sin animación en bucle**: lo vetaron DeepSeek y Gemini, y Codex quería cero movimiento. Queda el filete que se dibuja una sola vez.
- **Dos salidas**, el bot y la calculadora: DeepSeek y Gemini a favor, Codex prefería solo el bot.
- **Vetos**: números de ficha inventados (DeepSeek) y la banda animada (Codex y Gemini).

## Veredicto de Claude
En lo que no hubo unanimidad:
- **Título** «920 fichas. Una abierta.», la propuesta de DeepSeek y Gemini.
- **Ficha** «Partida doble», la que eligieron Codex y DeepSeek. El texto sale de la ficha real de la Biblioteca.
- **Salidas** `/aprende partida doble` y «Calcular mi caja».
- **Conteo**: el real es de 50 áreas, no 53; el error estaba en el mensaje que Claude les pasó a las IAs.

## Acciones
- [x] Implementado en la web (ver la sección 15 de `DESIGN.md`).
- [x] Festín: vuelve su primer texto, elegido por el fundador.
