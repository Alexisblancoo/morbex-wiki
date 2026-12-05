---
type: concepto
status: activo
created: 2026-12-04
tags: [metodo, karpathy]
---
# Método LLM Wiki (Karpathy)

La idea de Andrej Karpathy: en lugar de que el LLM busque en documentos sueltos cada vez (RAG), el LLM **compila y mantiene un wiki** en markdown que crece con cada fuente nueva. El conocimiento se acumula y no hay que volver a descubrirlo en cada conversación.

## Tres capas
1. **Fuentes crudas (`raw/`)**: inmutables. El LLM las lee pero nunca las edita.
2. **Wiki (`wiki/`)**: páginas que el LLM escribe y actualiza (conceptos, entidades, resúmenes, comparaciones), enlazadas entre sí.
3. **Esquema (`CLAUDE.md` / `AGENTS.md`)**: las reglas de cómo se organiza y mantiene todo.

## Tres operaciones
- **Ingest**: entra una fuente, se resume, se actualizan las páginas afectadas, el `index.md` y el `log.md`.
- **Query**: preguntas al wiki. Si la respuesta es valiosa, se guarda como página nueva.
- **Lint**: revisión periódica de contradicciones, páginas huérfanas, datos viejos y huecos. Es un buen trabajo semanal para Hermes Agent.

## ¿Nos sirve? Sí, por dos motivos
- **Para el proyecto**: es la memoria compartida entre los 6 agentes, que así no pierden contexto.
- **Para el producto**: MORBEX puede funcionar igual por dentro. Cada nicho tiene su "wiki" de mercado que se actualiza solo, y los informes citan sus páginas. Es una ventaja frente a un chat genérico.

Relacionado: [[Equipo de agentes]] · [[Arquitectura]]
