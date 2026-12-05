---
type: concepto
status: borrador
created: 2026-12-04
tags: [tecnico, arquitectura]
---
# Arquitectura (MVP)

```mermaid
flowchart LR
  A[Fuentes<br/>APIs, noticias, CSV] -->|Escucha| B[(Base de datos<br/>DuckDB → Postgres)]
  B -->|Observa| C[Motor de métricas<br/>Python determinista]
  C --> D[Capa IA<br/>LLM redacta + cita]
  C -->|Anticipa| E[Motor de alertas]
  D -->|Rastrea| F[Informe / Chat con citas]
  E --> G[Email · Telegram · WhatsApp]
  F --> H[Web Next.js]
```

## Regla de oro
**El LLM nunca calcula.** Python calcula (volatilidad, drawdown, correlaciones, régimen), guarda el resultado con un ID y el LLM recibe esos números y debe citarlos por ID. Si una frase no tiene cita, se descarta. Así cumplimos "Explica, no adivina".

## Stack propuesto (barato y aprendible)
| Capa | Herramienta | Por qué |
|---|---|---|
| Lenguaje | Python 3.12 | Es el estándar en finanzas y datos |
| Datos | pandas / polars + DuckDB | Corre local, sin servidor y gratis |
| Jobs | cron / GitHub Actions / Hermes Agent | Ingesta diaria automática |
| API | FastAPI | Simple, con documentación automática |
| IA | API de Claude (redacción y explicación) | Calidad en español, citas |
| Web | Next.js (a partir del diseño de `marca/`) | La landing ya está diseñada |
| Alertas | Telegram bot primero (gratis), luego email/WhatsApp | Lo más rápido de validar |
| Hosting | Vercel (web) + Railway/Fly (API) | 0–25 USD/mes al inicio |

## Fuentes de datos gratuitas para empezar
- Tipos de cambio y tasas: el banco central de tu país (casi todos tienen API o CSV), FRED (EE. UU.), ECB.
- Mercados: yfinance (solo para prototipos), Alpha Vantage free tier, Stooq.
- Cripto: CoinGecko, APIs públicas de exchanges.
- Noticias: RSS de medios financieros, GDELT.

> [!warning] Antes de cobrar, revisa los términos de uso de cada fuente. Algunas son gratuitas solo para uso no comercial.

Relacionado: [[MORBEX - vision]] · [[Viabilidad economica]] · [[Backlog]]
