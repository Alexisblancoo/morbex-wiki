# Bitácora

Solo se agregan líneas, nunca se borran. Formato: `- AAAA-MM-DD · agente · qué hizo · [[nota]]`

- 2026-12-04 · Claude Code · Creó el vault MORBEX_wiki (patrón LLM wiki de Karpathy), ordenó los archivos de marca en `marca/` y escribió AGENTS.md/CLAUDE.md/GEMINI.md para todos los agentes · [[index]]
- 2026-12-04 · Claude Code · Páginas iniciales: [[MORBEX - vision]], [[Nicho - candidatos]], [[Arquitectura]], [[Viabilidad economica]], [[Riesgos y legal]], [[Equipo de agentes]], [[Metodo LLM wiki]]
- 2026-12-04 · Claude Code · Plan: [[Roadmap]], [[Backlog]], [[Aprendizaje]], [[Decisiones]]
- 2026-12-04 · Codex · Debate 001 sobre el plan inicial; veredicto: validar el pago antes de construir · [[debates/2026-12-04 Claude vs Codex - plan inicial]]
- 2026-12-04 · Claude Code · Agregó la Fase 0.5 "Concierge" al roadmap y al backlog según el debate 001 · [[Roadmap]]
- 2026-12-04 · Claude Code · El fundador está en Santa Cruz (Bolivia), sin contactos, y prefiere automatizar primero. Investigación del régimen cambiario flexible · [[Bolivia - contexto cambiario]], [[Fuentes de datos]], [[Competencia]]
- 2026-12-04 · Claude Code · Limpieza de `marca/`: logos MV e insecto, identidad visual vieja y pintura de tulipanes a la Papelera; logo del fénec renombrado a `logo-fenec-oficial.jpg` · [[Decisiones]]
- 2026-12-04 · Codex · Debate 002: automatizar = canal de audiencia, no validación de pago; P2P como mediana filtrada; v1 sin LLM; posible RD 142/2026 · [[debates/2026-12-04 Claude vs Codex - Bolivia automatizar primero]]
- 2026-12-04 · Claude Code · Roadmap v2 y Backlog v2 (automatizar primero) + checklist [[Lo que necesitamos]]; quitada la fase Concierge · [[Roadmap]]
- 2026-12-04 · Fundador · Confirmó el nicho (Santa Cruz, tipo de cambio flexible), autorizó el repo y decidió **producto sólido antes de publicar** · [[Decisiones]]
- 2026-12-04 · Claude Code · Descubrió el CSV oficial del BCB con el TCO por banco y por operación; lo implementó en `code/` (conector, DuckDB, métricas, reporte sin LLM, 10 tests) · [[Fuentes de datos]]
- 2026-12-04 · Claude Code · Creó el repo privado GitHub `Alexisblancoo/morbex` (commit 322f191) · [[Decisiones]]
- 2026-12-04 · Claude Code · Nota sobre por qué un bot y por qué Telegram: el producto es el motor, el canal es intercambiable · [[Canales de entrega]]
- 2026-12-04 · Codex · Code review del motor: 6 hallazgos (1 falso positivo de codificación); Claude corrigió los 5 reales: aviso de dato vencido, borrado de operaciones viejas, errores claros, división por cero, texto de volatilidad. 15 tests en verde · [[Fuentes de datos]]
- 2026-12-04 · Claude Code · Bot @Morbex_bot verificado; token guardado en `code/.env` (fuera del repo). Canal Telegram privado implementado (`morbex telegram-vincular`, `morbex enviar`), 19 tests. Falta que el fundador le escriba /start · [[Canales de entrega]]
- 2026-12-04 · Claude Code · Telegram vinculado al chat privado del fundador (@WhitearmorAB); primer reporte enviado. Al bot se le puso el logo del fénec (`marca/logo-fenec-oficial.jpg`) como foto de perfil, más descripción y descripción corta con el disclaimer · [[Canales de entrega]]
- 2026-12-04 · Claude Code · GitHub Actions `reporte-diario.yml`: todos los días a las 08:00 de Bolivia corre los tests, descarga el BCB y envía el reporte al Telegram privado. Secretos en GitHub Secrets. Prueba manual exitosa (run 47281370573) · [[Canales de entrega]]
- 2026-12-04 · Codex · Debate 003 (P2P, gráficos, auditoría, personalidad): agregador > Binance, mediana simple, un solo gráfico, manifiesto de auditoría, primero las fechas de Bolivia · [[debates/2026-12-04 Claude vs Codex - P2P graficos auditoria personalidad]]
- 2026-12-04 · Claude Code · Implementado: P2P desde CriptoYa, gráfico con paleta validada, manifiesto de auditoría con código corto, chequeos de cordura, línea de lectura por reglas, fechas de Bolivia, historial P2P con commit diario del bot. 35 tests; run 47283641081 OK · [[Fuentes de datos]]
- 2026-12-04 · Claude Code · La delegación a OpenCode (`opencode run --auto`) fue bloqueada por el sistema de permisos de Claude Code (auto-aprobación). El gráfico lo hizo Claude · [[Equipo de agentes]]
- 2026-12-04 · Codex · Debate 004: calculadora como sección fija con rótulos honestos; validaciones priorizadas; email a CriptoYa; hito antes de mostrarlo afuera · [[debates/2026-12-04 Claude vs Codex - calculadora validaciones]]
- 2026-12-04 · OpenCode (DeepSeek v4.1 flash free) · Escribió `calculadora.py` + 18 tests con permisos mínimos (`code/opencode.json`); revisado por Claude. El modelo pago `deepseek-v4.1-flash` figura como "no disponible" en la cuenta
- 2026-12-04 · Claude Code · Calculadora en el reporte + validaciones del BCB (0 falsas alarmas en 111 días) + [[Metodologia]] + borrador [[Email CriptoYa]]. 61 tests; commit 557cb06
- 2026-12-05 · Claude Code · El cron de GitHub corrió con 8 h de atraso el 04-dic: ahora hay 3 horarios (08:07, 08:41, 09:53 BOT) y un chequeo que evita reenvíos; la auditoría se guarda solo si el envío salió bien. Commit 3b69e17 · [[Decisiones]]
- 2026-12-05 · Claude Code · `AGENTS.md` actualizado: nicho confirmado, producto privado, reglas del código (tests, `historial/` lo escribe el bot, permisos de OpenCode)
- 2026-12-05 · Claude Code · RD 142/2026 verificada en el PDF oficial y archivada en `raw/`: TCO = mediana ponderada por monto, publicado 23:30 cada día hábil · [[Bolivia - contexto cambiario]], [[Metodologia]]
- 2026-12-05 · Codex · Revisión del código nuevo: 4 hallazgos (duplicado si falla el texto tras la foto, reenvío manual sin chequeo, validación de TCO débil, `inf` en la calculadora)
- 2026-12-05 · Claude Code · **Verificación independiente del TCO**: MORBEX lo recalcula con las operaciones del BCB (promedio ponderado hasta 24-sep, mediana ponderada desde 25-sep, redondeo hacia arriba) y coincide en los 112 días. Va en el reporte ("✔ Verificado") y en la auditoría. Calculadora rechaza `inf`/`nan`. 71 tests · [[Metodologia]]
- 2026-12-05 · Claude Code · Prueba de modelos con la misma tarea (Gemini Hydrogen/Carbon/Neon, DeepSeek free, MiMo free; GLM/Qwen/Kimi sin saldo en OpenRouter) → roles en [[Equipo de agentes]]
- 2026-12-05 · OpenCode (DeepSeek free) · `validador.py` + 46 tests (números inventados y frases de consejo); revisado por Claude
- 2026-12-05 · Claude Code · Reporte con "🗣️ En palabras simples" y "📖 Palabra del día" (glosario de 10 términos). 120 tests; commit 7aa8de8
- 2026-12-05 · Codex · Debate 005: siguiente gran paso · [[debates/2026-12-05 Claude vs Codex - siguiente gran paso]]
- 2026-12-05 · Claude Code + OpenCode (DeepSeek, MiMo) + Gemini Hydrogen + Codex · **Asistente MORBEX en Telegram** (`morbex escuchar`): /cuanto, /bs, /dolar, /grafico, /bancos, /fecha, alertas de precio, diccionario de 24 términos; solo responde al chat privado del fundador; sin LLM ni APIs pagas. Gemini: glosario (la definición de TCO venía desactualizada y se corrigió). Codex: 8 hallazgos de seguridad y robustez, corregidos. 318 tests; commits 1819d55, a2390ad · [[Arquitectura]]
- 2026-12-05 · Claude Code · Bot con estilo sobrio (pedido del fundador): sin emojis, negritas y tablas monoespaciadas en HTML; base de datos propia del bot. 319 tests
- 2026-12-05 · Claude Code · Calculadora de importación (/importar) con supuestos visibles; fuentes y confianza en [[Importar - tributos]]. 334 tests
- 2026-12-05 · Claude Code · Biblioteca MORBEX: 82 fichas (8 áreas) en [[Biblioteca MORBEX]], redactadas por Gemini/DeepSeek/MiMo, verificadas por Codex (6 correcciones). Bot: /aprende y /biblioteca. 339 tests
