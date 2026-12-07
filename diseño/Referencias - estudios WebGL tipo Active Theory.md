---
type: fuente
status: activo
created: 2026-12-06
tags: [diseno, referencias, web, animacion]
---
# Referencias: estudios WebGL tipo Active Theory
← [[Espacio de diseño]] · [[Bibliotecas de animación]] · [[Diseño anti-slop - reglas MORBEX]]

Investigación del 6 de diciembre de 2026, a pedido del fundador: sitios con el nivel de **activetheory.net**. Un subagente de Claude abrió cada dirección. Las marcadas con (*) no se pudieron comprobar del todo.

## Los 24 sitios
| Sitio | Estudio | Qué destaca | Qué le sirve a MORBEX |
|---|---|---|---|
| [activetheory.net](https://activetheory.net) | Active Theory | WebGL en tiempo real, transiciones entre escenas (*) | El techo de ambición, no el modelo de rendimiento |
| [lusion.co](https://lusion.co) | Lusion | three.js, shaders y física; sitio del año Awwwards 2023 | Un 3D que convive con texto legible |
| [igloo.inc](https://igloo.inc) | abeto + Bureaux | 3D, scroll infinito, transiciones de cine | Cambios de sección como en una película |
| [bruno-simon.com](https://bruno-simon.com) | Bruno Simon | Un mundo three.js que se maneja como un juego; código MIT | Aprender three.js con código abierto |
| [immersive-g.com](https://immersive-g.com) | Immersive Garden | Lujo y cultura (Cartier, Dior) | Tono de museo, lujo sobrio |
| [14islands.com](https://14islands.com) | 14islands | Webs de producto fintech | Fintech con oficio sin perder lo claro |
| [unseen.co](https://unseen.co) | Unseen | Motion y WebGL de marca | Ver BlueYard abajo |
| [basement.studio](https://basement.studio) | basement | Next.js y 3D; coautores de la fuente Geist | Mismo stack y misma fuente que MORBEX |
| [obys.agency](https://obys.agency) | Obys | Tipografía que se mueve, textos que se revelan (*) | Titulares serif que aparecen línea por línea |
| [exoape.com](https://exoape.com) | Exo Ape | Transiciones de imagen y scroll suave (*) | Galería con paso entre páginas |
| [locomotive.ca](https://locomotive.ca) | Locomotive | Autores de Locomotive Scroll | Scroll suave y parallax |
| [resn.co.nz](https://resn.co.nz) | Resn | Campañas experimentales (*) | Ideas, no patrones |
| [dogstudio.co](https://dogstudio.co) | Dogstudio (DEPT) | Clientes de museo (MSI Chicago) | Cómo se trabaja con museos |
| [landonorris.com](https://landonorris.com) | OFF+BRAND | Motion y WebGL de ritmo editorial | Ritmo de alto nivel |
| [Shopify Renaissance Edition](https://shopify.com/editions/winter2026) | Shopify | **Pinturas renacentistas en WebGL sobre 150 novedades de producto** | **La más cercana a MORBEX:** pintura clásica con mucha información |
| [houseofhoney.com](https://houseofhoney.com) | E. Lunardi, E. Landaluce | Editorial y microinteracciones, sin WebGL pesado | Elegancia sin gastar el celular |
| [blueyard.com](https://blueyard.com) | Unseen | Fluido WebGL al pasar el cursor | Una firma de inversión con oficio |
| [jeton.com](https://jeton.com) | Bürocratik | El scroll transforma la vista de escritorio en celular | Contar el producto con el scroll |
| [bfcm.stripe.com](https://bfcm.stripe.com) | Stripe | Datos en vivo con estética de instrumento | Datos vivos que se ven confiables |
| [stripe.press](https://stripe.press) | Stripe | Libros con hover 3D | **El tono más afín: editorial y finanzas** |
| [mercury.com](https://mercury.com) | Mercury | Banca clara, avisos legales en línea | La claridad mínima que no se puede perder |
| [xapobank.com](https://xapobank.com) | Xapo | Cursor WebGL en un banco | Un toque WebGL en un banco |
| [pudding.cool](https://pudding.cool) | The Pudding | Historias con datos guiadas por el scroll | Explicar el tipo de cambio paso a paso |
| [Magical Reflections](https://www.awwwards.com/sites/magical-reflections) | makemepulse + Alte Nationalgalerie | Una pintura de Hummel rehecha en WebGL, baja la calidad si el celular no da | **Antecedente directo: pintura clásica + WebGL** |

## Las 8 técnicas que sí sirven a MORBEX
1. **Scroll suave con Lenis** (MIT, pocos KB). Respeta «reducir movimiento». No en la calculadora.
2. **Titulares que aparecen por línea** con GSAP SplitText (gratis desde 2025, licencia de Webflow, no es código abierto). Por línea, no por letra.
3. **Shader de tinta que revela la pintura** con OGL (8 KB). Solo carga cuando la pintura entra en pantalla. Sin WebGL, queda la imagen fija.
4. **Zoom lento de la pintura al bajar** (ScrollTrigger o CSS `animation-timeline`).
5. **Paso entre páginas como salas de museo** con la View Transitions API, nativa del navegador (0 KB).
6. **Cifras que suben contando**, menos de 0,8 s y una sola vez: el número final ya está en la página.
7. **Lupa o cartela de museo al pasar el mouse** sobre la pintura (nada en el celular).
8. **Grano de papel fijo** (SVG o PNG chico), sin costo para el procesador.

## Las 5 que MORBEX evita
1. Mundos 3D completos: pesan cientos de KB y esconden el dato.
2. Pantalla de carga o botón «Entrar»: el usuario quiere ver el dólar ya.
3. Scroll secuestrado: rompe el control del usuario.
4. Glitch o distorsión sobre cifras: atenta contra «explica, no adivina».
5. Cursor propio que reemplaza al normal, y sonido.

## Galerías para seguir buscando
[Awwwards WebGL](https://www.awwwards.com/awwwards/collections/webgl/) · [Awwwards galerías de museo](https://www.awwwards.com/immersive-webgl-virtual-gallery-exhibition-collection.html) · [FWA](https://thefwa.com) · [CSS Design Awards](https://www.cssdesignawards.com) · [Siteinspire](https://www.siteinspire.com) · [Codrops](https://tympanus.net/codrops) · [Lusion Labs](https://labs.lusion.co) · [Blog de Stripe: el globo WebGL](https://stripe.com/blog/globe)

## Veredicto (Claude, con Codex, Gemini y DeepSeek)
Ya está hecho: cifras que suben contando, pintura que deriva, hoja que entra, botón de pausa. Lo siguiente que vale la pena, en este orden:
1. **Shader de tinta sobre el retrato de Pacioli** (OGL, una sola pintura, con imagen fija de respaldo).
2. **View Transitions** entre la portada, Mercado y Transparencia.
3. **Scroll suave con Lenis**, solo en la portada.
