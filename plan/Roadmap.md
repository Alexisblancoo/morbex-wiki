---
type: plan
status: activo
created: 2026-12-04
tags: [roadmap, tiempos]
---
# Roadmap y tiempos (v2: automatizar primero)

> [!note] Cambio del 2026-12-04
> El fundador **no tiene contactos** y prefiere **automatizar primero**. La validación también será automática: un **canal público gratuito** que publica el "Pulso cambiario Bolivia" a diario y construye audiencia. Ver [[Decisiones]] (nº 5–6) y [[debates/2026-12-04 Claude vs Codex - Bolivia automatizar primero]].

Supuesto: **15–20 h/semana**, principiante y con agentes de IA. A tiempo completo, los plazos bajan a ~55–60 %.

| Fase | Qué sale | Semanas | Acumulado |
|---|---|---|---|
| **0. Setup** | Repo, bot de Telegram, clave API, cuentas ([[Lo que necesitamos]]) | 1 | sem 1 |
| **1. Escucha** | Captura automática diaria: TCO del BCB + USDT P2P, guardada en DuckDB con fecha y fuente | 2–3 | sem 4 |
| **2. Observa** | Métricas: variación diaria, prima P2P vs oficial, volatilidad 7/30 días, máximos y mínimos, con tests | 2 | sem 6 |
| **3. Bot público** 🚀 | Post diario automático en Telegram (+ X): números + gráfico + explicación con fuentes | 2 | **sem 8** |
| **4. Crecer audiencia** | Publicar todos los días, resumen semanal y ajustar según lo que la gente pregunta | 4 (continuo) | sem 12 |
| **5. Plan pago (beta)** | Alertas personalizadas por condición, calculadora de costo de importación en Bs, informe semanal | 4 | sem 16 |
| **6. Cobrar** | Primeros clientes pagando (QR/transferencia), formalización | 4–8 | sem 20–24 |
| **7. Escalar** | Más fuentes (bancos, otros P2P), web con el diseño de `marca/`, más módulos de la landing | continuo | mes 6–12 |

## En resumen
- **Bot público funcionando:** ~2 meses
- **Primer suscriptor pago:** ~4–5 meses (depende de la audiencia, no del código)
- **Producto sólido:** ~9–12 meses

> [!tip] La métrica que manda
> Desde la semana 8 importan los **suscriptores del canal** y cuántos hacen clic en "quiero alertas personalizadas". Esa es la validación sin contactos.

Tareas: [[Backlog]] · Decisiones: [[Decisiones]]
