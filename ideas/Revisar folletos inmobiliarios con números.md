---
type: idea
status: activo
created: 2026-12-06
estado: hecha
revisar_desde: 2026-12-20
origen: "TikTok de un desarrollador inmobiliario de Santa Cruz (fundador); debatida con Codex, Gemini y DeepSeek"
tags: [idea, calculadora, inmobiliario]
---
# Revisar folletos inmobiliarios con números
Vuelve al [[Refrigerador de ideas]].

## El video
Un desarrollador de Santa Cruz compara dos formas de invertir USD 1.000.000 para vivir de alquileres:
1. **Comprar terreno y construir** unos 18 departamentos de 50 m². Calcula un ROI de **~5,04 % al año**.
2. **Comprar unos 31 departamentos en su proyecto** (Urubó). El precio está en bolivianos «a tipo de cambio 10»: Bs 7.660 el m², que «con el dólar a 12» son unos USD 640. Suma un «20 % de rendimiento como socio» y llega a un ROI de **~10 %**. Al final ofrece su proyecto, desde USD 500.000.

## Lo que el video no dice (las tres IAs coinciden)
- **Bruto contra neto:** los dos ROI son alquiler × 12 ÷ precio. No restan los meses sin inquilino, el mantenimiento, la administración, los impuestos ni los gastos de compra.
- **El 20 % no es alquiler:** es una promesa del desarrollador. Falta saber quién la garantiza, con qué contrato y qué pasa si la obra se atrasa.
- **Dos dólares en la misma cuenta:** el precio se fija «a 10» y se paga al dólar de hoy. Eso es justo lo que hace `/tc`.
- **Liquidez:** no dice qué tan fácil es vender 31 departamentos ni en cuánto tiempo.
- **Comparación desigual:** compara 18 departamentos en una zona «adecuada» contra 31 en una zona mejor, con alquileres distintos.

## Veredicto (Claude)
MORBEX **no evalúa proyectos ni dice qué conviene**. Le da a la persona las herramientas para hacer la cuenta ella misma. Ya está hecho, el 6 de diciembre de 2026:
- `/tc 7660 bs a 10`: el precio anunciado en dólares «a 10» frente a los dólares reales, al oficial y al P2P de hoy. Con los datos del video da **USD 633,58 al oficial**, un 17,3 % menos que los USD 766 anunciados.
- `/renta precio 32000 usd alquiler 3080 vacancia 8 gastos 10 impuestos 13 admin 5`: rendimiento bruto y neto con los supuestos que escribe el usuario. Si deja alguno vacío, la respuesta avisa que se tomó como 0 % y que casi nunca lo es.
- Al final, las preguntas que un folleto debería responder.

## Para más adelante
- Una **lista de control para folletos inmobiliarios**, descargable en PDF (idea de DeepSeek).
- Si alguna vez se publica, la sección inmobiliaria sigue siendo una **calculadora neutral**, nunca una vitrina de proyectos.
