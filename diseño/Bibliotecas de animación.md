---
type: fuente
status: activo
created: 2026-12-05
tags: [diseño, web, animación]
---
# Bibliotecas de animación para la web de MORBEX
← [[Espacio de diseño]] · reglas: [[Diseño anti-slop - reglas MORBEX]]

> [!warning] Corrección (Claude, 2026-12-05)
> Dije que React Bits no se podía usar por su licencia. **Me equivoqué.** La licencia (MIT + Commons Clause) permite usar sus componentes gratis **dentro de una web o un producto**; lo único que prohíbe es revender la biblioteca misma. Hay que conservar el aviso de copyright en el código.

## El punto clave: React o HTML simple
Nuestro prototipo (`code/web/`) es **HTML simple**, sin React. Casi todas estas bibliotecas son **componentes de React**: para usarlas tal cual hay que pasar la web a React (Next.js o Vite). GSAP y Lenis funcionan sin React.

| Biblioteca | Qué trae | Necesita React | Licencia y precio | Para MORBEX |
|---|---|---|---|---|
| **React Bits** | Más de 200 animaciones de texto, fondos y componentes | Sí | MIT + Commons Clause, gratis en webs | Tablero de dígitos, lectura que se entinta, contadores |
| **Magic UI** | Más de 150 componentes animados (React, Tailwind, Motion) | Sí | Código abierto; plantillas Pro de pago | Números que cuentan, marcos, listas animadas |
| **Aceternity UI** | Componentes y bloques animados, copiar y pegar | Sí | Gratis + Pro de pago (la cifra de componentes varía según la fuente) | Revisar uno por uno: varios son muy "IA" |
| **Motion Primitives** | Kit de componentes con Motion y Tailwind | Sí | Código abierto | Transiciones sobrias, textos que aparecen |
| **Animata** | Animaciones e interacciones hechas a mano | Sí | Gratis, código abierto | Micro-interacciones |
| **Animate UI**, Eldora UI, Cult UI, Spectrum UI | Más colecciones del mismo estilo | Sí | Gratis (Spectrum UI: Apache-2.0) | Por revisar |
| **GSAP** (con ScrollTrigger y SplitText) | El motor de animación profesional | **No** | **100 % gratis, también para uso comercial**, desde que lo compró Webflow (licencia vigente desde el 30/04/2025) | **El mejor para el prototipo actual**: animaciones ligadas al scroll y títulos que se arman letra por letra |
| **Lenis** | Scroll suave | No | Código abierto | Scroll más fino, con cuidado en celular |
| Lax.js, Rellax | Paralaje liviano | No | Código abierto | Poco: el paralaje cansa |

Lista general de más de 300 bibliotecas: [awesome-ui-component-libraries](https://github.com/nilkanthdesai76/awesome-ui-component-libraries).

> [!note] Los datos son de reseñas y blogs
> Las cifras de componentes y algunas licencias no coinciden entre fuentes. **Antes de usar una, hay que leer la licencia en su repositorio.**

## Recomendación
1. **Ahora, con el prototipo en HTML:** GSAP (ScrollTrigger y SplitText), gratis y sin cambiar de tecnología.
2. **Cuando armemos la web definitiva:** pasar a **Next.js** y usar React Bits y Magic UI directamente, con Antigravity IDE y Gemini como ayuda, siempre filtrado por las reglas anti-slop.

## Fuentes
- [GSAP 100 % gratis, Webflow](https://webflow.com/blog/gsap-becomes-free) · [Licencia estándar de GSAP](https://gsap.com/community/standard-license/)
- [Alternativas a Magic UI (2026)](https://designrevision.com/alternatives/magic-ui) · [Comparación de componentes animados gratis](https://brioui.com/guides/free-animated-react-components) · [Bibliotecas animadas de React (2026)](https://ui.spectrumhq.in/best-animated-react-component-libraries)
- [Bibliotecas de scroll suave (2026)](https://www.cssscript.com/10-best-smooth-scroll-javascript-plugins/)
