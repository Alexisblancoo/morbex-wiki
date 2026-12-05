---
type: concepto
status: activo
id: martingala
titulo: "Martingala"
ingles: "Martingale"
tipo: concepto
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Paul Lévy", "Jean Ville", "Joseph Doob"]
obras: ["Étude critique de la notion de collectif (1939)", "Stochastic Processes (1953)"]
relacionados: ["procesos-estocasticos", "valoracion-neutral-al-riesgo", "hipotesis-de-mercados-eficientes", "calculo-de-ito"]
sinonimos: ["juego justo", "proceso martingala", "esperanza condicional constante"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Martingala

## En una frase
Es un proceso estocástico que representa un juego justo: dada toda la información pasada, el valor esperado futuro coincide con el valor actual.

## Explicación
En probabilidad y finanzas cuantitativas, una martingala es una secuencia de variables aleatorias M_0, M_1, M_2... donde la mejor predicción del valor de mañana, condicionada a toda la historia observada hasta hoy, es exactamente el valor de hoy: E[M_(t+1) | información en t] = M_t. El concepto no exige que los cambios sean simétricos ni pequeños, sino que no exista deriva predecible ni ventaja sistemática a favor o en contra. El término proviene de antiguas estrategias de apuestas donde se duplicaba la jugada tras cada pérdida; Jean Ville lo formalizó en 1939 y Joseph Doob demostró que, bajo reglas realistas con capital o tiempo acotado, ningún sistema de apuestas puede convertir una martingala en una máquina de ganancia segura. En finanzas, es la piedra angular para modelar precios sin arbitraje.

## Ejemplo
Supongamos un lanzamiento repetido de una moneda equilibrada: si sale cara gana 10 dólares y si sale cruz pierde 10 dólares. Si hoy acumula 50 dólares, mañana tendrá 60 o 40 con igual probabilidad (50 % cada uno). La esperanza condicional de mañana es (60 × 0,5) + (40 × 0,5) = 50 dólares, igual al saldo actual.

## Para su negocio
Se utiliza en teoría de precios sin arbitraje, valoración de opciones y estadística secuencial. Entrena el criterio para distinguir si una racha ganadora proviene de una ventaja real o de fluctuaciones aleatorias en un entorno sin sesgo.

## Referencias
- Autor: Paul Lévy
- Autor: Jean Ville
- Autor: Joseph Doob
- Obra: Étude critique de la notion de collectif (1939)
- Obra: Stochastic Processes (1953)

## Relacionados
[[Procesos estocásticos]] · [[Valoración neutral al riesgo]] · [[Hipótesis de mercados eficientes]] · [[Cálculo de Itô]]
