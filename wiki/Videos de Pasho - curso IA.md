---
type: concepto
status: activo
created: 2026-12-07
tags: [metodo, agentes, video]
---
# Videos de Pasho: curso de IA (episodios 1 a 3)
← [[Espacio de diseño]] · [[2026-12-07 Guia de estilos, Notion y shadcn]]

Canal @pashoai. Gemini vio los episodios 1 y 2 con su transcripción en español. Del episodio 3 YouTube bloqueó la transcripción, así que el resumen sale del título, la descripción y los capítulos.

| Episodio | De qué trata | Lo que ya hace MORBEX | Lo que podemos sumar |
|---|---|---|---|
| 1. Entender la IA en 35 minutos | Tokens, contexto contra memoria, nivel de esfuerzo, skills, MCP. Un modelo grande planifica y uno intermedio ejecuta | Obsidian es la memoria. Codex y Gemini opinan, y DeepSeek hace tareas mecánicas | Pasarle a cada agente solo las notas de la tarea, no todo el vault |
| 2. Tu primer entorno de agentes | Deska: varios agentes en paralelo, tablero Kanban, Artefactos para validar diseños antes de programar, cuotas de las suscripciones | Ya tienes Deska. El Backlog funciona como tablero. Ahora existe `/guia` como artefacto | Desconectar los MCP con credenciales cuando no se usan, para reducir el riesgo de inyección de instrucciones |
| 3. Antes de programar con IA | Grill Me: que la IA pregunte antes de inventar. Documentación en `docs/`, ADRs y `AGENTS.md` de menos de 200 líneas, con `CLAUDE.md` apuntando a él | **Ya está:** `CLAUDE.md` → `AGENTS.md`, y `plan/Decisiones` hace de ADR | Hacer preguntas antes de cada función grande (se hizo con la guía de estilos) |
