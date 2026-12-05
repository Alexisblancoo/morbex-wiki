---
type: concepto
status: activo
id: valores-faltantes
titulo: "Valores faltantes"
ingles: "Missing values"
tipo: concepto
area: "Ciencia de datos y Python"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Ciencia de datos y Python]]"
autores: []
obras: []
relacionados: ["limpieza-de-datos", "calidad-de-datos", "dataframe", "valores-atipicos"]
sinonimos: ["valores faltantes", "datos faltantes", "valor nulo", "nan"]
fuentes: []
tags: [biblioteca, ciencia-de-datos-y-python]
---
# Valores faltantes

## En una frase
Ausencias en una tabla que indican que un dato no fue registrado, no aplica o se perdió.

## Explicación
Un valor faltante es la ausencia de un dato en una celda donde se esperaba información. Puede significar que el dato no se registró, que no existía para ese caso, que el cliente no respondió o que una transformación lo perdió. En Python y pandas suele representarse con None, NaN o NaT, y cada uno tiene reglas propias. Ignorarlos puede sesgar promedios y conteos; eliminarlos sin analizar puede borrar justamente los casos difíciles. Una práctica razonable es medir cuántos faltan por columna, entender la causa y decidir entre conservarlos, reemplazarlos por un valor estimado o excluirlos, dejando constancia. La imputación con un promedio reduce la variabilidad y puede ocultar diferencias; la exclusión cambia el tamaño de la muestra. No hay una solución universal: la decisión depende del uso previsto.

## Ejemplo
Una tienda de Los Pozos registra 200 ventas y encuentra 20 sin teléfono. Si usa las 180 completas y esas ventas suman 5.400 dólares, el promedio es 30 dólares. Si las 20 faltantes tuvieran otro promedio, el resultado cambiaría. La tienda documenta que excluyó 20 casos.

## Para su negocio
Ayuda a distinguir entre un dato que falta porque no se preguntó, uno que no aplica y uno que se perdió, antes de aceptar un promedio o un total.

## Relacionados
[[Limpieza de datos]] · [[Calidad de datos]] · [[DataFrame]] · [[Valores atípicos]]
