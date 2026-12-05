---
type: concepto
status: activo
id: fuga-de-datos-data-leakage
titulo: "Fuga de datos (data leakage)"
ingles: "Data leakage"
tipo: concepto
area: "Inteligencia artificial y datos"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Inteligencia artificial y datos]]"
autores: []
obras: []
relacionados: ["conjunto-de-entrenamiento-validacion-y-prueba", "sobreajuste", "prueba-retrospectiva-backtesting", "calidad-de-datos", "reproducibilidad-y-trazabilidad-de-calculos"]
sinonimos: ["fuga de datos", "data leakage", "filtracion de datos", "contaminacion de prueba", "fuga de informacion en modelos"]
fuentes: []
tags: [biblioteca, inteligencia-artificial-y-datos]
---
# Fuga de datos (data leakage)

## En una frase
Error metodológico que ocurre cuando información del futuro o del conjunto de prueba se cuela en el entrenamiento, inflando artificialmente el desempeño del modelo.

## Explicación
En analítica y aprendizaje automático, la fuga de datos no se refiere a un robo informático, sino a una contaminación silenciosa al construir modelos. Ocurre cuando el algoritmo recibe durante el entrenamiento variables que en la práctica real no estarían disponibles al momento de tomar la decisión, o cuando estadísticas del conjunto de prueba —como promedios o escalas— se calculan antes de separar los datos. El efecto es engañoso: en laboratorio el modelo parece extraordinariamente certero porque está leyendo pistas del resultado que intentaba predecir. Sin embargo, al ponerse en marcha con operaciones reales del día a día, esas pistas desaparecen y el desempeño se desploma. Detectar fugas exige revisar cuidadosamente la línea de tiempo de cada dato y verificar qué información existía realmente antes del evento que se quiere estimar.

## Ejemplo
Supongamos una mayorista de Santa Cruz que entrena un modelo sobre 500 clientes para predecir impagos. Incluye por descuido el campo «cantidad de llamadas de cobranza», un dato que solo existe después del atraso. En pruebas el modelo acierta 480 de 500 casos (96 %), pero con clientes nuevos sin historial de cobranza cae a 280 aciertos (56 %).

## Para su negocio
Invita a desconfiar de resultados demasiado buenos en pruebas históricas y a preguntar exactamente en qué fecha se genera cada dato usado por el modelo. Comprobar el orden temporal evita basar decisiones operativas en indicadores que solo funcionan mirando hacia atrás.

## Relacionados
[[Conjunto de entrenamiento, validación y prueba]] · [[Sobreajuste]] · [[Prueba retrospectiva (backtesting)]] · [[Calidad de datos]] · [[Reproducibilidad y trazabilidad de cálculos]]
