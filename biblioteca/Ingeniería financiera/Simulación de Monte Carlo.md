---
type: concepto
status: activo
id: simulacion-de-monte-carlo
titulo: "Simulación de Monte Carlo"
ingles: "Monte Carlo simulation"
tipo: concepto
area: "Ingeniería financiera"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Ingeniería financiera]]"
autores: ["Stanislaw Ulam", "John von Neumann", "Nicholas Metropolis", "Phelim P. Boyle"]
obras: ["The Monte Carlo Method (1949)", "Options: A Monte Carlo Approach (1977)"]
relacionados: ["ley-de-los-grandes-numeros", "valor-en-riesgo-var", "prueba-de-estres", "valor-actual-neto", "opciones-financieras"]
sinonimos: ["metodo de montecarlo", "simulacion montecarlo", "metodo de monte carlo", "simulacion estocastica"]
fuentes: []
tags: [biblioteca, ingenieria-financiera]
---
# Simulación de Monte Carlo

## En una frase
Método computacional que calcula miles de escenarios aleatorios posibles para estimar la distribución de probabilidades de un resultado financiero incierto.

## Explicación
La simulación de Monte Carlo (bautizada así por los matemáticos que la desarrollaron en la década de 1940 en alusión a los juegos de azar) es una técnica cuantitativa para analizar decisiones bajo incertidumbre cuando intervienen múltiples variables cambiantes a la vez. En lugar de introducir un único valor promedio para las ventas, los costos, los tiempos de tránsito o los tipos de cambio en una planilla, el analista asigna a cada variable incierta un rango y una distribución de probabilidad. Luego, un programa informático extrae al azar miles de combinaciones coherentes de esos insumos y recalcula en cada iteración el resultado final, como el flujo de caja o el valor actual neto. Al concluir, entrega un mapa completo de probabilidades (por ejemplo, qué porcentaje de escenarios arroja pérdidas), aunque su validez depende por completo del realismo de los supuestos introducidos.

## Ejemplo
Una importadora de motocicletas en el Tercer Anillo de Santa Cruz evalúa abrir una sucursal que requiere, supongamos, 50.000 dólares iniciales. Simulando 10.000 combinaciones aleatorias de demanda mensual, costos de flete y demoras aduaneras, observa que el proyecto supera el equilibrio en el 75 % de los escenarios y genera déficit en el 25 % restante.

## Para su negocio
Ayuda a superar la falsa seguridad de una única cifra promedio en las planillas de evaluación, obligando a pensar en rangos de resultados posibles y en qué probabilidad existe de enfrentar estrechez de caja.

## Referencias
- Autor: Stanislaw Ulam
- Autor: John von Neumann
- Autor: Nicholas Metropolis
- Autor: Phelim P. Boyle
- Obra: The Monte Carlo Method (1949)
- Obra: Options: A Monte Carlo Approach (1977)

## Relacionados
[[Ley de los grandes números]] · [[Valor en riesgo (VaR)]] · [[Prueba de estrés]] · [[Valor actual neto (VAN)]] · [[Opciones financieras]]
