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
