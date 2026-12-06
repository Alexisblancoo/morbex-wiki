---
type: debate
status: decidido
created: 2026-12-05
tags: [cobol, banca, base-de-datos, grafos, rag, decision]
---
# COBOL, nivel bancario, base de datos y grafos (RAG)
← [[Decisiones]] · [[2026-12-05 Stack web 2 - Next.js + FastAPI]]

Pregunta del fundador: ¿usamos COBOL?, ¿trabajamos a nivel de banco?, ¿qué base de datos?, ¿grafos de propiedades o RDF para RAG? Consultados por separado: **Codex, DeepSeek y Gemini**, más búsqueda web de Claude. **Los tres coincidieron en las cuatro respuestas.**

## 1. COBOL: no. Solo saber leer sus formatos si aparece un caso real
- COBOL sigue en los núcleos de muchos bancos. Las cifras más citadas son estimaciones de industria repetidas por blogs: unos 220.000 millones de líneas (Reuters, 2017), alrededor del 43 % de los núcleos bancarios de EE. UU. y la mayoría de las transacciones en cajeros. Hay que tratarlas como aproximadas.
- En Latinoamérica es común encontrar COBOL sobre IBM AS/400 (IBM i). Bantotal nació en AS/400 y está implantado en Bolivia. **No hay fuente pública que diga qué banco boliviano usa qué núcleo**, así que no lo afirmamos.
- MORBEX calcula y explica; no reemplaza ni opera el núcleo de un banco. Si algún día un banco nos entrega archivos de ancho fijo, en EBCDIC o descritos por *copybooks*, se escribe un lector en Python. Cero líneas de COBOL.

## 2. "Nivel bancario": adoptar ya lo que no cuesta; lo regulatorio, solo si movemos dinero
**Adoptado el 2026-12-05:**
- Aritmética decimal exacta para montos: `morbex/dinero.py`, con redondeo mitad hacia arriba igual que el BCB. Con `float`, `round(2.675, 2)` da 2,67; MORBEX da 2,68.
- Historial de pagos **de solo agregar** en Postgres: no se edita, no se borra y no se vacía. Las correcciones se hacen con un reverso que anula exactamente el pago original, y una clave de idempotencia evita duplicados.
- Tabla de auditoría inmutable.
- Separación de roles: la app entra con un usuario sin privilegios que no puede desactivar los candados. Lo encontró Codex.
- Fuente y fecha guardadas en cada tipo de cambio.

**Solo si MORBEX moviera dinero, guardara tarjetas o le vendiera a bancos:**
- ISO 20022, la mensajería entre bancos.
- PCI DSS, para datos de tarjetas.
- Licencia de empresa de tecnología financiera ante la ASFI (DS 5384 y su reglamento).
- Ley 393 si se captara dinero del público.
- SOC 2 o ISO 27001.
- Si un banco nos contratara como proveedor, el Reglamento de Seguridad de la Información de la ASFI (modificado en 2026, con requisitos de nube) exige que sus proveedores cumplan criterios de seguridad aunque no tengan licencia.
- **Bolivia no tiene una ley general de protección de datos personales** (2026): rige la Constitución (acción de protección de privacidad) y normas sectoriales. Igual minimizamos datos.

## 3. Base de datos: PostgreSQL como fuente de verdad y DuckDB para análisis
- **PostgreSQL:** usuarios, alertas, historial de pagos, auditoría y la serie canónica de tasas. Ofrece varios usuarios a la vez, `NUMERIC` exacto, triggers, roles y extensiones (pgvector, Apache AGE).
- **DuckDB** (ya en uso): cálculo y análisis. Admite un solo escritor, así que no sirve como base de la web. Se reconstruye siempre desde las fuentes.
- **SQLite:** sirve para un prototipo, pero no para la web con escrituras concurrentes.
- Esquema: `code/deploy/db/esquema.sql`, probado contra un Postgres 16 real con 5 tests automáticos.
- Despliegue: `code/deploy/docker/` (Compose con Postgres cerrado a internet, API, web y Caddy con HTTPS). Se prueba en la VM de Oracle.

## 4. Grafos para RAG: grafo de propiedades para buscar; RDF para intercambiar
- **Grafo de propiedades:** nodos y aristas con atributos (Neo4j, Apache AGE, DuckPGQ). Se consulta con Cypher, GQL (ISO/IEC 39075:2024) o SQL/PGQ. Es el modelo por defecto para aplicaciones y GraphRAG.
- **RDF:** triples sujeto-predicado-objeto, consultados con SPARQL; OWL agrega inferencia formal. FIBO es la ontología financiera de referencia, pero es demasiado grande para empezar. Lo fuerte de RDF es el intercambio con otros sistemas.
- **Estado de las herramientas:**
  - Kùzu está **archivado desde octubre de 2025**; existen forks como RyuGraph y LadybugDB.
  - DuckPGQ todavía es experimental.
  - Apache AGE sigue activo (1.7 en enero de 2026, con soporte para PG17 y PG18).
  - RedisGraph está descontinuado.
- **Hecho:** `morbex/grafo.py` construye el grafo de la biblioteca: 711 fichas, 40 áreas, 443 personas y 3.822 aristas. Tiene tres formas:
  - grafo de propiedades en tablas `grafo_nodos` y `grafo_aristas` (DuckDB hoy, Postgres mañana; mismo esquema que piden SQL/PGQ y AGE);
  - **RDF en Turtle con SKOS** (`code/datos/grafo/biblioteca.ttl`), validado con rdflib;
  - búsqueda GraphRAG local y determinista: las fichas que calzan con la pregunta más sus vecinas, explicando por qué entra cada una. Está disponible con `morbex grafo "pregunta"` y en `/api/biblioteca/buscar`.
- Siguiente paso: embeddings con pgvector para búsqueda híbrida. Apache AGE, solo si hace falta Cypher.

## Fuentes
- [AWS, modernización del núcleo bancario](https://aws.amazon.com/blogs/industries/modernizing-core-banking-systems-a-strategic-guide-for-financial-leaders/)
- [Forbes, modernización bancaria 2026](https://www.forbes.com/sites/davidparker/2026/07/13/right-platform-right-workload-the-banking-modernization-blueprint/)
- [DXC, COBOL en la banca](https://dxc.com/insights/knowledge-base/blogs/why-banks-still-rely-on-cobol-driven-mainframe-systems)
- [Bantotal (GeneXus)](https://www.genexus.com/en/company/success-stories/bantotal-the-platform-for-financial-institutions)
- [Tesis UNLP, de COBOL a núcleo moderno](https://sedici.unlp.edu.ar/bitstream/handle/10915/152115/Documento_completo.pdf?sequence=1)
- [Kùzu archivado (BigGo)](https://biggo.com/news/202510130126_KuzuDB-embedded-graph-database-archived)
- [RyuGraph](https://github.com/predictable-labs/ryugraph)
- [DuckPGQ](https://duckdb.org/community_extensions/extensions/duckpgq.html)
- [Apache AGE, notas de versión](https://age.apache.org/release-notes)
- [Neo4j, RDF frente a grafo de propiedades](https://neo4j.com/blog/knowledge-graph/rdf-vs-property-graphs-knowledge-graphs/)
- [TigerGraph, RDF frente a grafo de propiedades](https://www.tigergraph.com/blog/rdf-vs-property-graph-choosing-the-right-foundation-for-knowledge-graphs/)
- [FIBO](https://spec.edmcouncil.org/fibo/)
- [Opinión, Bolivia sin ley de datos (2026)](https://www.opinion.com.bo/tendencias/quien-queda-tus-datos-bolivia-todavia-tiene-ley-que-obligue-responder/20260916111314996213.html)
- [ASFI, boletín 72 (junio de 2026)](https://www.asfi.gob.bo/sites/default/files/2026-07/Bolet%C3%ADn%2072%20-%20junio%202026.pdf)
- [Ley 393 (ASFI)](https://www.asfi.gob.bo/sites/default/files/2025-07/Texto%20ordenado.pdf)
- [Concurrencia en DuckDB](https://duckdb.org/docs/current/connect/concurrency)
