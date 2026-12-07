---
type: decision
status: activo
created: 2026-12-04
tags: [decisiones]
---
# Registro de decisiones

| # | Fecha | Decisión | Opciones | Elegido | Motivo | Estado |
|---|---|---|---|---|---|---|
| 1 | 2026-12-04 | Nicho | Ver [[Nicho - candidatos]] | **Pymes e importadores de Santa Cruz frente al tipo de cambio flexible** | El fundador está en Santa Cruz; el dolor es nuevo, diario y con datos públicos ([[Bolivia - contexto cambiario]]) | **decidido (fundador)** |
| 2 | 2026-12-04 | Memoria del proyecto | Notion / Obsidian / docs sueltos | Obsidian + método LLM wiki | Markdown local que todos los agentes leen | decidido |
| 3 | 2026-12-04 | ¿Quién calcula los números? | LLM / código | Código Python; el LLM solo redacta con citas | "Explica, no adivina" | decidido |
| 4 | 2026-12-04 | Primer canal | Email / Telegram / WhatsApp | Telegram (canal público + bot) | Gratis y rápido | ~~decidido~~ reemplazada por la nº 10 |
| 5 | 2026-12-04 | Concierge vs automatizar | Informe a mano / bot automático | **Automatizar primero** | Decisión del fundador; no tiene contactos | **decidido (fundador)** |
| 6 | 2026-12-04 | Validación sin contactos | Entrevistas / canal público | Canal público "Pulso cambiario" + `/quiero_alerta` | Debate 002: medir solicitudes, no solo suscriptores | propuesto |
| 7 | 2026-12-04 | LLM en el bot v1 | Con LLM / sin LLM | Sin LLM en la v1 (plantilla fija); con LLM y validador en la v2 | Debate 002: evitar explicaciones inventadas | propuesto |
| 8 | 2026-12-04 | Archivos de marca | — | Se quedan el logo del fénec, la identidad visual (última versión), la landing y el PDF. Los logos MV e insecto, la identidad vieja y la pintura de tulipanes fueron a la Papelera | Limpieza pedida por el fundador | hecho |
| 9 | 2026-12-04 | ¿Cuándo se publica? | Publicar pronto / producto sólido primero | **Producto sólido primero**: nada público hasta que el motor sea confiable | Decisión del fundador | **decidido (fundador)** |
| 10 | 2026-12-04 | Canal de entrega | Telegram / WhatsApp / web / email | Telegram privado (@Morbex_bot) para pruebas → web pública → WhatsApp para el plan pago. Ver [[Canales de entrega]] | El fundador creó el bot y aceptó Telegram para pruebas | **decidido (fundador)** |
| 11 | 2026-12-04 | Repo de código | — | GitHub privado `Alexisblancoo/morbex` en `code/` | Autorizado por el fundador | hecho |
| 12 | 2026-12-04 | Automatización diaria | PC del fundador / GitHub Actions / Hermes | GitHub Actions, 08:00 Bolivia | Gratis y no necesita la PC prendida | **decidido (fundador)** |
| 13 | 2026-12-04 | Fuente P2P | Binance directo / CriptoYa | CriptoYa, mediana simple entre plataformas | Debate 003: agregador documentado > endpoint no oficial; mediana simple > ponderada | decidido (Claude + Codex, delegado por el fundador) |
| 14 | 2026-12-04 | Gráficos | 1 / 2 gráficos | 1: TCO vs P2P, 45 días | Debate 003: lo que responde "¿cuánto me cuesta el dólar?" | decidido (Claude + Codex) |
| 15 | 2026-12-04 | Auditoría | código corto / manifiesto | Manifiesto JSON diario + código corto | Debate 003: hace reproducible cada número | decidido (Claude + Codex) |
| 16 | 2026-12-05 | Confiabilidad del envío diario | 1 cron / cron + respaldos / servidor propio | 3 crons (08:07, 08:41, 09:53 BOT) + "ya enviado hoy" según el archivo de auditoría | El cron gratis de GitHub no garantiza hora (el 04-dic llegó 8 h tarde); los respaldos no cuestan y nunca duplican | decidido (Claude, delegado por el fundador) |
| 17 | 2026-12-05 | Roles por modelo | — | Hydrogen redacta, DeepSeek free programa piezas con tests, Codex revisa, Claude integra | Prueba con la misma tarea y validador automático | decidido (Claude, delegado por el fundador) |
| 18 | 2026-12-05 | Lenguaje simple | LLM / plantillas | Plantillas deterministas ahora; LLM después, siempre detrás del validador | El LLM no calcula; si falla el validador se usa el texto por reglas | decidido (Claude + Codex) |
| 19 | 2026-12-05 | Asistente interactivo | API LLM (Gemini) / determinista en la PC | Determinista, long polling desde la PC del fundador, solo su chat privado | El fundador no quiere que un desconocido le gaste tokens; los números ya los calcula el código | **decidido (fundador)** |
| 2026-12-05 | Stack de la web | Astro con islas de React (no Next.js por ahora) | DeepSeek y Codex coinciden; web de contenido, poco JS, React Bits como islas. [[2026-12-05 Stack web - Astro vs Next.js]] | **decidido (luz verde del fundador)** |
| 2026-12-05 | Stack de la web (2) | **Next.js + FastAPI**, Postgres y Auth.js en Oracle (reemplaza a Astro) | La web es el producto principal; DeepSeek, Codex y Gemini coinciden. [[2026-12-05 Stack web 2 - Next.js + FastAPI]] | **decidido (fundador)** |
| 2026-12-05 | COBOL | No; solo leer sus formatos si aparece un caso real | Codex, DeepSeek y Gemini coinciden | **decidido** |
| 2026-12-05 | Base de datos | PostgreSQL (verdad) + DuckDB (análisis) | Usuarios concurrentes, NUMERIC, triggers y roles | **decidido** |
| 2026-12-05 | Grafos | Grafo de propiedades para buscar + RDF/SKOS para exportar | Kùzu archivado; AGE o pgvector después | **decidido** |
| 2026-12-05 | Nivel bancario | Decimal exacto, libro de solo agregar, idempotencia, auditoría, roles mínimos | Lo regulatorio solo si se mueve dinero | **decidido** |
| 2026-12-06 | Sectores | Vitrina por rubro sobre un solo motor: repuestos, ferretería, agroinsumos y maquinaria; nada de módulos por rubro | Codex, DeepSeek y Gemini. [[2026-12-06 Sectores de MORBEX]] | **decidido** |
| 2026-12-06 | Precios reales | Un CSV de solo agregar, fuente anónima, publicar solo medianas con 3+ fuentes vigentes (30 días) | Riesgo legal y de competencia; escala a cualquier rubro. [[Precios reales - metodologia]] | **decidido** |
| 2026-12-06 | Redondeo del precio objetivo | Hacia arriba al centavo: el precio «que mantiene el margen» nunca deja menos de lo pedido | Lo encontró una prueba de propiedades (Hypothesis) con USD 0,01 | **decidido** |
| 2026-12-06 | Tecnología aburrida | Se congela el stack (Python + uv + DuckDB/Postgres + FastAPI + Next.js) hasta tener clientes que paguen; nada de Kubernetes, colas ni microservicios | Codex, Gemini y DeepSeek ([[2026-12-06 Ingenieros y formas de trabajo]]). Se revisa si aparece un problema medido | **decidido** |
| 2026-12-06 | REA con competidores | REA sí, sobre su **superficie pública** (webs, documentación de API, precios), con hallazgos etiquetados como Comprobado, Suposición o No visto, y replicando comportamiento sin copiar código ni textos. No se desarman binarios pagos ni se entra con cuentas ajenas | Corrección del fundador: uso recreativo y de aprendizaje. Resultados en [[Competencia]] | **decidido (fundador)** |
| 2026-12-06 | Seguridad antes de Oracle | SSH solo con llave, fail2ban, sin puertos de entrada para el bot, límite de memoria, escaneo de claves y dependencias en CI, respaldo fuera del servidor | Las 3 IAs coinciden. [[Operacion de MORBEX]] | **decidido** |
| 2026-12-06 | Largo de las respuestas del bot | Corta por defecto (máx. 5 líneas, ~3 cifras, sin emojis) + botón «Ver detalle»; /formato largo para quien quiera todo | Pedido del fundador; Codex, Gemini y DeepSeek. [[2026-12-06 Respuestas cortas, perfil y calculos avanzados]] | **decidido** |
| 2026-12-06 | Monte Carlo de la caja | Sí: remuestreo de cambios semanales reales sin tendencia, en Python, mostrado como «X de cada 100» en una cuadrícula de 100 (no abanico) | El fundador lo pidió; Gemini advirtió que el abanico parece pronóstico. [[2026-12-06 Monte Carlo, caja en la web y referencias globales]] | **decidido** |
| 2026-12-06 | REA con navegador | Nunca con Edge: un perfil nuevo entra solo con la cuenta Microsoft del fundador. Usar lectura simple o Chromium aislado | Incidente del 6/12, perfil borrado. [[2026-12-06 Analisis de competidores y lo que se adapto]] | **decidido** |
| 2026-12-07 | shadcn/ui | No por ahora: componentes propios sobre morbex.css; Radix sin estilos solo si hace falta | Las 3 IAs coinciden. [[2026-12-07 Guia de estilos, Notion y shadcn]] | **decidido** |
