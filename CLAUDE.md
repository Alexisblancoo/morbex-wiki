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
| `biblioteca/` | Fichas de la Biblioteca MORBEX, un mapa (MOC) por área y la auditoría. **Las genera el compilador** (`uv run morbex biblioteca`): los mapas, el índice y la propiedad `arriba` no se editan a mano. | Pipeline de la biblioteca |
| `diario/` | Diario **personal** del fundador (`AAAA/AAAA-MM-DD.md`). | Solo el fundador. Los agentes no lo leen salvo que lo pida el fundador |
| `ideas/` | Refrigerador de ideas: una nota por idea, en reposo 2 semanas (`estado`, `revisar_desde`). | El fundador o los agentes (solo agregar ideas nuevas) |
| `plantillas/` | Plantillas de Templater (diario, nota atómica, nota de lectura, idea). | — |

Archivos raíz: `index.md` (mapa técnico para agentes), `log.md` (bitácora con fecha, solo se agregan entradas), `Atlas.md` (mapa personal del fundador), `Cuarto de estudio` y `Revisión semanal` (notas con vistas de **Bases**, archivos `.base`).

- `diseño/`: el espacio de diseño de la web (moodboard en Canvas, referencias y obras de dominio público). Las imágenes van en `attachments/diseno/`. Solo se usan obras con licencia verificada; nada de capturas de videos ajenos. Excepción: `attachments/diseno/referencias/` guarda referencias de estudio del fundador con derechos de sus autores; nunca se publican ni se usan en la web.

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
type: concepto | decision | debate | fuente | plan | tarea | persona | moc | idea | diario
status: borrador | activo | decidido | archivado
created: AAAA-MM-DD
tags: []
---
```

## Obsidian (plugins y etiquetas)
- `mercado/` lo escribe el código (`code/src/morbex/obsidian.py`): una nota por día, el índice de cada mes y [[Mercado por mes]]. No se edita a mano. El escuchador del bot la actualiza en cada refresco; `uv run morbex obsidian historia` rellena días pasados.
- Plugins: núcleo (Bases, Canvas, Notas diarias, Marcadores) y un solo plugin de la comunidad, **Templater**. No agregar plugins sin debate con Codex: corren código dentro del vault y se sincronizan al iPhone.
- Etiquetas de estado: `estado/elaborar` (ampliar) y `estado/esquematizar` (dibujar en un Canvas).
- El vault vive en `C:\MORBEX_wiki` y se sincroniza con el iPhone (Syncthing + VaultSync). Ver [[Syncthing iPhone]]. No borres `.stfolder` ni `.stignore`.

## Idioma
Todo en español. Términos técnicos en inglés solo cuando sean el estándar (backtest, drawdown, API).
