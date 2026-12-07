---
type: debate
status: decidido
created: 2026-12-07
tags: [diseno, web, pinturas, animacion]
---
# Pinturas nuevas y movimiento japonés
← [[Backlog]] · [[Espacio de diseño]] · [[2026-12-07 Guia de estilos, Notion y shadcn]]

**El pedido:** las últimas 3 pinturas de la portada no convencían al fundador. Quería animaciones y diseño tomados de sitios editoriales japoneses (Shibuya Yoichi y galerías como MUUUUU.ORG o Siiimple, que encontró con Perplexity).

**Cómo se decidió:** con el grill-me de Matt Pocock, en rondas de preguntas con botones. Codex, DeepSeek y Gemini investigaron primero y después revisaron el plan completo.

## Lo que dijeron las 3 IAs
| Tema | Codex | DeepSeek | Gemini |
|---|---|---|---|
| Pinturas | Mezclar con ukiyo-e, pero solo de comercio real | Igual; avisó que no hay un ukiyo-e canónico del mercado de arroz de Dojima | Solo europeas |
| Cinta que corre | Necesita un control de pausa visible y con teclado (WCAG 2.2.2) | Pausar solo al pasar el mouse no sirve en el celular: hace falta un botón real | Igual, y animarla solo con `transform` |
| Revelado de títulos | Sí, solo en los títulos | Sí | Quitarlo, por el peso en celulares baratos |
| Tercera ficha | *El fabricante de balanzas* (Moreau) | Una «prijscourant» de Ámsterdam | Jost Amman, *El mercader* |

## Lo que decidió el fundador
- **Portada:** Stasiak no se toca.
- **Fichas de la Biblioteca:** Hokusai, *Tienda Mitsui en Surugachō* (hacia 1830, The Met), reemplaza a Reymerswaele junto a «Partida doble». Esa tienda vendía desde 1683 al contado y a precio fijo. La tercera ficha es «Listas de precios en dos monedas», con la *Pryscourant der Actien* (Ámsterdam, 1720, Rijksmuseum). Cada ficha tiene un enlace a su calculadora.
- **Lámina III, «Dos mercados»:** reemplaza a *El festín de Baltasar*. La pintura de De Witte (Bolsa de Ámsterdam, 1653) cambia a la de Sadahide (Yokohama, 1861) mientras se leen tres pasos: Ámsterdam, Yokohama y Santa Cruz hoy. En el celular las dos pinturas van una debajo de otra.
- **Cierre:** Rembrandt se queda.
- **Cinta de datos debajo de la portada:** solo datos verificados (BCB, operaciones recalculadas, P2P, brecha y diésel). Tiene un botón «Pausar cinta» y también se pausa al tocarla.
- **Texto vertical:** solo «Lámina N · año». Sin letras japonesas.
- **Movimiento:** los títulos de sección suben desde una máscara y los filetes se dibujan. La animación es media y se apaga con «Pausar movimiento».

## Cambios técnicos
- `web/generar.py` agrega el diésel vigente (`DIESEL`) y la tercera ficha.
- La lámina de «Dos mercados» cambia según el paso que está más cerca del centro de la pantalla. Se probó con un `IntersectionObserver` y no respondió en el navegador de pruebas, así que se reemplazó.
- La caja «Sin datos» tenía una barra gruesa a un costado, que la guía no permite. Ahora lleva un borde parejo de 1 px.
- Se borraron las dos imágenes que ya no se usan en la web.

Todo quedó anotado en `code/webapp/DESIGN.md`, sección 12.

## Corrección del fundador (misma noche)
- **Texto de las dos pinturas:** era una lección de historia y casi no hablaba de MORBEX. Codex, DeepSeek y Gemini coincidieron en hablar del problema del comerciante. Quedó la mezcla de las tres: *«Usted paga en dólares y vende en bolivianos»*, con tres pasos (su proveedor cobra en dólares, el costo cambia con el dólar y MORBEX se lo dice antes de pagar). El costo de USD 1.000 al dólar oficial lo calcula Python (`COSTO_1000`).
- **Biblioteca:** salen Massys y la *Pryscourant*. Vuelve Reymerswaele con «Partida doble». Hokusai se queda con «Listas de precios en dos monedas», ahora con una trama fina de 3 tonos y la pintura completa.
- **Portada:** se quitó «Lámina I» del borde.
- **Texto encimado:** en la pantalla del fundador, la lámina fija tapaba «Lo que MORBEX promete». No se pudo reproducir en la de pruebas. Igual la sección lleva ahora `overflow: clip`, que recorta sin romper el efecto fijo.

## Ronda 3: vuelve el Festín y mejoras de experiencia
- **El fundador aclaró** que la pintura que quería conservar era *El festín de Baltasar*, con su apartado «Contado, pesado y hallado falto». Volvió en su lugar y reemplaza a la sección de De Witte y Sadahide. Las tres IAs coincidieron en no poner dos secciones de noche seguidas.
- **¿Eliminar a Reymerswaele?** Codex dijo que no, porque equilibra la Biblioteca. DeepSeek también dijo que no: es el contraste perfecto («cobran sin mostrar la cuenta»). Gemini dijo que sí, porque suena a fiscalización. El fundador eligió dejarla con una cartela mejor.
- **Se quitó «Dominio público» de todas las cartelas.** La atribución general sigue en el pie del sitio y en los Términos.
- **Mejoras de experiencia**, entre las que más repitieron las tres IAs, el fundador eligió dos:
  - el número en la portada: «Hoy, pagar USD 1.000 cuesta Bs 12.090», con el botón «Calcular mi pago»;
  - «Verificado hoy» justo debajo de la cifra del dólar.
- **Ideas que quedaron para después:**
  - una versión más liviana de las pinturas para el celular, con texto base de 16 px;
  - que las calculadoras muestren el resultado mientras se escribe;
  - subir el bot y los casos reales antes de la metodología, como propuso Gemini.

## Ronda 4: el Festín solo y el cierre de la vela
- **El Festín:** el fundador lo recordaba más chico y con márgenes. Va solo, sin texto y sin «Lámina III».
- **La línea del costo de USD 1.000** salió de la portada.
- **El cierre**, rediseñado por Codex, DeepSeek y Gemini, con veredicto de Claude:
  - El Rembrandt va enmarcado como lámina de museo.
  - Sale la lupa: Codex y Gemini coincidieron en que no funciona en el celular y distrae.
  - Se tomó el momento de DeepSeek, **«la vela prende»**: la pintura arranca en penumbra y la luz se abre desde la llama, una sola vez.
  - Se mantienen el título «Mire los números antes de moverse.» y la cita de Quevedo.
  - El botón ahora es «Calcular mi pago», con el aviso de que el bot es por invitación.

## Seguimiento
- [[debates/2026-12-07 Imagen del cierre y revision de mejoras]]: se queda Rembrandt en el cierre; la web ya no dice «hoy» con un dato vencido.
