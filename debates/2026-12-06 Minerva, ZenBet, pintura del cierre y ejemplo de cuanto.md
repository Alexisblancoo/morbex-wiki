---
type: debate
status: decidido
created: 2026-12-06
tags: [debate, estrategia, diseno, web]
---
# Minerva, ZenBet, la pintura del cierre y el ejemplo de /cuanto
Participantes: Claude (veredicto), Codex, Gemini (Neon) y DeepSeek. Pedido del fundador del 6 de diciembre de 2026.

## 1. ¿MORBEX le sirve a Minerva?
Minerva es otro proyecto del fundador: un sistema para gimnasios de Bolivia (socios, mensualidades, quién debe), en Next.js 16 + Supabase, en el Hito 1.
- **Codex:** compartir lo interno (registro de auditoría, monitoreo, cálculos), y como mucho un widget opcional del dólar. Nunca mezclar usuarios, datos ni marcas.
- **DeepSeek:** solo lo invisible, y copiado en cada repo, sin paquete común. Nada de widget: si el P2P falla, el gimnasio culpa a Minerva.
- **Gemini:** compartir el servidor y la librería de auditoría. El widget, solo cuando haya 10 gimnasios pagando que lo pidan.
- **Veredicto:** se comparten **el patrón del registro de auditoría, el servidor de Oracle y la forma de trabajar** (vault, agentes, tests). **No** se pone el dólar de MORBEX dentro de Minerva por ahora. Cada producto con su marca, sus datos y su repo.

## 2. ¿MORBEX le sirve a ZenBet?
ZenBet es una casa de apuestas de UFC (.NET 10 + React, ledger de doble partida, pagos QR, KYC). Su propia wiki dice que **la licencia en Bolivia no está verificada y es el bloqueador n.º 1**.
- **Las tres IAs dicen que no, por unanimidad.** Un banco hace debida diligencia reforzada sobre las apuestas; apostar es «una promesa de rentabilidad con otro nombre» (DeepSeek), y suma el riesgo de ludopatía.
- **Veredicto:** **separación total.** Ni marca, ni datos, ni servidor, ni repo, ni mención en la web de MORBEX. Lo único que se reutiliza es el conocimiento general (cómo se hace un ledger de doble partida o un registro de auditoría), reescrito en cada proyecto. Antes de seguir con ZenBet hace falta un abogado boliviano que confirme la licencia.

## 3. La pintura de «Mire los números antes de moverse»
- **Propuestas:** Rembrandt *La parábola del rico insensato* (las tres), Reymerswaele (Codex y Gemini; DeepSeek lo descartó porque se parece demasiado a *El cambista*), Vermeer *Mujer sosteniendo una balanza* y Bosch *La muerte del avaro* (DeepSeek), De La Tour *El pago de los impuestos* (Gemini).
- **Veredicto:** **Rembrandt, 1627, Gemäldegalerie de Berlín.** Un anciano con lentes acerca una moneda a la vela antes de guardarla: es literalmente «mirar los números antes de moverse». Su fondo negro se funde con la noche de la web.
- **Tratamiento:** recorte horizontal en el anciano, la vela, la bolsa y las monedas; bordes fundidos con la noche (máscara radial); **quieta, sin zoom** (pedido de las tres IAs); aparece con una sola transición; cartela de sala debajo, no encima. En la computadora, una **lupa** permite ver los detalles (las monedas, la balanza). En el celular manda la cartela.

## 4. Técnicas de landing aplicadas
| Técnica | Codex | Gemini | DeepSeek | Veredicto |
|---|---|---|---|---|
| (a) Titulares línea por línea | — | Sí | Sí | **Hecho**: cada línea sube 90 ms después de la anterior |
| (f) Lupa o cartela al pasar el cursor | Sí | Sí | Sí | **Hecho** en el Rembrandt |
| (h) Duotono tinta + azul | Sí | No | Solo secundarias | Para las imágenes del bot y del informe, no en la web |
| (g) Grano de papel | Sí | No | — | No por ahora |
| (c) View Transitions | — | Sí | No | No por ahora (soporte desigual) |
| (b) Zoom con scroll, (d) Lenis, (e) shader WebGL | No | No | No | Descartadas |

## 5. ¿/cuanto 8000 o /cuanto 1000?
- **Codex y DeepSeek:** quedarse con **8.000**, porque se parece a una importación chica y con 1.000 la diferencia (Bs 20) parece ruido. Sumar una línea «por cada USD 1.000».
- **Gemini:** **5.000**, que es un término medio.
- **Veredicto:** **8.000 + la línea «Por cada USD 1.000: Bs 12.090 al oficial (+20 Bs frente al precio anterior)»**, ya agregada en el bot y en la web. Así se ve el caso real y también la cuenta fácil.
