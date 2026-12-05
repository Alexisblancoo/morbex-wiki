---
type: concepto
status: activo
id: prueba-retrospectiva-backtesting
titulo: "Prueba retrospectiva (backtesting)"
ingles: "Backtesting"
tipo: concepto
area: "Estadística y datos"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Estadística y datos]]"
autores: []
obras: []
relacionados: ["sobreajuste", "series-de-tiempo", "sesgo-de-supervivencia", "gestion-de-inventarios-stock-de-seguridad"]
sinonimos: ["backtesting", "simulacion historica", "evaluacion retrospectiva", "prueba historica"]
fuentes: []
tags: [biblioteca, estadistica-y-datos]
---
# Prueba retrospectiva (backtesting)

## En una frase
Simulación de una estrategia o regla de negocio sobre datos históricos para evaluar cómo habría funcionado en el pasado.

## Explicación
La prueba retrospectiva consiste en aplicar hoy una regla de precios, reposición de inventario o gestión de riesgos sobre registros históricos ordenados cronológicamente, respetando estrictamente la información que existía en cada momento pasado. Su valor radica en descubrir fallas lógicas, costos ocultos o sensibilidad a crisis antes de exponer capital real. Para que la simulación sea confiable, debe evitar dos trampas frecuentes: mirar información futura que en aquel momento aún no se conocía y excluir empresas, productos o clientes que quebraron o desaparecieron, lo que introduce sesgo de supervivencia. Además, probar cientos de variantes sobre el mismo historial suele generar sobreajuste. Una buena prueba retrospectiva reserva un tramo reciente de datos para validación final e incluye costos operativos, demoras aduaneras o comisiones realistas.

## Ejemplo
Supongamos una importadora de repuestos en Santa Cruz que diseña una regla para pedir mercadería cada vez que el inventario baja a 100 unidades. Antes de implementarla, la simula sobre sus últimos 24 meses de ventas para medir quiebres de stock y costos de bodega.

## Para su negocio
Ofrece un campo de pruebas de bajo costo para contrastar intuiciones comerciales y reglas de compra contra la historia propia del negocio, sin asumir que el futuro repetirá idénticamente el pasado.

## Relacionados
[[Sobreajuste]] · [[Series de tiempo]] · [[Sesgo de supervivencia]] · [[Gestión de inventarios (stock de seguridad)]]
