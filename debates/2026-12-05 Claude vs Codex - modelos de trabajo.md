---
type: debate
status: decidido
created: 2026-12-05
tags: [debate, metodo, llm-wiki]
---
# Claude vs Codex: qué adoptar de los modelos de trabajo

Base: [[Modelos de trabajo - investigacion]]

## Propuesta de Claude
1. `morbex lint` determinista (enlaces rotos, huérfanas, frontmatter, fichas sin fuente) en tests y CI.
2. Procedencia en fichas (fuentes, verificado_por, fecha, confianza alta/media/baja) y supersesión de normas (vigente_desde/hasta).
3. log.md con prefijo grep-able de Karpathy.
4. Canvas y grafos por área; tablas comparativas (escuelas de pensamiento, Incoterms).
5. Producto: "caso base" (Tetlock) en el bot y "diario cambiario".
6. Más adelante: qmd y FIBO.

## Respuesta de Codex (resumen fiel)
### Dictamen

La propuesta tiene buenas piezas, pero también refleja el impulso de construir una wiki avanzada antes de demostrar qué ayuda al importador. El cuello de botella hoy no es el grafo: es que el bot responda con datos actuales, trazables y útiles para una decisión operativa, y que el fundador valide manualmente los reportes antes de mostrar el producto fuera. Eso ya aparece en el índice y en el log.

**Ordenaría así:**

1. **Auditoría de fichas y fuentes primero.** La biblioteca creció a 82 fichas con varios redactores; el log registra seis correcciones de Codex. Es una señal para medir errores, no para asumir que la biblioteca está lista para escalar. Revisaría una muestra de las fichas más relevantes para importadores y todas las que afirmen datos o reglas de Bolivia. En especial, contrastaría normas, tasas y tributos con fuentes primarias y fechas de vigencia. La nota de investigación no demuestra por sí sola la exactitud de esas fichas.
2. **Procedencia y vigencia, acotadas al conocimiento crítico.** Añadir fuente, fecha de verificación y responsable a las fichas de Bolivia y a las afirmaciones sensibles al tiempo. “Confianza” puede ser útil, pero por afirmación y con criterios claros; asignar alta/media/baja a una página entera da una falsa sensación de certeza. Para normas, registrar qué reemplaza a qué y desde cuándo. La investigación no prueba que haga falta adoptar Graphiti.
3. **Lint pequeño y determinista.** Empezaría por enlaces rotos, frontmatter, fichas sin fuente y páginas huérfanas. “Conceptos mencionados sin página” necesita una lista explícita de conceptos; intentar detectarlos automáticamente generará ruido. Ejecutarlo en CI solo cuando los criterios den pocos falsos positivos.
4. **Probar un caso base concreto.** “Más de 1 % en un día” requiere definir serie, días incluidos, fórmula, redondeo y fuente; además, 112 días no equivalen necesariamente a 112 observaciones comparables. Mostrar conteo y método, sin insinuar pronóstico. El diario cambiario puede servir, pero primero como registro privado sencillo, con exportación y borrado: pagos y decisiones son datos delicados.
5. **Dejar para después Canvas, tablas amplias, qmd y FIBO.** Las escuelas de pensamiento y Munger pueden enriquecer la biblioteca, pero hoy dispersan el foco de importadores cruceños. FIBO y búsqueda semántica no resuelven una necesidad acreditada con 82 fichas. Cambiar el formato del log también es secundario y puede romper convenciones actuales.

#### Acciones acordables

1. Auditar fichas prioritarias de Bolivia contra fuentes primarias y documentar errores encontrados.
2. Definir campos mínimos de procedencia y vigencia para fichas sensibles al tiempo.
3. Implementar primero el lint estructural de bajo ruido y medir sus falsos positivos.
4. Especificar el cálculo del caso base y validarlo con los datos disponibles.
5. Posponer grafos, Canvas, qmd y FIBO hasta que una necesidad real del uso los justifique.

## Síntesis
- **De acuerdo:** lint pequeño y de bajo ruido primero (hecho: 112 notas, 1 roto, 2 huérfanas, sin falsos positivos); procedencia y vigencia **solo** para fichas de Bolivia y datos que cambian; auditar las fichas de Bolivia contra fuentes primarias antes de mostrarlas; definir bien el cálculo del "caso base" antes de mostrarlo.
- **Pospuesto:** Canvas, qmd, FIBO y cambio de formato del log. El grafo de Obsidian ya muestra las relaciones gratis gracias a los wikilinks de las fichas.
- **Diario cambiario:** registro privado sencillo, con exportación y borrado, porque son datos delicados.

## Acciones
- [x] `morbex lint` (enlaces rotos, huérfanas, frontmatter)
- [ ] Campos `fuentes`, `verificado`, `vigente_desde` en fichas de Bolivia
- [ ] Auditoría de fichas de Bolivia contra fuentes primarias (SIN, BCB, ASFI, Aduana)
- [ ] Especificar y validar el "caso base"
