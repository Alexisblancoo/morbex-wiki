---
type: concepto
status: activo
created: 2026-12-05
tags: [diseño, reglas, web]
---
# Diseño anti-slop: reglas de la web de MORBEX
← [[Espacio de diseño]] · fuente: [[2026-12-05 Fundador - ADN visual Hermes Basis Deskathon]]

«Slop» es el diseño que parece hecho por una IA en automático: degradados morados, un hero centrado con tres tarjetas iguales, sombras suaves debajo de todo, etiquetas en MAYÚSCULAS sobre cada título. Estas reglas salen de cruzar la investigación del fundador (Hermes Agent, Basis, Deskathon, Linear, Stripe) con la guía de diseño de Claude.

## Lo que adoptamos de la investigación del fundador
| Rasgo | Cómo se aplica en MORBEX | Estado en el prototipo |
|---|---|---|
| **Demostrar el producto, no prometerlo** (Cursor, Linear) | La portada muestra **una respuesta real del bot** (`/cuanto 8000`), generada por el código con los datos del día, sin editar | ✅ v2 |
| **Retícula suiza visible** | 12 columnas con líneas de 1 px en las secciones de números (dirección A) | ✅ v2 |
| **Bordes finos, no sombras** | Bordes de 1 px en baja opacidad; radios de 2 a 4 px; ninguna sombra | ✅ v2 |
| **Monoespaciada solo para comandos, pasos y tablas** | Geist Mono en `/comandos`, en los números de paso 01 a 04 y en las tablas del bot. Nunca en párrafos | ✅ v2 |
| **Numeración 01, 02, 03 solo si hay orden real** | Solo en «Cómo sale cada número»: descarga, recalcula, compara, explica | ✅ v2 |
| **Paleta casi monocroma con un acento funcional** | Tinta, papel y blanco; el azul `#1F5BFF` marca solo «hoy» y «verificado» | ✅ |
| **Tipografía como columna vertebral** | Source Serif 4 para las historias (B), Geist para los números (A) y Saira Extra Condensed para la marca | ✅ |

## Lo que NO adoptamos (y por qué)
- **Fechas en números romanos (MMXXVI) y otros códigos decorativos:** son un adorno de moda. No le dicen nada a un importador de Santa Cruz.
- **Next.js, GSAP y animaciones de scroll** por ahora: el prototipo es un solo HTML generado con Python. El stack se decide cuando haya que publicar.
- **Copiar el sistema de diseño de Stripe o Linear** (catálogo *popular-web-designs*): sirve para estudiarlo, no para calcarlo. MORBEX ya tiene identidad propia: las pinturas y el grabado.

## Lista de control antes de mostrar una página
1. ¿Cada número viene de los datos reales y dice su fuente?
2. ¿Hay una sola cosa memorable por sección? (en la portada, la pintura)
3. ¿Hay alguna etiqueta en MAYÚSCULAS, una flecha «→» en un botón o un degradado? Quitarlos.
4. ¿Las tarjetas son todas iguales? Mejor una lista con líneas finas.
5. ¿Se lee bien en el celular y respeta «reducir movimiento»?
6. ¿Algún texto suena a consejo («conviene», «aproveche»)? Reescribirlo.

## Galerías para seguir mirando (de la investigación)
Minimal Gallery, Godly, SiteInspire, Dark Mode Design y Fonts In Use. Para la parte financiera: Stripe, Ramp y Harvey.
