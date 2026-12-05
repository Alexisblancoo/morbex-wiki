---
type: debate
status: decidido
created: 2026-12-05
tags: [debate, matematicas, auditoria, producto]
---
# Claude vs Codex: matemáticas, auditorías y cálculo en el bot

## Pedido del fundador
Un avance "gigantesco" en matemáticas (que resuelva "problemas imposibles"), literatura y auditorías; Euler, Riemann, Gauss, Dirac, Cauchy; convergencia, Fourier, Hilbert, variedades, Stokes.

## Aclaración honesta (Claude)
El bot no usa LLM (decisión del fundador por costos y seguridad), así que no razona problemas nuevos ni puede resolver problemas abiertos. Lo que sí puede: biblioteca verificada + cálculo exacto por código.

## Propuesta de Claude
A. `/calc` financiero (interés compuesto, tasa efectiva, cuota francesa, VAN, TIR) · B. `/auditoria` (manifiesto del día) · C. Auditoría de la biblioteca (registro de correcciones) · D. Benford sobre montos del BCB.

## Respuesta de Codex (resumen fiel)
Para el importador, el mayor valor es entender costos, financiamiento y de dónde salen las cifras. Las fichas amplían la biblioteca, pero su cantidad no demuestra que sea más útil ni más confiable: priorizaría las que expliquen operaciones reales de importación y conceptos que el bot usa.

**Propuesta**

- **A. `/calc` financiero:** útil si cada cálculo responde a una decisión concreta. Empezaría por interés compuesto, tasa efectiva y cuota francesa con tabla. VAN puede servir para comparar costos en el tiempo si los flujos están claros. Dejaría TIR para después: puede haber varias TIR o ninguna, y mostrar una sola como respuesta puede inducir a error. Usar `Decimal` ayuda con la aritmética, pero no evita resultados engañosos por supuestos o redondeo.
- **B. `/auditoria`:** alta prioridad. Mostrar manifiesto, fuentes, hash, versión de reglas y resultado de verificación hace las cifras más comprobables. Hay que explicar qué acredita cada campo: un hash permite detectar cambios, pero por sí solo no demuestra que la fuente sea correcta ni que el cálculo esté bien.
- **C. Auditoría de la biblioteca:** valiosa para mantenimiento interno; utilidad baja para el importador salvo que las fichas sean parte central del producto. Mantener registro y estado por ficha evita presentar borradores como conocimiento verificado. Aclarar qué significa “verificada” y conservar historial de cambios.
- **D. Benford:** no lo presentaría como detector de fraude. Puede ser una señal exploratoria para ciertos conjuntos de datos, pero importes sujetos a límites, redondeos, selección o pocos registros pueden no seguir esa distribución. Etiquetarlo como chequeo experimental de calidad y no como veredicto.

**Orden recomendado:** B primero; luego `/calc` con cálculos acotados y ejemplos revisados; después depurar y verificar las fichas más relevantes; D solo como análisis interno con límites documentados. Mantener la regla de que el código calcula y toda salida expone supuestos, unidades, redondeo y fuente.

#### Acciones acordables

1. Definir para `/calc` entradas, moneda, periodicidad, redondeo y tratamiento de datos inválidos antes de implementarlo.
2. Publicar en `/auditoria` el manifiesto y una explicación breve de qué comprueba —y qué no— cada campo.
3. Clasificar las fichas por relevancia para importadores y estado de revisión; no usar “verificada” sin criterio explícito.
4. Probar Benford fuera del flujo visible del bot y documentar cuándo no aplica; no atribuir fraude a desviaciones.
5. Posponer TIR hasta decidir cómo detectar y comunicar casos múltiples o indeterminados.

## Revisión de seguridad de `/mate` (Codex)
Sin vía clara de ejecución de código (lista blanca de caracteres y nombres + subproceso). Riesgos medios: expresiones gigantes (9^9^9^9) → **corregido** con límites de tamaño; formateo de E/I → **corregido**; etiqueta de Taylor → **corregida** ("polinomio de grado ≤ n").

## Síntesis y estado
- [x] `/auditoria` con explicación de qué acredita cada dato (y qué no)
- [x] `/calc`: interés compuesto, tasa efectiva, cuota francesa con tabla, VAN. **TIR pospuesta** (puede no existir o haber varias)
- [x] [[Auditoría de la biblioteca]]: registro de correcciones de Codex
- [x] Benford solo como análisis interno: [[Auditoria de datos BCB - Benford y concentracion]] (MAD 0,0073, conformidad aceptable; no es detector de fraude)
- [x] Hallazgo nuevo: concentración. En 5 de 112 días un solo grupo (banco + precio) superó el 50 % del monto. Indicador neutral en `/dolar`, sin nombrar bancos
- [x] `/mate`: cálculo simbólico exacto (SymPy) — derivadas, integrales, límites, ecuaciones, series y convergencia, Taylor
