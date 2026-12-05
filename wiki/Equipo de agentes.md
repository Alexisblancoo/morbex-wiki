---
type: concepto
status: activo
created: 2026-12-04
tags: [agentes, metodo]
---
# Equipo de agentes

Seis agentes son muchos. Cada uno tiene un rol para no pagar dos veces por el mismo trabajo ni recibir opiniones que se contradicen sin control.

| Agente | Rol principal | Úsalo para | No lo uses para |
|---|---|---|---|
| **Claude Code** | Arquitecto + integrador + cuidador del vault | Diseño del sistema, código principal, mantener el wiki y el log, síntesis de debates | Tareas masivas repetitivas |
| **Codex** | Revisor crítico / abogado del diablo | Debatir decisiones, revisar código (code review), tests, encontrar fallos | Ser el que decide solo |
| **Antigravity (CLI `agy` + IDE, cuenta Pro)** | Investigador + frontend | Investigar con contexto largo (PDFs, regulación, competencia), pasar la landing a Next.js | Lógica financiera crítica sin revisión |
| **OpenCode** | Ejecutor multi-modelo | Tareas acotadas del backlog con modelos baratos, scripts, refactors pequeños | Decisiones de arquitectura |
| **Hermes Agent** | Operador 24/7 | Jobs programados (ingesta diaria, informes semanales), monitoreo, recordatorios | Escribir el núcleo del producto |
| **Mistral Vibe** | Segunda opinión + tareas en lote | Traducciones, contenido de marketing, segunda revisión independiente | Fuente única de verdad |

## Cómo se llama a cada uno desde la terminal (verificado 2026-12-04)
- Codex: `codex exec --skip-git-repo-check "prompt" < /dev/null` (sin `< /dev/null` se queda esperando entrada)
- OpenCode: `opencode`
- Antigravity: `agy` (v1.5) o el IDE
- Hermes Agent y Mistral Vibe: **no están en el PATH**. Se usan desde su propia app por ahora.

## Qué modelo para qué (prueba del 2026-12-05)
Misma tarea para todos: explicar el reporte del día en ≤110 palabras a un comerciante de Los Pozos, usando **solo** los números dados y sin consejos. Revisado con `code/src/morbex/validador.py`.

| Modelo (cómo se llama) | Resultado | Rol asignado |
|---|---|---|
| **Gemini 4 Hydrogen** (`agy --model gemini-4-hydrogen-medium -p=...`) | El mejor texto: claro, explica P2P, incluye la verificación. 0 números inventados. ~90 s | **Redactor en lenguaje simple** (borradores, textos para clientes) |
| Gemini 4 Carbon (`gemini-4-carbon-medium`) | El más local ("cabalito"). 0 inventados. Muy lento (~250 s) | Tono y estilo cuando no hay apuro |
| Gemini 4 Neon (`gemini-4-neon-medium`) | Bueno, 0 inventados | Respaldo de Hydrogen |
| **DeepSeek v4.1 flash free** (`opencode run -m opencode/deepseek-v4.1-flash-free`) | Texto bueno, pero usó "compra y vende" (el validador lo frena). En código: escribió `validador.py` + 46 tests sin errores | **Programador de piezas con especificación exacta + tests** |
| MiMo v2.6 flash free (`opencode/mimo-v2.6-flash-free`) | Corto y correcto | Respaldo gratis |
| **GLM** (`opencode run -m "openrouter/~z-ai/glm-flash-latest"`) | Prueba del 2026-12-05: responde rápido, pero **inventó un dato**: dijo que el dólar oficial está fijo desde 2011, cuando desde junio de 2026 es flexible. **Cobra por uso** (OpenRouter) | **Segunda opinión de código y tareas mecánicas en lote** (renombrar, reformatear, traducir). Nunca para hechos de Bolivia ni números |
| **Qwen 3 VL** (OpenRouter, ve imágenes) | No probado aún. **Cobra por uso** | Candidato para revisar capturas y gráficos |
| **Qwen 3 (14B / 30B-A3B)**, modelos abiertos | No probado aún | **Candidatos al cerebro propio de MORBEX (fase 2):** se pueden instalar en el servidor de Oracle y no cobran por pregunta. Hay que compararlos antes con el validador |
| **Codex** | — | Revisor crítico, auditor, debates |
| **Claude Code** | — | Arquitecto: integra, decide lo técnico, revisa todo antes de subir |

> Antigravity y OpenCode free funcionan con la sesión del fundador: **no corren en GitHub Actions**. Para que MORBEX redacte solo cada mañana hace falta una API con clave (candidata: Gemini API de Google AI Studio, ver [[debates/2026-12-05 Claude vs Codex - siguiente gran paso]]).

## Ver videos de YouTube (2026-12-05)
- **Gemini con permiso total** (`agy --dangerously-skip-permissions`), autorizado por el fundador el 2026-12-05. Corre en una carpeta aislada del scratchpad: baja el video con yt-dlp, lo mira fotograma a fotograma, escucha el audio y borra el video al terminar.
- Tarda unos 10 minutos por video. Se corren 4 en paralelo.
- **Riesgo:** con ese permiso Gemini puede ejecutar cualquier comando en la PC. Por eso se usa solo para analizar videos, con instrucciones de no salir de su carpeta.

## Protocolo de debate
1. Claude (u otro) escribe la **propuesta** en `debates/AAAA-MM-DD <tema>.md`.
2. Codex responde con **riesgos, recortes y veredicto** (vía `codex exec`).
3. Si no hay acuerdo, se pide una tercera opinión (Gemini o Mistral).
4. Claude escribe la **síntesis**: en qué coinciden, en qué no y las acciones que salen.
5. **El fundador decide** y se registra en [[Decisiones]].

### Plantilla
```markdown
## Propuesta
## Respuesta de <agente>
## Síntesis
- Coinciden:
- Diferencias:
- Acciones → [[Backlog]]
## Decisión del fundador
```

Relacionado: [[Metodo LLM wiki]]
