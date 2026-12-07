---
type: moc
status: activo
created: 2026-12-05
tags: [moc, diseno, web]
cssclasses: [page-blueprint, pen-white]
---
# Espacio de diseño de MORBEX
← [[Atlas]] · moodboard: [[Moodboard.canvas]]

Aquí se diseña la **web de MORBEX** junto con el fundador, antes de pasarla a Figma y a código. **No se publica nada** sin su aprobación.

## Biblioteca y referencias (2026-12-06)
- **Biblioteca de diseño:** [[Mapa - Diseño gráfico]] (29 fichas: color, tipografía, duotono, grabado, imprenta, cartel), [[Mapa - Diseño web e interfaces]] (29: UX, sistemas de diseño, WCAG, Core Web Vitals, movimiento) y [[Mapa - Historia del arte y del diseño]] (26: de Gutenberg y Durero a Müller-Brockmann y Vignelli). Revisadas por Codex, que corrigió 8 errores.
- **Referencias:** [[Referencias - estudios WebGL tipo Active Theory]] (24 sitios verificados, técnicas que sirven y técnicas que no) y [[Referencias - carteles de la carpeta diseño]] (31 carteles del escritorio del fundador, agrupados por técnica, solo para estudio).

## Pintura principal de MORBEX (decisión del fundador, 2026-12-05)
![[attachments/diseno/obras/stasiak-senor-del-mundo.jpg|360]]
***Alegoría de Satanás (Señor del mundo)***, **Ludwik Stasiak**, hacia 1900. Óleo sobre lienzo, Museo Nacional de Cracovia. **Dominio público**: Stasiak murió en 1924. [Ficha en Commons](https://commons.wikimedia.org/wiki/File:Stasiak,_Ludwik_(1858-1924)_-_Alegory_of_Satan_(Lord_of_the_World)_-_MNK_II-b-3252_-_National_Museum_Krak%C3%B3w.jpg), en alta resolución (2982 × 4000). La encontró el fundador en el video «Si el Diablo existe, tiene esta cara», del canal @Etternitum.

**Por qué encaja con MORBEX:** no es un diablo con cuernos, es **el dinero con cara amable**. Sonríe con una moneda en la mano, lleva una **balanza** colgada del cuello, se sienta sobre un **trono hecho de monedas** y tiene a sus pies las calaveras, con coronas y cascos, de los que le creyeron. La lectura para MORBEX: **los números sonríen y prometen; MORBEX les quita la máscara** (ver [[Yukio Mishima - qué le aporta a MORBEX]]).

> [!warning] Riesgo a tener en cuenta (opinión de Claude)
> En Bolivia mucha gente es religiosa, y una figura de Satanás en la portada de un servicio financiero puede leerse como algo oscuro o poco serio. **Cómo bajar ese riesgo:**
> - usar la obra en plano detalle (la sonrisa con la moneda, la balanza, el trono de monedas) y no siempre la figura completa con alas;
> - acompañarla siempre de su lectura («el dinero que sonríe»);
> - probar la reacción con 3 a 5 comerciantes antes de publicarla.

## Prototipo de portada v3 (2026-12-05): movimiento
![[attachments/diseno/prototipo-portada-v3.jpg|420]]
Lo que se tomó de las referencias del fundador, adaptado a MORBEX (detalle en [[Referencias - Deskathon y Hermes]]): · [[Bibliotecas de animación]]
- **De Deskathon:**
  - la pintura principal «deriva» muy lento (26 s, de ida y vuelta);
  - las secciones de papel entran como una hoja que se apoya;
  - las respuestas del bot llegan fila por fila;
  - un cursor que parpadea mientras se «escribe» el comando;
  - el botón **Pausar movimiento**, que se recuerda en el navegador y respeta «reducir movimiento»;
  - láminas numeradas (Lámina I, II, III).
- **De Hermes:**
  - **comandos en pestañas** con la respuesta real del bot para 5 comandos;
  - un borde que recorre el botón principal;
  - un punto «en vivo» con la **cuenta regresiva al próximo reporte de las 8:07**;
  - **preguntas frecuentes** que se abren con animación.
- *El cambista* (que también usa Deskathon) se reemplazó por el **Retrato de Luca Pacioli** (1495), el padre de la partida doble, en un grabado nuevo de 5 tonos (`web/tramar.py`) que deja reconocer la pintura.
- Probado en el navegador: 61 cuadros por segundo con el movimiento encendido, todo visible al bajar y sin desborde en el celular.

## Prototipo de portada v2 (2026-12-05): anti-slop
- Se suma **una respuesta real del bot** como demostración del producto, la **retícula suiza visible** de 12 columnas, los bordes finos sin sombras, la monoespaciada solo para comandos y pasos, y la sección «Cómo sale cada número» en 4 pasos.
- Reglas: [[Diseño anti-slop - reglas MORBEX]]. Voz: [[Mentores literarios - la voz de MORBEX]].
![[attachments/diseno/prototipo-portada-v2.jpg|420]]

## Prototipo de portada v1 (2026-12-05)
![[attachments/diseno/prototipo-portada-v1.jpg|420]]
- Archivo: `code/web/index.html`, generado con `uv run python web/generar.py` a partir de los datos reales del BCB. **Es privado:** no está publicado y lleva `noindex`.
- Recorrido de la página:
  1. **B:** portada con Stasiak.
  2. **A:** el dólar del día como matriz de puntos (cada columna es una publicación del BCB y la última va en azul).
  3. **A:** los comandos con ejemplos reales, junto al *Cambista* tramado.
  4. **B:** «Contado, pesado y hallado falto», con *El festín de Baltasar*.
  5. **A:** las tres promesas.
  6. **B:** cierre.
- Para verlo: doble clic en `code/web/index.html`.
- Análisis del video de la pintura: [[Etternitum - Si el Diablo existe]].

## Dirección elegida: A + B (decisión del fundador)
- **A · Grabado:** blanco, grises cálidos y pinturas tramadas, para **todo lo que tenga números**.
- **B · Museo de noche:** fondo negro y pinturas a todo color en plano detalle, para **la portada, las historias y el cierre**. La portada abre con Stasiak.
- **Cómo se ve en video:** cartelas de museo en letra blanca sin serifa, zooms lentos y cortes al ritmo de la voz. Así lo hace Etternitum, según el análisis de Gemini.

## Material
- [[Referencia - Arteologos]]: la estética que le gusta al fundador.
- [[Obras de dominio público]]: 17 pinturas con licencia verificada y qué cuenta cada una del mundo financiero.
- Manual de la marca: `marca/MORBEX — Desglose visual del frontend.pdf`, con blanco y grises cálidos, el azul señal `#1F5BFF`, Geist con Source Serif 4 y pinturas tramadas a 1 bit.

## Dos direcciones para elegir
| | **A · Grabado** (la del manual) | **B · Museo de noche** (Arteologos) |
|---|---|---|
| Fondo | Blanco `#FFFFFF` y superficie cálida `#EEEDE9` | Casi negro `#0E0E0F` / `#1A1D1F` |
| Pinturas | Tramadas a 1 bit, papel y tinta | A todo color, en plano detalle |
| Acento | Azul señal `#1F5BFF` | Ocre y oro de las propias obras (`#836E53`, `#6E4F36`) + azul señal para los datos |
| Sensación | Precisa, editorial, confiable | Dramática, profunda, memorable |
| Riesgo | Puede verse fría | Los números se leen peor sobre fondo oscuro |

**Propuesta de Claude, a decidir por el fundador:** usar las dos. **A** para todo lo que tenga números (calculadoras, panel, tablas), porque ahí manda la legibilidad. **B** para lo que cuenta historias (portada, biblioteca, cierre), donde la pintura a todo color engancha.

## Paleta medida de las pinturas oscuras
La sacó el código de 8 obras (Martin, Cole, Goya, Cabanel, Massys, Retzsch):
![[attachments/diseno/paleta-obras-oscuras.png]]
`#2B261F` · `#836E53` · `#6E4F36` · `#1A1D1F` · `#4A463A` · `#472E23` · `#B9B4A9` · `#0E0E0F`

## Próximos pasos
1. ~~El fundador elige~~: elegida la **mezcla A + B**.
2. Claude arma la portada en **Figma**, que está conectado.
3. Se revisa y se pasa a código. La web queda privada hasta que el producto esté sólido.

## Lo que enseñan los videos (Gemini, 29 analizados, 2026-12-07)
Notas completas: [[Videos - Arteologos]] (15/15), [[Videos - 12358zzz]] (14/15) y [[Videos - Etternitum]] (pendientes; el video principal está en [[Etternitum - Si el Diablo existe]]).

Lo que se repite en casi todos:
1. **Negro profundo y claroscuro cálido** (ocres, tierra, un solo acento). *Ya lo usamos* en la portada y en el cierre con Rembrandt.
2. **Serif editorial blanca, frases cortas.** *Ya lo usamos* en titulares y citas.
3. **Ficha de museo mínima** («Título / Autor, año»), en una esquina y sin recuadro. *Ya lo usamos* en las cartelas.
4. **Zoom casi imperceptible** sobre el óleo. *En la web lo descartamos* (se traba en celulares baratos); sirve para videos y redes de MORBEX.
5. **Color puntual solo para alertas**: todo sobrio y un único color cuando algo pide atención. *Idea nueva*: aplicarlo al «🔎 Para revisar» y a las alertas de la web.
6. **Ficha bilateral**: el cuadro a la izquierda y la tesis financiera a la derecha. *Idea nueva*: así se pueden presentar las fichas de la Biblioteca en la web.
7. **Capítulos breves** que van de la excusa del dueño de la pyme («después ordeno mis números») a una acción concreta. *Idea nueva* para los textos del bot y de la web.
