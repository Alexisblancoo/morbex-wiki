---
type: debate
status: activo
created: 2026-12-04
tags: [debate, codex, bolivia, automatizacion]
participantes: [Claude Code, Codex]
---
# Debate 002: Bolivia, automatizar primero y sin contactos

## Contexto
El fundador vive en Santa Cruz (Bolivia), no tiene contactos y quiere automatizar antes de vender a mano. Esto cambia el plan del [[debates/2026-12-04 Claude vs Codex - plan inicial|debate 001]]. Contexto en [[Bolivia - contexto cambiario]].

## Propuesta (Claude)
- Nicho: pymes e importadores cruceños frente al nuevo tipo de cambio flexible.
- Validación automática: un canal público gratis, **"Pulso cambiario Bolivia"** (Telegram + X), con TCO, P2P, prima, volatilidad y explicación con fuentes. Así se construye audiencia.
- Plan pago después: alertas por condición, calculadora de costo de importación e informe semanal.
- Stack: Python/uv, BCB + Binance P2P, DuckDB, GitHub Actions, Telegram, Claude para redactar.

## Respuesta de Codex
- **(a)** Automatizar primero es válido **como canal de distribución y prueba técnica, no como validación de pago**. Los suscriptores no demuestran demanda B2B. El canal debe tener **una vía clara para pedir una alerta o un cálculo**, y lo que se mide son esas solicitudes.
- **(b) Datos**: un endpoint visible de Binance **no es una API autorizada** y puede cambiar o bloquearse. Revisar sus términos. No guardar datos personales de los anunciantes. No presentar el mejor precio como precio ejecutable: usar **mediana y rango de anuncios filtrados**, con hora, método y volumen.
- **(b) Corrección regulatoria** *(por verificar)*: la RD 88/2026 habría sido reemplazada por la **RD 142/2026**, que define el TCO como **mediana ponderada** y limita su uso oficial al sector público, el BCB y la contabilidad. [RD 142/2026](https://www.bcb.gob.bo/webdocs/01_resoluciones/RD%20N%C2%B0%20142-2026%20%2824-09-2026%29.pdf)
- **(b) Legal**: publicar indicadores no es automáticamente un servicio financiero, pero **vender alertas o herramientas que influyen en decisiones** puede acercarse al perímetro de ETF de la ASFI. Un disclaimer no basta: hay que consultar a un abogado antes de cobrar. [Reglamento ETF ASFI](https://www.asfi.gob.bo/node/1176), [guía de autorización ASFI](https://www.asfi.gob.bo/node/1478)
- **(c) Diferenciarse**: "explicación + volatilidad" se copia rápido. La competencia es por el **flujo de trabajo**: **costo total estimado de una importación por método de pago** (comisiones, spread, supuestos), alertas por umbral del usuario, historial descargable y fuentes auditables.
- **(d) Cambios**: recortar el stack. Primero el TCO oficial confiable y una tabla P2P robusta. **Posponer el LLM** (puede inventar explicaciones) y el precio. GitHub Actions sirve para la prueba, pero no garantiza la publicación diaria. 4–6 semanas es optimista.

**Veredicto de Codex:** "viable como experimento automatizado de audiencia; todavía no es un negocio validado, y el diferencial debe ser un cálculo fiable para decisiones reales de importación."

## Síntesis (Claude)
- **Coincidimos**: automatizar el canal público primero, el nicho Bolivia/Santa Cruz y la regla de "no predecimos".
- **Acepto**: (1) P2P como **mediana y rango filtrado** con método visible; (2) **v1 del bot sin LLM**: plantilla fija con números, y el LLM entra en la v2 con validador de citas; (3) el diferencial central es la **calculadora de costo de importación**; (4) botón o comando "/quiero_alerta" para medir la demanda real; (5) abogado antes de cobrar.
- **Ajusto los tiempos**: bot público en **~8 semanas** (no 4–6). Ya está así en el [[Roadmap]].
- **Por verificar**: la RD 142/2026 (lo hará CC leyendo el PDF oficial).
- **Acciones → [[Backlog]]**.

## Decisión del fundador
> Automatizar primero: **sí** (2026-12-04). Falta confirmar la v1 sin LLM.
