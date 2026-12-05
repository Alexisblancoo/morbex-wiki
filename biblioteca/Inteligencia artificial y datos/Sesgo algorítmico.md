---
type: concepto
status: activo
id: sesgo-algoritmico
titulo: "Sesgo algorítmico"
ingles: "Algorithmic bias"
tipo: concepto
area: "Inteligencia artificial y datos"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Inteligencia artificial y datos]]"
autores: ["Batya Friedman", "Helen Nissenbaum", "Cathy O'Neil"]
obras: ["Bias in Computer Systems (1996)", "Weapons of Math Destruction (2016)"]
relacionados: ["calidad-de-datos", "explicabilidad-de-modelos-xai", "gobernanza-de-datos", "sesgo-de-supervivencia", "sesgo-de-confirmacion"]
sinonimos: ["sesgo algoritmico", "discriminacion algoritmica", "sesgo en ia", "sesgo de modelos", "algorithmic bias"]
fuentes: []
tags: [biblioteca, inteligencia-artificial-y-datos]
---
# Sesgo algorítmico

## En una frase
Desviación sistemática en las decisiones de un modelo que favorece o perjudica injustamente a ciertos grupos por fallas en los datos o en su diseño.

## Explicación
Un algoritmo no tiene intenciones ni prejuicios propios, pero aprende de registros humanos, reglas comerciales pasadas y decisiones de diseño. Cuando los datos históricos están incompletos, excluyen a ciertos perfiles o reflejan prácticas desiguales anteriores, el modelo absorbe esas distorsiones y las aplica de forma repetida y a gran velocidad. El sesgo algorítmico también surge al elegir mal el objetivo: por ejemplo, medir la calidad de un proveedor solo por su historial en una plataforma nueva deja fuera a empresas sólidas que recién ingresan. A diferencia de un error humano aislado, un modelo sesgado puede afectar miles de solicitudes de crédito, selección de personal o fijación de condiciones comerciales bajo una apariencia de objetividad matemática. Controlarlo requiere auditar los datos de origen, revisar resultados por segmentos y mantener supervisión humana.

## Ejemplo
Supongamos una distribuidora en Santa Cruz que automatiza la aprobación de créditos comerciales usando 1.000 expedientes históricos concentrados en el casco viejo. Al evaluar 200 solicitudes de tiendas nuevas en zonas periféricas, el modelo rechaza 160 (80 %) por falta de historial en esa zona, aunque 140 de ellas tenían balances sanos y garantías equivalentes.

## Para su negocio
Recuerda que automatizar una decisión no la vuelve automáticamente justa ni precisa. Revisar qué grupos quedan excluidos o penalizados por un sistema automático protege tanto la reputación de la empresa como la detección de buenos clientes o proveedores.

## Referencias
- Autor: Batya Friedman
- Autor: Helen Nissenbaum
- Autor: Cathy O'Neil
- Obra: Bias in Computer Systems (1996)
- Obra: Weapons of Math Destruction (2016)

## Relacionados
[[Calidad de datos]] · [[Explicabilidad de modelos (XAI)]] · [[Gobernanza de datos]] · [[Sesgo de supervivencia]] · [[Sesgo de confirmación]]
