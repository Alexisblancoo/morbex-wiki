---
type: debate
status: decidido
created: 2026-12-07
tags: [diseno, web, guia-de-estilos]
---
# Guía de estilos, Notion y shadcn
← [[Backlog]] · [[Espacio de diseño]] · [[2026-12-06 Analisis de competidores y lo que se adapto]]

El fundador trajo un método de trabajo de un video:
1. referencias;
2. guía de estilos;
3. componentes atómicos con shadcn;
4. ver un artefacto antes de implementar, con preguntas para cerrar dudas.

Como referencia propuso el minimalismo de Notion. Pidió adaptarlo sin cambiar mucho la página.

## Lo que dijeron las 3 IAs
| Tema | Codex | DeepSeek | Gemini |
|---|---|---|---|
| ¿shadcn ahora? | No: suma Tailwind y una segunda forma de dar estilos | No: sus radios de 8–12 px y sus sombras apagan el grabado; Tailwind ya está instalado y sin usar | No: hay riesgo de que la web parezca un SaaS genérico |
| Alternativa | Componentes propios sobre `morbex.css` | Lo mismo, más Radix sin estilos solo si hace falta un comportamiento difícil | Lo mismo |
| Radios de Notion | 4 px en controles, 6 px en contenedores | 2–3 px | 4 px y 6 px, nunca cápsula |
| Qué no tomar | Superficies uniformes, grises de interfaz | Tarjetas con sombra, íconos decorativos, acciones que solo aparecen al pasar el mouse | La sans genérica, los fondos «de oficina», los dibujos tipo garabato |
| Artefacto | Mockup estático de una pantalla real | Una ruta que use el CSS real, revisada a 390 y 1440 px | Una ruta `/design-system` con todos los componentes |

## Veredicto
- **shadcn queda para después.** Los componentes son propios y siguen en `morbex.css`. Las tres IAs coinciden.
- **Radios:** 4 px en controles y 6 px en paneles, como propuesta para aprobar. Hoy van de 2 a 5 px, sin regla.
- **Guía:** `code/webapp/DESIGN.md`, con principios, referencias, color, tipografía, espacios, movimiento, 14 componentes, decisiones, cómo se trabaja un cambio y la lista de revisión.
- **Artefacto:** la página `/guia`, que no figura en el menú. Usa el CSS real y muestra los componentes en dos columnas, «Hoy» y «Propuesta (Notion)».
- **El método queda así:** referencias → `DESIGN.md` → `/guia` → el fundador aprueba → un componente por commit.

## También en esta sesión
- **El gráfico del dólar ahora se explica solo.** Tiene ejes de precio y de meses, la etiqueta «hoy» y debajo **«Qué dice este gráfico»**, con 4 frases que calcula Python: cuánto subió, cuánto cuesta hoy una factura de USD 1.000 frente a junio, el máximo y el mínimo, y cómo se movió en las últimas 30 publicaciones.
- **Videos de Pasho (curso de IA):** resumen en [[Videos de Pasho - curso IA]].

## Preguntas para cerrar la guía
Se le hicieron al fundador al cerrar la sesión. Las respuestas se anotan en `DESIGN.md`.
- Esquinas: **quedan como hoy (2 a 5 px)**. El fundador vio la propuesta de Notion en `/guia` y no la eligió.
- Azul: solo el dato de hoy, «Verificado» y el foco.
- Pinturas en el celular: recortadas al detalle y más bajitas (46 % y 40 % de la pantalla).
- Lo primero que se ve: la frase y la pintura; el dólar va justo debajo.

## Segunda ronda (7/12): secciones, gráfico y estados vacíos
Codex, DeepSeek y Gemini, sobre «Lo que MORBEX promete», «Para quién es MORBEX», el gráfico y los estados de carga.

**En qué coincidieron las tres:**
- Conservar la matriz de puntos y agregar líneas guía horizontales en cada Bs, la etiqueta del valor de hoy y la lectura al pasar el mouse o el dedo.
- Que la retícula no cruce el texto.
- Que cada promesa muestre su prueba.
- Que cada comando muestre su resultado real.
- Que nunca haya una pantalla muda: decir qué pasó, mostrar el último dato y ofrecer «Reintentar».

**Lo que se hizo:**
- **Gráfico:**
  - líneas guía punteadas en Bs 10, 11, 12 y 13, alineadas exactamente con su etiqueta;
  - «Bs 12,09» en azul junto a la columna de hoy;
  - al pasar el mouse o el dedo, una línea arriba del gráfico dice la fecha y el precio («18 de septiembre: Bs 10,01»), y la columna se pinta de azul;
  - una frase nueva sobre la caída del 9 al 17 de septiembre, de Bs 12,64 a Bs 9,83, y su recuperación el 23;
  - en el celular, letras más grandes y menos relleno.
- **«Lo que MORBEX promete»:** cada promesa tiene una línea de prueba con un enlace: la fecha del BCB y Metodología; «Sí / No» y Términos; las operaciones recalculadas hoy y Transparencia. La retícula ya no cruza los textos.
- **«Para quién es MORBEX»:** cada caso trae una tarjeta con el comando y la respuesta real del bot (la calcula Python) y el enlace «Probarlo en la calculadora».
- **Sin datos:** el componente `SinDatos` en `/mercado` y `/estado` dice qué no se pudo consultar, muestra el último dólar verificado y tiene un botón «Reintentar».

**Lo que no se tomó:**
- La numeración 01/02/03: las promesas no son pasos en orden.
- Las etiquetas en mayúsculas en mono: van contra la guía.
- Cambiar la matriz por otro tipo de gráfico.
