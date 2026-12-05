---
type: concepto
status: activo
id: cointegracion
titulo: "Cointegración"
ingles: "Cointegration"
tipo: concepto
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Clive Granger", "Robert F. Engle", "Søren Johansen"]
obras: ["Co-Integration and Error Correction: Representation, Estimation, and Testing (1987)"]
relacionados: ["series-de-tiempo", "correlacion-no-implica-causalidad", "regresion-lineal", "paridad-del-poder-adquisitivo"]
sinonimos: ["equilibrio de largo plazo", "correccion de errores", "regresion espuria"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Cointegración

## En una frase
Es una propiedad estadística donde dos o más series no estacionarias mantienen un vínculo estable a largo plazo que corrige sus desvíos temporales.

## Explicación
Muchas series económicas —como precios, costos o tipos de cambio— deambulan sin un promedio fijo (caminatas aleatorias o series no estacionarias). Si se aplica una regresión lineal directa entre dos series independientes de este tipo, es fácil obtener correlaciones altas completamente falsas, conocidas como regresiones espurias. Clive Granger y Robert Engle demostraron en 1987 que existe una excepción fundamental: dos series están cointegradas cuando ambas vagan individualmente, pero cierta combinación lineal entre ellas (como su diferencia Y_t - β × X_t) permanece estable alrededor de un equilibrio. Si se alejan temporalmente, fuerzas económicas —llamadas mecanismos de corrección de errores— tienden a acercarlas de nuevo. Distinguir correlación pasajera de cointegración evita confundir coincidencias estadísticas con equilibrios estructurales reales.

## Ejemplo
Supongamos el precio de la harina importada (X) y el precio del pan al por mayor (Y), ambos variables cada mes. Si Y - 1,2X oscila siempre alrededor de 10 dólares, están cointegrados: aunque ambos suban a lo largo de los años, cuando la diferencia salta a 15 dólares tiende luego a corregirse hacia 10.

## Para su negocio
Se usa en econometría macroeconómica, análisis de costos versus precios finales y estrategias cuantitativas de pares. Entrena el criterio para evitar correlaciones espurias al analizar series que crecen juntas en el tiempo.

## Referencias
- Autor: Clive Granger
- Autor: Robert F. Engle
- Autor: Søren Johansen
- Obra: Co-Integration and Error Correction: Representation, Estimation, and Testing (1987)

## Relacionados
[[Series de tiempo]] · [[Correlación no implica causalidad]] · [[Regresión lineal]] · [[Paridad del poder adquisitivo]]
