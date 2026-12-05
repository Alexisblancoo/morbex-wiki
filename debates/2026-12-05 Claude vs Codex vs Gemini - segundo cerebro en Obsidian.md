---
type: debate
status: decidido
created: 2026-12-05
tags: [debate, obsidian, plugins]
---
# Debate 009: ampliar Obsidian como segundo cerebro

**Origen:** el fundador vio un video de "segundo cerebro" (jardín digital, refrigerador de ideas, cuarto de estudio, mapas de contenido, etiquetas de estado, propiedades arriba/relacionado, plantillas de diario y de lectura) y pasó los temas CSS de CyanVoxel.

## Propuesta de Claude
- Plugins núcleo.
- Templater, Omnisearch y Excalidraw.
- Snippets de CyanVoxel.
- Diario, plantillas, refrigerador, cuarto de estudio y un mapa por área con `arriba`.

## Codex
- "Mantendría solo los plugins necesarios": pueden leer y modificar el vault.
- El diario y las ideas son **zonas de entrada**, fuera de lo que procesan los agentes.
- **Un único dueño** para `arriba` y los mapas: el compilador.
- Plugins de a uno y con respaldo. Las "dos semanas" son una regla de revisión, no algo automático.

## Gemini (Hydrogen)
- Fechas ISO en el diario.
- "Excalidraw es incómodo en móvil (Canvas basta)". Omnisearch sobra con ~600 notas.
- Plantillas núcleo y Templater se solapan: hay que quedarse con uno.
- Sumar una revisión semanal para que el refrigerador no sea "un cementerio".
- Riesgo: conflictos de Syncthing en `.obsidian/`.

## Síntesis (lo que se hizo)
1. **Un solo plugin de la comunidad: Templater 2.27.0** (release oficial, funciona en iOS). Se apagó Plantillas del núcleo.
   - Sin Excalidraw ni Omnisearch: los esquemas van en Canvas.
2. **Snippets MIT de CyanVoxel:** Daily Note Themes (color por día) y Notebook Backgrounds (el [[Atlas]] usa `page-blueprint`).
3. **Estructura nueva:**
   - [[Atlas]], [[Cuarto de estudio]], [[Refrigerador de ideas]] con 7 ideas reales y [[Revisión semanal]];
   - `diario/AAAA/AAAA-MM-DD.md`;
   - 4 plantillas;
   - marcadores para el celular.
4. **Biblioteca:** un mapa por área (`Mapa - <Área>`) y `arriba` en cada ficha, generados por el compilador.
5. **Reglas en el `CLAUDE.md` del vault:**
   - el diario es personal;
   - los agentes no tocan los mapas;
   - no se suman plugins sin debate.
