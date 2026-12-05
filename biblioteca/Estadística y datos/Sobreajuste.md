---
type: concepto
status: activo
id: sobreajuste
titulo: "Sobreajuste"
ingles: "Overfitting"
tipo: concepto
area: "Estadística y datos"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Estadística y datos]]"
autores: []
obras: []
relacionados: ["prueba-retrospectiva-backtesting", "regresion-lineal", "sesgo-de-supervivencia", "significancia-estadistica-y-valor-p"]
sinonimos: ["overfitting", "sobreentrenamiento", "ajuste excesivo", "memorizacion de datos"]
fuentes: []
tags: [biblioteca, estadistica-y-datos]
---
# Sobreajuste

## En una frase
Error que ocurre cuando un modelo se adapta tanto al ruido de los datos pasados que falla al predecir casos nuevos.

## Explicación
El sobreajuste sucede cuando una regla de decisión, fórmula o modelo estadístico se vuelve excesivamente complejo y termina memorizando las peculiaridades aleatorias de los datos históricos en lugar de capturar la relación verdadera que los genera. En apariencia, el modelo luce impecable porque explica casi el 100 % de lo ocurrido en el pasado. Sin embargo, cuando se aplica a clientes nuevos, meses futuros o mercados distintos, su desempeño cae bruscamente porque las coincidencias aleatorias del pasado no vuelven a repetirse igual. Este riesgo aumenta cuando se usan muchas variables explicativas frente a pocos registros disponibles, o cuando se ajustan decenas de parámetros hasta que el historial calce a la fuerza. Para prevenirlo, se evalúa el modelo con datos separados que no se usaron durante su construcción.

## Ejemplo
Supongamos un importador de llantas en Santa Cruz que crea una regla con doce condiciones según el clima y los feriados del año pasado para explicar 20 pedidos grandes. Al probarla este año, la regla falla porque solo memorizó coincidencias irrepetibles.

## Para su negocio
Previene confiar en explicaciones complejas o fórmulas hechas a la medida del historial pasado, impulsando a poner a prueba toda regla de negocio con datos nuevos antes de adoptarla.

## Relacionados
[[Prueba retrospectiva (backtesting)]] · [[Regresión lineal]] · [[Sesgo de supervivencia]] · [[Significancia estadística y valor p]]
