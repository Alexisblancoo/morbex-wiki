# MORBEX_wiki: esquema del vault

Este vault es el cerebro de MORBEX. Sigue el patrón **LLM Wiki** de Karpathy: las fuentes no se tocan, el LLM compila y mantiene páginas de conocimiento, y todo queda registrado. Lo usan todos los agentes: Claude Code, Codex, OpenCode, Gemini Antigravity, Hermes Agent y Mistral Vibe.

## Carpetas
| Carpeta | Qué va | Quién escribe |
|---|---|---|
| `inbox/` | Ideas sueltas, links, notas de voz transcritas. Sin procesar. | El fundador o cualquier agente |
| `raw/` | Fuentes **inmutables**: artículos, PDFs, datos, transcripciones de entrevistas. Nunca se editan. | Se agregan; no se modifican |
| `wiki/` | Páginas de conocimiento compiladas por el LLM a partir de `raw/` y de los debates. Una idea por página. | Agentes (el fundador revisa) |
| `debates/` | Debates entre agentes (Claude vs Codex, etc.). Un archivo por debate, con fecha. | Agentes |
| `plan/` | Roadmap, backlog, aprendizaje y decisiones. | Agentes y el fundador |
| `attachments/` | Imágenes y archivos que se embeben en las notas. | — |

Archivos raíz: `index.md` (mapa de todo), `log.md` (bitácora con fecha, solo se agregan entradas).

## Reglas para agentes
1. **Orienta primero**: lee `index.md` y las últimas 20 líneas de `log.md`.
2. **Ingesta**: una fuente nueva va a `raw/`. Luego se crea o actualiza su página en `wiki/` y se enlaza desde `index.md`.
3. **Nunca inventes datos.** Toda cifra lleva su fuente (`[[raw/...]]` o un URL).
4. **Cada cambio deja una línea en `log.md`**: `- AAAA-MM-DD · agente · qué hizo · [[nota]]`.
5. **Las decisiones** se registran en `plan/Decisiones.md` con fecha, opciones, elección y motivo.
6. **Debates**: usa la plantilla de [[wiki/Equipo de agentes]]. Al final siempre hay una síntesis y las acciones que salen de él.
7. Usa wikilinks `[[...]]` y no links markdown entre notas. Usa frontmatter con este esquema:

```yaml
---
type: concepto | decision | debate | fuente | plan | tarea | persona
status: borrador | activo | decidido | archivado
created: AAAA-MM-DD
tags: []
---
```

## Idioma
Todo en español. Términos técnicos en inglés solo cuando sean el estándar (backtest, drawdown, API).
