---
type: concepto
status: activo
id: valores-atipicos
titulo: "Valores atípicos"
ingles: "Outliers"
tipo: concepto
area: "Estadística y datos"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Estadística y datos]]"
autores: []
obras: []
relacionados: ["calidad-de-datos", "promedio-y-mediana", "desviacion-estandar", "puntaje-z"]
sinonimos: ["outliers", "datos anomalos", "datos extremos", "valores extremos"]
fuentes: []
tags: [biblioteca, estadistica-y-datos]
---
# Valores atípicos

## En una frase
Observaciones que se alejan de forma notable del resto de los datos registrados y pueden distorsionar promedios y análisis.

## Explicación
Un valor atípico es un dato cuya magnitud resulta inusualmente alta o baja en comparación con el patrón general del conjunto al que pertenece. Pueden surgir por dos motivos muy distintos: errores de registro —como digitar un cero de más en una factura o duplicar una carga— o hechos reales excepcionales, como una compra institucional extraordinaria o un cierre temporal por fuerza mayor. Ignorarlos sin revisión distorsiona métricas sensibles como el promedio y la desviación estándar; eliminarlos de forma automática sin investigar su causa oculta riesgos o oportunidades reales. La práctica habitual consiste en detectar estos puntos extremos mediante gráficos o reglas estadísticas, verificar su origen en los documentos de respaldo y decidir si se corrigen, se analizan por separado o se emplean medidas robustas como la mediana.

## Ejemplo
Supongamos una ferretería en el cuarto anillo que factura unos 2.000 dólares diarios, pero un martes registra 20.000 dólares. Al revisar el sistema, el dueño descubre que un empleado registró diez veces un mismo pedido por error de teclado.

## Para su negocio
Ayuda a detectar fallas de registro, fraudes o eventos únicos antes de calcular metas de venta o costos promedio, evitando que un solo día anómalo deforme las decisiones del año.

## Relacionados
[[Calidad de datos]] · [[Promedio y mediana]] · [[Desviación estándar]] · [[Puntaje z]]
