---
type: idea
status: borrador
created: <% tp.date.now("YYYY-MM-DD") %>
estado: reposo
revisar_desde: <% tp.date.now("YYYY-MM-DD", 14) %>
origen: ""
tags: [idea]
---
# <% tp.file.title %>
Vuelve al [[Refrigerador de ideas]].

## La idea
En dos o tres frases.

## Por qué podría servir
¿A quién le resuelve qué? (importador, pyme, el propio MORBEX)

## Al revisarla (desde la fecha de `revisar_desde`)
- ¿Sigue pareciendo buena con la cabeza fría?
- ¿Qué opina Codex? (abrir debate en `debates/` si vale la pena)
- Decisión: cambiar `estado` a `evaluar`, `adoptada` o `descartada`.
