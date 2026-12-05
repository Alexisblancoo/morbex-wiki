---
type: concepto
status: activo
id: copulas
titulo: "Cópulas"
ingles: "Copulas"
tipo: concepto
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Abe Sklar", "David X. Li"]
obras: ["Fonctions de répartition à n dimensions et leurs marges (1959)"]
relacionados: ["distribuciones-de-colas-pesadas", "diversificacion", "correlacion-no-implica-causalidad", "valor-en-riesgo-var"]
sinonimos: ["funcion copula", "teorema de sklar", "dependencia en colas"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Cópulas

## En una frase
Son funciones matemáticas que conectan varias variables aleatorias separando su comportamiento individual de la estructura con que dependen entre sí.

## Explicación
El teorema de Sklar (1959) establece que toda distribución conjunta puede expresarse mediante sus distribuciones marginales y una cópula que describe su dependencia. Si todas las marginales son continuas, la cópula es única; si no, solo queda determinada en el producto de los rangos de las marginales. La correlación lineal no describe por sí sola toda la dependencia, especialmente en las colas. Algunas cópulas, como la de Clayton o la t de Student, permiten modelar dependencia de cola. El uso inadecuado de cópulas gaussianas en finanzas hipotecarias contribuyó a subestimar incumplimientos simultáneos antes de la crisis de 2008.

## Ejemplo
Supongamos dos clientes con 5 % de probabilidad individual de incumplir en un año. Si fueran independientes, ambos fallarían juntos en 0,05 × 0,05 = 0,25 % de los casos. Con una cópula de dependencia en la cola inferior, sus incumplimientos se agrupan en recesiones y la falla simultánea puede subir al 2 %, ocho veces más frecuente.

## Para su negocio
Se utilizan en modelación de carteras crediticias, seguros multirriesgo, hidrología y gestión de riesgos financieros. Recuerdan que la diversificación puede evaporarse justo en eventos extremos si los activos comparten dependencias ocultas en las caídas.

## Referencias
- Autor: Abe Sklar
- Autor: David X. Li
- Obra: Fonctions de répartition à n dimensions et leurs marges (1959)

## Relacionados
[[Distribuciones de colas pesadas]] · [[Diversificación]] · [[Correlación no implica causalidad]] · [[Valor en riesgo (VaR)]]
