---
type: debate
status: activo
created: 2026-12-04
tags: [debate, codex, plan]
participantes: [Claude Code, Codex]
---
# Debate 001: plan inicial de MORBEX (Claude vs Codex)

## Propuesta (Claude)
Prompt completo en `raw/2026-12-04-prompt-debate-codex.txt`. En resumen:
- Nicho: pymes importadoras/exportadoras con riesgo cambiario ([[Nicho - candidatos]]).
- MVP: datos gratis → métricas en Python → el LLM solo redacta con citas → alertas + informe PDF semanal ([[Arquitectura]]).
- Costo < 100 USD/mes, precio de 29–99 USD/mes, meta de 10 clientes pagando ([[Viabilidad economica]]).
- MVP en ~3,5–4 meses y primer ingreso en 4–6 meses ([[Roadmap]]).

## Respuesta de Codex
1. **Riesgos**: (a) validar el problema demasiado tarde, porque quizá ya lo resuelven con el banco, Excel o forwards; (b) la complejidad de los datos está subestimada (cobertura, retraso, licencias; liquidez y flujo de órdenes suelen ser de pago); (c) demasiado producto para un principiante, y el LLM puede redactar de forma convincente una interpretación errónea.
2. **Nicho**: no lo cambiaría, pero hay que **acotarlo**: un país, un tipo de operación y una moneda. Si el fundador tiene acceso a asesores independientes, esa alternativa vale. "La distribución inicial pesa más que lo atractivo del nicho."
3. **Recortes del MVP**: una moneda, una fuente confiable, un informe semanal y umbrales simples. Fuera por ahora: régimen, correlaciones, noticias interpretadas, WhatsApp, web completa y PDF automático. **Primer informe hecho a mano o por email.**
4. **Tiempos**: el MVP en 3,5–4 meses es posible pero optimista. El ingreso depende más de clientes y confianza que del código. **Prueba de disposición a pagar en las primeras 2 semanas.**
5. **Lo no considerado**: distribución y confianza. Además de citas: fecha del dato, metodología, límites, manejo de errores, licencias de redistribución de cotizaciones.

**Veredicto de Codex:** "buena hipótesis de negocio; el plan actual construye demasiado antes de demostrar que un cliente pagará."

## Síntesis (Claude)
- **Coincidimos**: el nicho A es la mejor hipótesis, el LLM nunca calcula, los números van con cita y el mayor riesgo es comercial, no técnico.
- **Acepto de Codex**: (1) acotar el nicho a país + operación + moneda; (2) **MVP "concierge"**: informe semanal hecho a mano (con ayuda de los agentes) para 3–5 empresas *antes* de automatizar; (3) prueba de pago temprana (preventa o carta de intención); (4) agregar fecha, metodología y límites a cada informe.
- **Matizo**: el aprendizaje de Python no se detiene. Corre en paralelo, porque el informe "a mano" se hace con notebooks y así el fundador aprende con un caso real.
- **Acciones → [[Backlog]]**:
  - Nueva fase 0.5 "Concierge" en el [[Roadmap]].
  - Agregar "nicho acotado: país, operación, moneda" a la Fase 0.
  - Agregar "sección de metodología y límites" a la plantilla del informe.

## Decisión del fundador
> _pendiente_: ¿aceptas el enfoque concierge? ¿Qué país y qué moneda?
