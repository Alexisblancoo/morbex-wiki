---
type: concepto
status: activo
created: 2026-12-05
tags: [metodo, llm-wiki, memoria, investigacion]
---
# Modelos de trabajo parecidos al LLM-wiki de Karpathy

Investigación del 2026-12-05 (búsqueda web + lectura directa de los textos originales). Debate con Codex: [[2026-12-05 Claude vs Codex - modelos de trabajo]].

## 1. El original: LLM-wiki de Karpathy (gist del 4 abr 2026)
- **Tres capas:** `raw/` (fuentes, inmutables) → `wiki/` (la IA la escribe) → **esquema** (`CLAUDE.md`/`AGENTS.md`, reglas que crecen).
- **Tres operaciones:** *ingest* (una fuente toca 10–15 páginas), *query* (responder citando y **guardar las buenas respuestas como páginas nuevas**), *lint* (contradicciones, datos viejos, páginas huérfanas, conceptos sin página, enlaces faltantes).
- `index.md` = catálogo por categoría; `log.md` = cronológico con prefijo fijo `## [AAAA-MM-DD] tipo | título` para poder filtrarlo con grep.
- Herramientas: Obsidian (grafo, Dataview, Marp), Web Clipper, git, y `qmd` (buscador local BM25 + vectores) cuando el índice no alcanza (~100 fuentes).

## 2. Variantes y alternativas
| Modelo | Idea central | Qué nos sirve |
|---|---|---|
| **LLM Wiki v2** (rohitg00) | Confianza por dato, *supersesión* explícita (lo nuevo reemplaza y enlaza lo viejo), olvido gradual, grafo tipado (usa, depende de, contradice, reemplaza), hooks por evento, auditoría | Supersesión y trazabilidad: **sí**. Puntajes decimales de confianza: los críticos los llaman "falsa precisión" → usar niveles (alta/media/baja) |
| **OKF spec** (Google Cloud) / **YANP** | Estándar de carpetas y frontmatter con procedencia y nivel de confianza | Modelo para nuestro frontmatter (`fuentes`, `verificado_por`, `fecha`) |
| **A-MEM** (Zettelkasten para agentes) | Notas atómicas que se re-enlazan al llegar notas nuevas | Ya lo hacemos con la biblioteca (1 ficha = 1 idea) |
| **GraphRAG / HippoRAG** | Grafo de entidades + búsqueda | Útil cuando haya miles de fichas; hoy alcanza con índice + wikilinks |
| **Zep / Graphiti** | Grafo *temporal*: cada hecho tiene "válido desde / hasta" | **Muy útil para normas bolivianas** (RD 88 → RD 142, tasas que cambian) |
| **Mem0 / Letta / Cognee** | Capas de memoria para agentes (preferencias, memoria por niveles, grafos desde documentos) | No ahora: suman infraestructura y costo |
| **Knowledge Compounding** (arXiv 2604.11243) | Medición: el wiki ahorró 84,6 % de tokens vs RAG en 4 consultas (proyección, muestra chica) | Argumento a favor de nuestro enfoque; evidencia débil |

## 3. Modelos de pensamiento (para la biblioteca y para el producto)
- **Munger, "celosía de modelos mentales":** modelos básicos de varias disciplinas, conectados; primero ver qué modelos aplican, luego qué sesgos nos afectan. → área *Modelos de pensamiento* y *Economía conductual*.
- **Tetlock, superpronosticadores:** partir del caso base (vista externa), descomponer la pregunta en partes estimables (*fermi-izar*), ajustar con lo particular. → MORBEX no pronostica, pero puede mostrar el **caso base**: "en los 112 días del régimen, el oficial cambió más de 1 % en un día X veces".
- **Diario de decisiones:** anotar qué se decidió, con qué datos y qué se esperaba, y revisarlo después. → posible función: *diario cambiario* del importador (registro, sin consejos), junto al historial de pagos.

## 4. Ecosistema financiero abierto (referencia)
| Proyecto | Qué es | Lección |
|---|---|---|
| **FIBO** (EDM Council, OMG) | Ontología formal de conceptos financieros (RDF/OWL), revisión trimestral | Vocabulario estándar para nombrar conceptos de la biblioteca |
| **OpenBB** | Plataforma de datos para analistas y agentes (MCP, API) | Capa de datos; casi sin datos de Bolivia |
| **FinGPT** | Modelos y datasets financieros abiertos | No lo necesitamos: no usamos LLM en el cálculo |
| **FinRobot** | Agentes financieros con LLM | Una revisión independiente encontró **valores y precios equivocados** → confirma nuestro principio: los números los calcula código |

## Fuentes
[Gist de Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) · [LLM Wiki v2](https://gist.github.com/rohitg00/2067ab416f7bbe447c1977edaaa681e2) · [awesome-llm-wiki](https://github.com/gavischneider/awesome-llm-wiki) · [Knowledge Compounding (arXiv)](https://arxiv.org/abs/2604.11243) · [AAIF: LLM wiki como memoria](https://aaif.io/blog/karpathys-llm-wiki-as-agent-memory) · [investigación akitaonrails](https://github.com/akitaonrails/ai-memory/blob/main/docs/research-karpathy-llm-wiki.md) · [GAAMA (arXiv)](https://arxiv.org/pdf/2603.27910) · [¿Hace falta GraphRAG? (arXiv)](https://arxiv.org/pdf/2604.09666) · [Comparativa memorias (Atlan)](https://atlan.com/know/best-ai-agent-memory-frameworks-2026/) · [Foro Letta](https://forum.letta.com/t/agent-memory-letta-vs-mem0-vs-zep-vs-cognee/88) · [Munger, Farnam Street](https://fs.blog/munger-worldly-wisdom/) · [Commoncog FAQ modelos mentales](https://commoncog.com/the-mental-model-faq/) · [Superpronosticadores (AI Impacts)](https://aiimpacts.org/evidence-on-good-forecasting-practices-from-the-good-judgment-project/) · [Commoncog Tetlock](https://commoncog.com/how-the-superforecasters-do-it) · [FIBO](https://spec.edmcouncil.org/fibo/) · [FIBO GitHub](https://www.github.com/edmcouncil/fibo) · [FinRobot](https://github.com/ai4finance-foundation/finrobot) · [Benchmark AIMultiple](https://aimultiple.com/agentic-ai-finance) · [Agentes financieros abiertos](https://www.agentpit.io/en/open-source-financial-agent)

Las comparativas de memorias de agentes y de FinRobot son en buena parte de blogs o de los mismos vendedores: tómalas como orientación.
