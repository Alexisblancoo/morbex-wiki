---
type: concepto
status: borrador
created: 2026-12-07
tags: [arquitectura, software, diseno, morbex]
---
# Arquitectura y MORBEX: qué tomamos de los arquitectos y de la ingeniería de software

La Biblioteca suma dos áreas: [[Mapa - Arquitectura]] (13 arquitectos, 17 obras y teorías) y [[Mapa - Arquitectura de software]] (sistemas, compiladores, autómatas, algoritmos y arquitectura de agentes de IA). Esta página reúne lo que cada idea **le aporta a MORBEX**: en el producto, en el código y en la web. Las fichas tienen los datos y esta página tiene las decisiones. Ver también [[Arquitectura]], el diagrama técnico del sistema.

## 1. De los arquitectos al producto
| Idea | Qué dice | Cómo la usamos en MORBEX |
|---|---|---|
| [[Tríada vitruviana- firmitas, utilitas, venustas|Tríada vitruviana]] | Una obra debe ser sólida, útil y bella, las tres a la vez | **Firmitas** son las pruebas, la verificación del BCB y los respaldos. **Utilitas** son las calculadoras y el bot. **Venustas** son la estética de grabado y museo. Si alguna falla, la entrega no sale |
| [[El Modulor]] | Una escala de medidas única para todo el edificio | La escala de espacios 4 · 8 · 12 · 16 · 24 · 32 · 48 · 76 px de `DESIGN.md` es nuestro Modulor: ningún margen se inventa |
| [[Los cinco puntos de una nueva arquitectura]] | Pocos principios claros, repetidos en cada obra | Los cinco principios de la guía de estilos («el número manda», «explica, no adorna»…) cumplen ese papel |
| [[Planta libre]] | Los muros no cargan el edificio, y el espacio se reorganiza sin demoler | Separar los cálculos (Python) de la presentación (web, Telegram): cambiar la página no toca los números |
| [[La forma sigue a la función]] · [[Menos es más]] | Cada elemento existe por lo que hace | La regla de la guía: si un borde, número o etiqueta no lleva información, se quita. Es el origen de las respuestas cortas del bot |
| [[Luis Barragán]] · [[Casa Estudio Luis Barragán]] | Muros lisos y silencio, con el color usado como un acontecimiento | El color se reserva para las alertas; el azul solo para «hoy» y «verificado» |
| [[Tadao Ando]] · [[Iglesia de la Luz]] | Materiales austeros, y la luz como protagonista | El cierre nuevo de la web, «la vela prende», nace de esta idea: oscuridad y una sola luz que revela |
| [[Arquitectura orgánica]] · [[Arquitectura vernácula]] · [[Misiones jesuíticas de Chiquitos]] | Construir desde el lugar, el clima y la gente | MORBEX habla como el comerciante cruceño, en bolivianos, para celulares baratos. Nada importado tal cual de un SaaS gringo |
| [[Chandigarh]] | Una ciudad planificada completa, con sus aciertos y sus rigideces | Lección doble: planificar el sistema entero (módulos, rutas, datos), pero dejar que el uso real corrija el plan. Las invitaciones de prueba son nuestro «uso real» |
| [[Un lenguaje de patrones]] · [[Christopher Alexander]] | Soluciones que se repiten, con nombre propio, que cualquiera puede combinar | El glosario del bot y las decisiones en [[plan/Decisiones]] son nuestro lenguaje de patrones. Alexander inspiró, además, los patrones de diseño del software |
| [[Zaha Hadid]] · [[Parametricismo]] | La forma nace de reglas y parámetros, no del dibujo a mano | Las fichas, los gráficos y las tramas de la web se generan con código a partir de datos (`generar.py`, `tramar.py`) |

## 2. De la ingeniería de software al código
| Idea | Dónde está (o estará) en MORBEX |
|---|---|
| [[Núcleo determinista y modelo de lenguaje como redactor]] | El principio n.º 3 del proyecto: Python calcula y el modelo de lenguaje solo redacta sobre números ya calculados |
| [[Análisis léxico y análisis sintáctico]] · [[Autómata finito]] · [[Expresiones regulares]] | `bot/entender.py` es un compilador pequeño: parte el mensaje en piezas («1,5 millones», «USD») y arma una orden (`/cuanto 1500000`). Una [[Máquina de estados en software]] ordenaría las conversaciones de varios pasos, como `/empezar` |
| [[Compilador]] · [[Árbol de sintaxis abstracta]] | La Biblioteca ya funciona como un compilador: notas de Obsidian → validación → `biblioteca.json` → bot (`uv run morbex biblioteca`) |
| [[Idempotencia]] | El libro de movimientos no duplica un gasto si el mismo mensaje llega dos veces (`libro.py`), y el envío diario no se repite si ya salió |
| [[Event sourcing (registro de eventos)]] | `historial/` guarda cada dato publicado y nunca se edita a mano: con él se reconstruye cualquier día pasado |
| [[Arquitectura hexagonal (puertos y adaptadores)]] · [[Arquitectura por capas]] | El núcleo de cálculo no sabe si responde a Telegram, a la web o a la API. Cada canal es un adaptador (`canales/`, `api.py`) |
| [[Monolito y microservicios]] | Seguimos con un monolito modular: un solo repo, un solo proceso. Los microservicios solo se justifican con varios equipos (ver [[Ley de Conway]]) |
| [[Registro de decisiones de arquitectura (ADR)]] | Ya lo hacemos en `plan/Decisiones.md` y en los debates |
| [[Pruebas automatizadas]] · [[Deuda técnica]] | Más de 680 pruebas. Cada cambio va con pruebas, como dice `AGENTS.md` |
| [[Arquitectura de agentes de IA]] · [[Sistemas multiagente y orquestación]] · [[Llamada a herramientas (tool use) en modelos de lenguaje]] | Así trabajamos hoy: Claude orquesta, mientras Codex revisa, DeepSeek escribe y Gemini mira videos. El bot futuro, si usa un modelo, solo podrá llamar a herramientas deterministas (`calc`, `cotizacion`) |
| [[Evaluaciones de modelos de IA]] | Antes de dejar que un modelo redacte para clientes, hará falta un set de preguntas reales con respuestas esperadas y una medición de los errores |
| [[Notación O grande]] · [[Estructuras de datos]] · [[Programación dinámica]] | Importan cuando crezca la base de datos: índices, consultas y simulaciones como Monte Carlo |

## 3. Ideas para el backlog (sin compromiso)
1. **Máquina de estados para `/empezar` y `/libro`:** conversaciones de varios pasos con estados explícitos, en lugar de condicionales sueltos.
2. **Un set de evaluaciones del bot:** 50 mensajes reales de comerciantes, con la orden que debería salir de cada uno. Con eso se mide `entender.py` antes de cada cambio.
3. **Escribir la escala de espacios como «Modulor»** en `morbex.css`, como variables (`--m1` … `--m8`), para que ningún margen se escriba a mano.
4. **Una página «Cómo está construido MORBEX»** en la web, con la tríada vitruviana como estructura: sólido (verificación), útil (calculadoras), bello (las pinturas).

## Fuentes
Fichas verificadas por Codex el 7/12/2026. Ver [[debates/2026-12-07 Pinturas nuevas y movimiento japones]] para el contexto de la web.
