---
type: concepto
status: activo
id: ingenieria-de-prompts
titulo: "Ingeniería de prompts"
ingles: "Prompt engineering"
tipo: concepto
area: "Inteligencia artificial y datos"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Inteligencia artificial y datos]]"
autores: []
obras: ["Language Models are Few-Shot Learners (2020)"]
relacionados: ["modelos-de-lenguaje-llm-y-alucinaciones", "generacion-aumentada-por-recuperacion-rag", "escritura-clara-y-lenguaje-llano", "reproducibilidad-y-trazabilidad-de-calculos"]
sinonimos: ["ingenieria de prompts", "prompting", "prompts", "instrucciones para ia", "prompt engineering"]
fuentes: []
tags: [biblioteca, inteligencia-artificial-y-datos]
---
# Ingeniería de prompts

## En una frase
Práctica de redactar y estructurar instrucciones claras para obtener respuestas más precisas, verificables y consistentes de un modelo de lenguaje.

## Explicación
Un modelo de lenguaje genera texto continuando el patrón que percibe en la instrucción recibida, llamada prompt. Cuando la instrucción es vaga, la respuesta también suele ser genérica o imprecisa. La ingeniería de prompts consiste en diseñar esas instrucciones con método: definir el objetivo concreto, aportar contexto relevante, especificar el formato de salida —como una tabla o una lista breve—, fijar límites claros y, cuando ayuda, incluir dos o tres ejemplos del resultado esperado. También abarca técnicas como pedir al modelo que razone paso a paso o que indique explícitamente cuándo le falta información para responder. Aunque no elimina las limitaciones ni las posibles invenciones del modelo, probar y refinar instrucciones de manera sistemática convierte una herramienta improvisada en un procedimiento repetible y medible.

## Ejemplo
Supongamos una importadora en Santa Cruz que compara 20 cotizaciones de proveedores al mes. Con una orden vaga como «resuma esto», obtiene párrafos dispares en 12 de los 20 casos. Al usar una plantilla fija que pide 4 columnas exactas —producto, incoterm, plazo y total— logra resúmenes uniformes en 19 de las 20 cotizaciones, un 95 %.

## Para su negocio
Recuerda que la calidad de lo que devuelve una herramienta de texto depende en gran medida de la claridad con que se formula el encargo. Estandarizar instrucciones probadas ahorra tiempo de revisión y facilita detectar cuándo el sistema comete errores.

## Referencias
- Obra: Language Models are Few-Shot Learners (2020)

## Relacionados
[[Modelos de lenguaje (LLM) y alucinaciones]] · [[Generación aumentada por recuperación (RAG)]] · [[Escritura clara y lenguaje llano]] · [[Reproducibilidad y trazabilidad de cálculos]]
