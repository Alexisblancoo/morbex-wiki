---
type: debate
status: decidido
created: 2026-12-05
tags: [debate, llm, producto, roadmap]
---
# Debate 005: el siguiente gran paso y qué modelo para qué

**Pedido del fundador:** "crear mi propia IA financiera", que explique "como para estúpidos", usar todas las IAs y "hacer cosas grandes".

## Propuesta (Claude)
"MORBEX explica + responde":
1. Glosario y bloque "en palabras simples" deterministas.
2. Explicación con LLM detrás de un validador estricto (ningún número fuera de los calculados, sin consejos); si falla, texto por reglas.
3. Bot que responde preguntas: `/cuanto 8000` → costo calculado por código.
4. Banco de 30 casos que mide al LLM en CI.

## Respuesta de Codex
- Orden por impacto: (1) **probar utilidad con unas pocas personas del nicho** antes de construir más; (2) explicación con ejemplos concretos; (3) `/cuanto` determinista, más útil que un chat abierto; (4) LLM primero como borrador, con texto por reglas de respaldo.
- LLM de producción: probar **Gemini API (AI Studio)** primero; verificar precio, límites y condiciones antes de depender de ella. DeepSeek API como alternativa. "Ninguno es confiable por sí solo."
- Faltan: evidencia de uso real, preguntas reales del nicho, límites claros del P2P (anuncios, no transacciones), derechos de uso de datos, marco legal antes de cobrar.
- Síntesis: *"primero demuestra que una explicación verificable ayuda a un importador a calcular su costo; luego automatiza y amplía."*

## Síntesis
- Hecho hoy: bloque **"🗣️ En palabras simples"** + **"📖 Palabra del día"** (determinista) y **validador** de textos del LLM (OpenCode + revisión). 120 tests.
- Siguiente construcción: `/cuanto <monto>` determinista y luego el redactor LLM con validador.
- Desacuerdo abierto: Codex quiere mostrarlo a personas reales antes; el fundador decidió "producto sólido primero". **Lo decide el fundador.**

## Acciones
- [ ] Fundador: crear una clave de Gemini API en Google AI Studio (para el redactor automático)
- [ ] Fundador: decidir cuándo mostrarlo a 3–5 comerciantes de Los Pozos
- [ ] CC: `/cuanto` (necesita un proceso escuchando: PC del fundador en fase privada)
- [ ] CC + OC: redactor LLM con validador + banco de casos
