---
type: concepto
status: activo
id: programacion-lineal
titulo: "Programación lineal"
ingles: "Linear programming"
tipo: concepto
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Leonid Kantorovich", "George Dantzig", "John von Neumann"]
obras: ["Linear Programming and Extensions (1963)"]
relacionados: ["optimizacion-convexa", "costo-de-oportunidad", "contribucion-marginal", "gestion-de-inventarios-stock-de-seguridad"]
sinonimos: ["optimizacion lineal", "metodo simplex", "investigacion de operaciones"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Programación lineal

## En una frase
Es una técnica matemática para hallar la mejor combinación de decisiones cuando tanto el objetivo como las restricciones son proporciones lineales.

## Explicación
Desarrollada durante la mitad del siglo XX por Leonid Kantorovich y George Dantzig, la programación lineal busca maximizar o minimizar una función objetivo lineal —por ejemplo, maximizar margen total o minimizar costos de transporte— sujeta a restricciones expresadas como desigualdades lineales, tales como límites de presupuesto, horas de máquina o capacidad de bodega. Geométricamente, todas las soluciones válidas forman un poliedro convexo, y el teorema fundamental garantiza que, si existe una solución óptima acotada, siempre se encuentra en al menos uno de los vértices de esa figura. Algoritmos como el método símplex recorren esos vértices eficientemente hasta hallar el óptimo global. Además, el análisis de sensibilidad entrega precios sombra, que muestran cuánto mejoraría el objetivo si se ampliara en una unidad cada recurso escaso.

## Ejemplo
Supongamos un taller en Santa Cruz que arma sillas (margen 30 dólares, 2 horas de corte) y mesas (margen 50 dólares, 4 horas de corte), con 40 horas disponibles y demanda máxima de 12 sillas. Producir 12 sillas consume 24 horas (margen 360) y deja 16 horas para 4 mesas (margen 200), logrando 560 dólares; usar las 40 horas solo en 10 mesas da 500 dólares.

## Para su negocio
Se usa ampliamente en rutas de distribución, mezcla de materias primas, asignación de turnos y planificación de compras. Entrena el pensamiento estructurado al obligar a explicitar objetivos medibles y cuellos de botella reales.

## Referencias
- Autor: Leonid Kantorovich
- Autor: George Dantzig
- Autor: John von Neumann
- Obra: Linear Programming and Extensions (1963)

## Relacionados
[[Optimización convexa]] · [[Costo de oportunidad]] · [[Contribución marginal]] · [[Gestión de inventarios (stock de seguridad)]]
