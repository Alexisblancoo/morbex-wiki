---
type: plan
status: activo
created: 2026-12-04
tags: [backlog]
---
# Backlog (v2: automatizar primero, Bolivia)

Formato: `- [ ] tarea · agente · ~horas`. Marca `[x]` al terminar y deja una línea en `log.md`.
**CC** Claude Code · **CX** Codex · **AG** Antigravity (`agy`/IDE) · **OC** OpenCode · **HM** Hermes · **MV** Mistral Vibe · **TÚ** fundador
Fuentes del plan: [[Roadmap]], [[debates/2026-12-04 Claude vs Codex - Bolivia automatizar primero]]

## Fase 0: Setup (sem 1)
- [x] Crear el repo privado `morbex` en GitHub y conectar `code/` · CC (con tu OK) · 0.5h
- [x] `.gitignore`, `.env.example`, `README` · CC · 0.5h
- [x] Proyecto Python con uv (`src/morbex/`, `tests/`, ruff, pytest) · CC · 1h
- [ ] Crear el bot con @BotFather y el canal público de Telegram · TÚ · 0.5h
- [ ] Crear la cuenta de X de MORBEX · TÚ · 0.5h
- [ ] Clave API de Claude en `.env` (para la v2) · TÚ · 0.5h
- [x] Verificar la RD 142/2026 del BCB y actualizar [[Bolivia - contexto cambiario]] · CC · 1h *(05-dic: confirmado, mediana ponderada)*
- [x] Averiguar cómo publica el BCB el TCO (HTML, PDF, API, histórico) · CC · 1h
- [ ] Revisar los términos de uso de Binance P2P y sus alternativas · AG + CX · 1h
- [ ] Nombre del canal y formato del post diario (maqueta) · CC + MV · 1h

## Fase 1: Escucha, captura de datos (sem 2–4)
- [x] Esquema DuckDB: `fuentes`, `observaciones` (valor, fecha y hora, fuente, método) · CC · 1h
- [x] Conector del TCO del BCB (diario) · CC · 3h
- [x] Histórico del TCO desde el 29-jun-2026 (backfill) · CC · 2h
- [x] Conector P2P: anuncios USDT/BOB, compra y venta, **sin datos personales** · CC · 3h
- [x] Filtros P2P: monto mínimo, anunciantes verificados, descartar valores extremos · CC · 2h
- [x] Referencia P2P = mediana + rango + nº de anuncios · CC · 1h
- [ ] Conector de un segundo P2P para contrastar · OC · 3h
- [x] Validaciones: dato faltante, salto imposible, fuente caída · CC · 2h *(hecho: debate 004)*
- [x] Tests con respuestas guardadas (fixtures) · CX · 2h
- [x] GitHub Action de captura (3 veces al día) que guarda la base · CC · 2h *(hecho como 1 vez al día a las 08:00 BOT con envío a Telegram; la base se rearma desde el CSV completo en cada corrida)*
- [x] Aviso al fundador por Telegram si falla una captura · CC · 1h *(el reporte incluye un aviso técnico; si falla toda la Action, GitHub manda un email)*
- [ ] Code review de la Fase 1 · CX · 1h

## Fase 2: Observa, métricas (sem 4–6)
- [x] Variación diaria y semanal del TCO y del P2P · CC · 1h *(TCO ✅; P2P: brecha diaria ✅, la tendencia necesita historia)*
- [x] Prima P2P vs TCO (%) · CC · 0.5h
- [x] Volatilidad 7 y 30 días · CC · 1h
- [x] Máximo y mínimo desde el 29-jun · CC · 0.5h
- [x] Racha (días seguidos subiendo o bajando) · CC · 0.5h
- [x] Detección de movimientos inusuales (z-score) · CC · 1h
- [x] Cada métrica con ID, fecha y parámetros · CC · 1h
- [x] Tests con valores calculados a mano · CX · 2h
- [ ] Notebook para que el fundador explore los datos y aprenda pandas · TÚ + CC · 4h

## Fase 3: Bot público v1 SIN LLM (sem 6–8) 🚀
- [x] Plantilla fija del post: TCO, P2P (mediana y rango), prima, variación, volatilidad, hora y fuentes · CC · 2h
- [x] Gráfico diario (TCO vs P2P, 30 días) con los colores de `marca/` · CC · 2h
- [x] Publicación automática en Telegram · CC · 2h *(privado, solo el fundador)*
- [ ] Publicación en X (revisar el costo de la API; si no, publicar a mano) · CC · 2h
- [x] Comando `/quiero_alerta` + formulario: qué alerta quieres, empresa, rubro · CC · 2h *(hecho como asistente privado: /alerta, /cuanto, /bs, /fecha…)*
- [ ] Guardar las solicitudes (métrica de demanda real) · CC · 1h
- [x] Texto fijo: método, límites, "no es asesoría, no predecimos" · CC · 0.5h
- [x] Modo seguro: si falta un dato, no se publica número inventado · CC · 1h
- [x] Resumen semanal automático los lunes · CC · 2h
- [ ] Revisión de seguridad (tokens, secretos en Actions) · CX · 1h
- [ ] Lanzamiento: anunciar en grupos públicos de Facebook/Telegram de comercio cruceño · TÚ · 2h

## Fase 4: Crecer la audiencia (sem 8–12)
- [ ] Publicar todos los días sin fallar (medir la confiabilidad) · HM/CC · continuo
- [ ] 1 hilo semanal en X/LinkedIn explicando un dato (redactado por agente, revisado por ti) · MV · 1h/sem
- [ ] Responder las preguntas del canal y anotar las repetidas en `inbox/` · TÚ · 1h/sem
- [ ] Panel de métricas: suscriptores, solicitudes de alerta, clics · CC · 2h
- [ ] **Bot v2 con LLM**: explicación con citas obligatorias + validador de números · CC · 4h
- [ ] 20 casos de prueba del validador · CX · 2h
- [ ] Contactar a 20 importadores cruceños (CAINCO, CAMEX, directorios públicos) con el canal como carta de presentación · TÚ · 3h
- [ ] Debate 003: ¿hay demanda suficiente para el plan pago? · CC vs CX · 1h

## Fase 5: Plan pago beta (sem 12–16)
- [x] **Calculadora de costo de importación**: monto USD, método (banco/P2P), comisiones, spread y supuestos → costo en Bs · CC · 6h *(v1: sección fija con 3 montos; interactiva después)*
- [x] Alertas personalizadas por umbral (TCO, P2P, prima, volatilidad) · CC · 4h *(TCO hecho; P2P/prima después)*
- [ ] Anti-spam de alertas (cooldown) · CC · 1h
- [ ] Informe semanal por empresa (PDF con la marca) · CC · 4h
- [ ] Historial descargable (CSV) · CC · 1h
- [ ] Beta gratis para 5–10 de los que pidieron alertas · TÚ · 2h
- [ ] **1 hora con un abogado boliviano**: perímetro de la ASFI, publicación de cotizaciones, términos · TÚ · 1h
- [ ] Términos de uso y privacidad · AG · 2h

## Fase 6: Cobrar (sem 16–24)
- [ ] Precio en Bs (2 planes) · CC vs CX · 1h
- [ ] Cobro por QR Simple / transferencia (Stripe no opera en Bolivia) · TÚ + CC · 3h
- [ ] NIT + SEPREC + facturación SIAT · TÚ · 4h
- [ ] Convertir a los beta en clientes pagos · TÚ · 3h
- [ ] Caso de estudio de un cliente · MV · 2h
- [ ] Retro mensual: qué se queda y qué se elimina · TÚ + CC · 1h

## Fase 7: Escalar (mes 6+)
- [ ] Tipo de cambio de cada banco (Unión, FIE, BNB, Mercantil…) · CC
- [ ] Web con el diseño de `marca/` (landing → Next.js) · AG
- [ ] Noticias con cita (El Deber, Red Uno) en la explicación · CC
- [ ] Otras monedas relevantes (BRL, ARS, CLP, PEN, CNY) para importadores · CC
- [ ] Wiki de mercado interna estilo Karpathy, que se actualiza sola · CC
- [ ] Otros módulos de la landing (liquidez, riesgo, escenarios) · CC
- [ ] Ampliar a La Paz y Cochabamba · TÚ

## Mantenimiento recurrente
- [ ] Lint semanal del vault (huérfanas, datos viejos) · HM · semanal
- [ ] Revisar el log y el backlog cada lunes · TÚ + CC · semanal
- [ ] Un debate por cada decisión importante · CC vs CX

## Biblioteca y método (2026-12-05, debate 006)
- [x] Lote 4: logística, seguros, compras, inventarios, tesorería, precios, pagos, derecho (529 fichas) · debate 008
- [x] `/precio`: precio que mantiene el margen con el costo de reposición
- [ ] Simulador de caja de una importación (calendario de pagos y cobros)
- [ ] `/demurrage`: días libres y sobrestadía según fecha de arribo (datos que ingresa el usuario)
- [ ] Comparador de cotizaciones de flete
- [ ] Fecha de vigencia en fichas normativas (Bolivia y derecho)
- [ ] Auditar las 14 fichas de derecho comercial
- [x] `morbex lint` del vault (enlaces rotos, huérfanas, frontmatter) · CC
- [x] Biblioteca lote 2 (265 fichas, 12 áreas) verificada por Codex · CC + AG + OC + CX
- [x] Caso base `/historia` e `/incoterms` · CC
- [ ] Auditoría de las 16 fichas de Bolivia contra fuentes primarias (SIN, BCB, ASFI, Aduana) y pasarlas de borrador a activo · CC + CX
- [ ] Lote 3 de la biblioteca: finanzas corporativas avanzadas, derecho comercial boliviano, logística, más pensadores · AG + OC + CX
- [ ] Diario cambiario privado (registro de pagos y decisiones, con exportación y borrado) · CC
- [ ] Más adelante: qmd (búsqueda local), Canvas por área, FIBO como vocabulario · CC

## Hecho el 2026-12-05 (ideas del refrigerador)
- [x] `/caja`: simulador de caja de una importación · CC · [[Simulador de caja de una importación]]
- [x] `/demurrage`: sobrestadía de contenedores · OC + CC · [[Calculadora de sobrestadía (demurrage)]]
- [x] `/fletes`: comparador de cotizaciones · OC + CC · [[Comparador de cotizaciones de flete]]
- [x] Nota diaria de mercado en Obsidian + panel (Bases) + índices mensuales · CC · [[Panel del mercado]]
- [x] Biblioteca lote 5 (historia de Bolivia, sectores cruceños, IA, startups) · AG + OC + CX
- [ ] Monitor de cambios normativos: el BCB no publica un listado de resoluciones fácil de leer por código; falta encontrar una fuente estable · CC · [[Monitor de cambios normativos]]


## Servidor 24/7
- [ ] Cuenta Oracle Cloud y máquina creada (fundador). Guía: [[Servidor Oracle - paso a paso]]
- [ ] Instalar el bot en el servidor con `deploy/instalar.sh` (Claude)

## Beta privada
- [x] Invitaciones de un solo uso, alertas por usuario, límites, privacidad de registros (2026-12-05)
- [ ] Reporte de las 8:07 también para los invitados (cuando el bot esté en el servidor)
- [ ] Elegir 3 a 5 comerciantes de confianza e invitarlos (fundador)

## Web como producto principal (Next.js + FastAPI), decidido el 2026-12-05
Ver [[2026-12-05 Stack web 2 - Next.js + FastAPI]].
- [x] Etapa 1: portada migrada a Next.js (`code/webapp`), con React Bits (tablero del dólar y lectura que se entinta)
- [x] Etapa 2: API FastAPI de solo lectura (`morbex.api`: `/dolar`, `/cuanto`, `/precio`, `/consulta`) con tests y candado entre hilos
- [x] Calculadora en vivo en la portada (llama a la API; tipos TS generados desde el OpenAPI)
- [ ] Etapa 3: panel de calculadoras (`/importar`, `/caja`, `/precio`) como páginas propias
- [ ] Etapa 4: cuentas (Auth.js + Postgres), alertas por web e historial de pagos
- [ ] Etapa 5: desplegar en Oracle con Docker Compose + Caddy + copias de seguridad de Postgres (necesita la cuenta de Oracle)
- [ ] Etapa 6: asistente de chat (Qwen) detrás del validador
- [ ] Sumar más componentes (Magic UI, Motion Primitives) donde aporten, midiendo el peso del JS

## Datos y nivel bancario (decidido el 2026-12-05)
Ver [[2026-12-05 COBOL, nivel bancario, base de datos y grafos]].
- [x] `dinero.py`: aritmética decimal con redondeo mitad hacia arriba en la calculadora, el precio y la API
- [x] Esquema de Postgres con historial de pagos de solo agregar, idempotencia, reversos, auditoría y rol de app sin privilegios (5 tests contra Postgres real)
- [x] Docker Compose para Oracle (Postgres cerrado, API, web y Caddy) — **falta probarlo en la VM**
- [x] Grafo de la biblioteca (propiedades + RDF/SKOS) y búsqueda GraphRAG (`morbex grafo`, `/api/biblioteca/buscar`)
- [x] 15 fichas que faltaban (tipo de cambio, demanda agregada, libre comercio…), verificadas por Codex: 0 enlaces rotos
- [ ] Conectar la API a Postgres (usuarios, alertas, historial de pagos)
- [ ] Embeddings con pgvector para búsqueda híbrida en la biblioteca
- [ ] Buscador de la biblioteca en la web (usa `/api/biblioteca/buscar`)

## Camino a nivel empresa (reporte del 2026-12-05)
Ver [[Reporte de mejoras 2026-12-05]] y [[Dossier para bancos]].
- [x] Web: /metodologia, /estado, /mercado, /cambios, CSV de verificación
- [x] Calculadora web: regla de tasas, diferencia frente al oficial, comparaciones a 7 y 30 publicaciones, serie
- [ ] Bot: /brecha, /escenario, /semana, /mes
- [ ] Alertas por variación % y por brecha, con contexto, silencio nocturno y anti-repetición
- [ ] Onboarding del bot en 3 pasos + /privacidad
- [ ] API /v1 versionada y documentada (OpenAPI 3.1), con claves y cuotas
- [ ] Datos: IPC del INE y precios ANH con vigencia; después ASFI y reservas
- [ ] Accesibilidad WCAG 2.2 AA y Core Web Vitals
- [ ] Plantillas de Obsidian: fuente, ADR, incidente, indicador, cambio de método
- [ ] Informe B2B de muestra (cartera ficticia)

## Distribución (2026-12-06)
- [x] Widget embebible del dólar verificado (/widget/dolar)
- [ ] Piloto con despachantes de aduana: elegir 1 a 3, ofrecer el widget y la calculadora con la marca de ambos (ver [[2026-12-06 Widgets y ruta B2B2C]])
- [ ] Calculadora de importación embebible con marca del despachante
- [ ] Modo inline del bot de Telegram (monto en cualquier chat)

## Libro de movimientos (2026-12-06)
- [x] Libro en Bs y USD en el bot, con idempotencia, SMS a revisión, CSV/Excel, recibos, presupuesto, resumen y «año en números» · CC
- [x] /reventa en el bot y en la web (cuarta pestaña) · CC
- [x] Respaldo diario con restauración probada · CC
- [x] Auditoría de seguridad del libro (6 arreglos) · CX
- [ ] Copia de los respaldos fuera del servidor de Oracle (Object Storage gratis, cifrada) · CC · lunes
- [ ] Probar el parser de SMS con avisos reales de BNB, Mercantil, Unión, BISA y Ganadero (anonimizados por el fundador) · TÚ + CC
- [ ] Que el resumen semanal del lunes incluya el libro de cada usuario (opcional, con su permiso) · CC

## Piloto (debate 2026-12-06)
- [x] `/empezar`: primera cuenta en 3 toques
- [x] `/uso`: retención semanal de invitados (solo comando y día)
- [x] Precio de reposición guardado por producto + alerta cuando el dólar mueve el margen (`/producto`, `/productos`)
- [ ] `/semana` personal con los movimientos del usuario
- [ ] Cobro manual por QR cuando 2+ invitados vuelvan 3 semanas seguidas
- [x] Apartado «Sectores» (vitrina): /sector en el bot y /sectores en la web. Repuestos, ferretería, agroinsumos. Ver [[2026-12-06 Sectores de MORBEX]]
- [x] Rubros nuevos: dentistas, llantas, celulares; agro mejorado; guion por rubro. Ver [[2026-12-08 Nuevos rubros y guiones por sector]]
- [ ] Piloto manual «10 insumos» (repuestos, ferretería; odontología/laboratorio chico si aparece). Sin datos de pacientes. Ver [[2026-12-06 MORBEX para clínicas y otros sectores]]

## Sectores y precios reales (debate 2026-12-06)
Ver [[2026-12-06 Sectores, competencia, precios reales y valor]] y [[Precios reales - metodologia]].
- [x] Sector «Maquinaria pesada y sus repuestos» + `/parada` (máquina parada: esperar o pagar urgente)
- [x] Esquema único de precios reales (`datos/precios/observaciones.csv`), validador `morbex precios`, `/referencia`
- [ ] Lunes 8/12: primeras 20–30 observaciones por rubro (repuestos, ferretería, agroinsumos, maquinaria)
- [ ] Perfiles de rubro con supuestos editables (flete, GA, merma, margen)
- [ ] Índice semanal de costo por rubro (cuando haya productos publicables)
- [ ] Comparativa dealer vs alternativo vs P2P
- [ ] Informe semanal por rubro para reenviar
- [ ] Revisar con un abogado la publicación de precios agregados antes de abrir `/referencia` a invitados

## Ingeniería y seguridad (debate 2026-12-06)
Ver [[2026-12-06 Ingenieros y formas de trabajo]] y [[Operacion de MORBEX]].
- [x] Pruebas de propiedades con Hypothesis (márgenes, parada, formato boliviano, reglas de publicación)
- [x] Pruebas de fallas: BCB y P2P caídos, dato vencido, arranque sin datos
- [x] `morbex probar-respaldo` (restaura el último respaldo en un archivo aparte)
- [x] CI de seguridad: gitleaks, pip-audit, npm audit
- [x] `instalar.sh`: SSH solo con llave, fail2ban; servicio con tope de memoria
- [ ] Respaldo fuera de Oracle (Object Storage u otro) + `probar-respaldo` semanal automático
- [ ] Logs en JSON con `run_id`, sin datos personales
- [ ] Reintentos con espera y tiempo límite por fuente (BCB, CriptoYa)
- [ ] Token de Telegram nuevo para producción; 2FA en GitHub y Oracle
- [ ] Revisar la VM ya creada contra la lista de [[Operacion de MORBEX]]
- [x] Reintentos con espera y tiempo límite por fuente (BCB, CriptoYa): `fuentes/red.py`
- [x] `/caja`: «¿Y si el dólar sube antes de pagar?» (prueba de estrés +5/+10/+20 %)
- [x] `/descartar` anula en vez de borrar (como Alegra)
- [ ] Instalar REA (`npx rea-agents setup`) en la PC nueva y repetir el análisis con sus herramientas
- [ ] REA: leer el detalle de monedas de la API de Alegra y la página de facturación de Siigo
- [x] `/montos`: segmentación de las operaciones del BCB por tamaño (chicas vs grandes)
- [x] Formularios de control: `/arqueo` (arqueo de caja) y `/control` (lista mensual COSO para pymes)
- [x] Punto de miles boliviano unificado (`/producto costo 1.250` = mil doscientos cincuenta)
- [x] README para no técnicos, con diagramas
- [ ] Medir el JavaScript de la portada web (Alegra carga ~120 KB)
- [x] `/conciliar`: conciliación bancaria (tránsito, cheques, cargos, abonos; pista del múltiplo de 9)
- [ ] Segmentación en la web y serie histórica de la brecha chicas vs grandes
- [x] README corto sin emojis, con banner SVG claro/oscuro (consulta a Codex, Gemini y DeepSeek)

## Respuestas cortas y perfil (debate 2026-12-06)
Ver [[2026-12-06 Respuestas cortas, perfil y calculos avanzados]].
- [x] Versión corta + botón «Ver detalle» en los 8 comandos principales
- [x] `/formato corto|largo` y `/perfil margen monto`
- [x] Sin emojis en el reporte diario y el resumen semanal
- [ ] Sensibilidad por variable en `/caja` (dólar, flete, demora, ventas)
- [ ] Punto de equilibrio de ventas en `/caja`
- [ ] Acortar el reporte diario con la misma regla
- [ ] Analizar los 16 videos pendientes (1 de 12358zzz, 15 de Etternitum) en la PC nueva

## Caja, Monte Carlo y web (debate 2026-12-06)
Ver [[2026-12-06 Monte Carlo, caja en la web y referencias globales]].
- [x] Sensibilidad por variable en `/caja` («qué pesa más») y punto de equilibrio
- [x] Monte Carlo del dólar en `/caja` (bot y web), sin tendencia, semilla fija
- [x] Pestaña web «¿Me alcanza la caja?» con cuadrícula de 100 y barras
- [x] Recibo del cálculo (imagen o PDF con tasa, fecha, supuestos y enlace BCB): lo pidieron las 3 IAs
- [x] Guardar los últimos 5 cálculos en el navegador y «repetir con el dólar de hoy»
- [ ] Botón del bot que abre la web ya llenada (`/cuanto?usd=5000`)
- [ ] Página «Método y límites» (qué calcula MORBEX, qué no y por qué no pronostica)
- [x] Libro del diferencial: el usuario anota qué dólar pagó y MORBEX suma lo que le costó la brecha en el año (DeepSeek)
- [ ] Microlecciones de 3 minutos en la Biblioteca (idea de Bancóldex)
- [ ] Monte Carlo con plazos propios (anticipo, embarque y llegada) en la web

## Adaptado de competidores (2026-12-06)
Ver [[2026-12-06 Analisis de competidores y lo que se adapto]].
- [x] Recibo del cálculo (bot `/recibo` + botón; web imprimir/PDF)
- [x] Últimos 5 cálculos en el navegador con «Repetir con el dólar de hoy»
- [x] Libro del diferencial: `/compre` y `/diferencial`
- [x] `/cotizacion 12,40 5000` (Xe/Fluenccy)
- [x] Dólar de presupuesto en `/perfil` (Kantox)
- [ ] Chequeo cambiario de 2 minutos (Xe FX Health Check)
- [ ] `/cotizacion` y dólar de presupuesto en la web
- [ ] Repetir REA con Chromium aislado (nunca Edge) en la PC nueva
- [ ] Arreglar el aviso de lint `set-state-in-effect` en `Calculadora.tsx` (ya estaba antes)
- [ ] Antes de cada función grande: ronda de preguntas al fundador (Grill Me) y anotar la decisión en Decisiones
- [x] Radios: el fundador eligió dejar los actuales (2–5 px); /guia actualizada
- [x] Arquitectura: paridad bot/API, aislamiento por chat_id, contrato OpenAPI, esquema de sectores. Ver [[2026-12-08 Arquitectura, agro y salud con 7 IAs]]
- [ ] Partir bot/respuestas.py por comando (un handler por vez, con test de regresión)
- [ ] /health + logs JSON sin datos sensibles + respaldos probados en Oracle
- [ ] Cálculo de costo por hectárea (dosis × área × precio) para agro
- [ ] Validar con datos inventados el caso «distribuidora de insumos dentales»
- [x] Selector de rubros en /sectores (una ficha a la vez), sin duplicado, multimercado como 8.º rubro. Ver [[2026-12-08 Selector de rubros y multimercado]]
- [ ] Multimercado: importar lista de productos desde Excel/CSV para cargar cientos de una vez
