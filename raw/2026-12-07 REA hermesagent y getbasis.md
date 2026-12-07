# REA (análisis en limpio, sin copiar código): hermesagent.com y getbasis.ai — 7/12/2026
Método: descarga del HTML y del CSS públicos y lectura de su estructura. No se ejecutó JavaScript ni se vio el render.
Cada hallazgo va marcado: [C] Comprobado (está en el HTML o el CSS), [S] Suposición (se infiere) o [N] No visto.

## Hermes Agent (Nous Research)
- [C] Next.js. Fuentes: EB Garamond (serif), Oswald (condensada), una "Rules" condensada propia y una mono. Colores: rojo #FB2C36 y azul #0000F2 como acentos sobre papel #FDFDFD y tinta #1A1A1A; amarillo #FFCD42.
- [C] Orden de la página:
  1. Portada «The Agent / That Grows / With You», con botones por sistema operativo (macOS, Linux, Windows) y una ilustración.
  2. Descargas.
  3. «Features»: 6 bloques. Cada uno lleva un título corto («Lives Everywhere», «Persistent Memory», «Focused Automation», «Tasks Multiplied», «Browse the Web», «Isolated Sandboxing»), una frase concreta con datos (por ejemplo, la lista de plataformas o «Five backends») y su propia ilustración en una figura de 320 px de alto.
  4. Preguntas frecuentes.
  5. Planes.
- [C] Movimiento:
  - parallax suave en las imágenes de las funciones (translate3d con tope de ±64 px, scale 1.22);
  - una capa de ruido con `mix-blend-mode: plus-lighter`;
  - un rayado que corre (`hatch-crawl`), activo solo con `motion-safe`;
  - un barrido en los botones;
  - imágenes con filtros grayscale y sepia (21 a 32 usos).
- [S] El rayado animado marca los estados de «trabajando o cargando». Las ilustraciones son láminas con textura de grabado o impresión.
- [N] Cómo se comportan las funciones en pantalla: si son pestañas, una lista o aparecen con el scroll.

## Basis (agentes de IA para contadores)
- [C] Webflow. Fuentes: Geist, Source Serif 4, IBM Plex Mono, TT Commons. Colores: tinta #0F0D0B, gris #494641, piedra #F0EEEA y #BEB7AC, y un celeste #00B2FF como acento. **Es casi la misma base de color y de letra que usa MORBEX.**
- [C] Orden de la página:
  1. Portada con video: «The next era of accounting».
  2. Franja de 22 logos de firmas contables.
  3. «Purpose-built for accountants»: una frase y 4 líneas de servicio (CAS y Asesoría, Impuestos, Auditoría, Contabilidad corporativa). Cada una lleva imagen, título, una frase de lo que hace (por ejemplo, «Executes testing and cites sufficient evidence behind every conclusion») y un enlace con flecha. Abajo, una caja en tono piedra: «Run a smaller firm?».
  4. «Basis does the work»: un carrusel de 6 testimonios, cada uno con foto, cita, logo y quién lo dice. Lo acompañan objetos de oficina en blanco y negro (pluma, computadora, caja registradora, calculadora, maquinaria), recortados.
  5. Pie: «Put Basis to work.» con una imagen de **Luca Pacioli** en blanco.
- [C] Movimiento casi nulo: solo los del reproductor de video y del carrusel. La calidad sale de la tipografía, del aire y de las fotos de objetos.
- [S] Los objetos recortados en blanco y negro funcionan como «utilería» del oficio contable, sin personas de banco de imágenes.
- [N] Las animaciones que haga Webflow con su propio motor (interactions).

## Qué nos enseña para la sección que se reemplaza
La sección actual de MORBEX es «Dos ideas de la Biblioteca»: dos fichas con pintura tramada (Reymerswaele y Hokusai), cada una con una idea y un enlace a su calculadora. El fundador quiere **quitar las dos pinturas y rediseñar todo el sector**.
