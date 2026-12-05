---
type: fuente
status: activo
created: 2026-12-05
url: https://github.com/shiyu-coder/Kronos
tags: [investigacion, modelos, referencias]
---
# Kronos: qué le sirve a MORBEX
← [[Atlas]] · relacionado: [[Equipo de agentes]] · [[Metodologia]]

**Qué es:** el primer modelo fundacional de código abierto para velas financieras (K-lines: apertura, máximo, mínimo, cierre y volumen). Está entrenado con datos de más de 45 bolsas del mundo y **pronostica** los precios siguientes. Lo publicaron investigadores de la Universidad de Tsinghua (paper en arXiv 2508.02739, aceptado en AAAI 2026). Licencia MIT. Los modelos van de 4 millones a 499 millones de parámetros y están en Hugging Face (NeoQuasar).

## Veredicto: el modelo NO, el README SÍ
| Pieza | ¿Sirve? | Por qué |
|---|---|---|
| **El modelo para pronosticar** | ❌ | MORBEX **no predice** el dólar (principio no negociable). Además, Kronos necesita velas con apertura, máximo, mínimo y cierre de mercados que cotizan todo el día. Nosotros tenemos **un solo TCO por día** (112 publicaciones) y una foto diaria del P2P: no alcanza ni encaja |
| **Su forma de hablar de límites** | ✅ | El README tiene una sección «From Demo to Production» que dice con honestidad lo que el demo **no** es. MORBEX debería tener lo mismo: «Lo que MORBEX no hace» |
| **Avisar qué escribió la IA** | ✅ | El README avisa que muchos comentarios del código los escribió Gemini 2.5 Pro. MORBEX ya lo hace en el log; conviene decirlo también en el README del repo |
| **Estructura del README** | ✅ | Una línea que dice qué es, novedades con fecha, una tabla de modelos, «Cómo empezar» en pasos numerados, un ejemplo con su gráfico, cómo citarlo y la licencia |
| **Demo en vivo** | ✅ (idea) | Ellos muestran el pronóstico de BTC/USDT en una página. Para MORBEX sería el prototipo web con datos reales (sin pronósticos) |
| **Idea técnica: convertir números en «palabras»** (tokenizer) | 🧊 al refrigerador | Interesante para la fase 2: detectar días raros comparándolos con patrones. Solo como auditoría, nunca para pronosticar |

## Acciones
- [x] Rehacer `code/README.md` con la estructura de Kronos: qué es, novedades, comandos, cómo empezar, límites («lo que MORBEX no hace») y aviso de IA.
- [ ] Agregar «Lo que MORBEX no hace» a la web (ya existe «Lo que MORBEX promete, y lo que no»).
