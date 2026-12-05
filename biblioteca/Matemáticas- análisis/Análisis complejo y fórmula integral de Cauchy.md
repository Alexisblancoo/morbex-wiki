---
type: concepto
status: activo
id: analisis-complejo-y-formula-integral-de-cauchy
titulo: "Análisis complejo y fórmula integral de Cauchy"
ingles: "Complex analysis and Cauchy's integral formula"
tipo: teoria
area: "Matemáticas: análisis"
nivel: avanzado
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- análisis|Mapa - Matemáticas: análisis]]"
autores: ["Augustin-Louis Cauchy", "Bernhard Riemann", "Karl Weierstrass"]
obras: ["Mémoire sur les intégrales définies, prises entre des limites imaginaires (1825)"]
relacionados: ["serie-de-taylor", "transformada-de-fourier", "funcion-zeta-e-hipotesis-de-riemann", "teorema-de-stokes"]
sinonimos: ["variable compleja", "funcion holomorfa", "teorema de cauchy", "ecuaciones de cauchy riemann"]
fuentes: []
tags: [biblioteca, matematicas-analisis]
---
# Análisis complejo y fórmula integral de Cauchy

## En una frase
Estudio de funciones de variable compleja derivables, donde el valor en un punto interior queda determinado íntegramente por sus valores en el borde.

## Explicación
El análisis complejo extiende el cálculo a funciones f(z) cuya variable es un número complejo z = x + iy. Exigir que f sea derivable en sentido complejo —función holomorfa o analítica— resulta mucho más restrictivo que en variable real, porque el límite debe coincidir al acercarse desde cualquier dirección del plano. Esta exigencia, capturada por las ecuaciones de Cauchy-Riemann, produce consecuencias extraordinarias: toda función holomorfa es automáticamente infinitamente derivable y coincide localmente con su serie de Taylor. El corazón de la teoría es la fórmula integral de Cauchy: si C es una curva cerrada simple que rodea a un punto a dentro de un dominio holomorfo, entonces f(a) = (1 / 2πi) ∮_C f(z)/(z - a) dz. Así, el comportamiento en la frontera determina por completo el interior.

## Ejemplo
Consideremos f(z) = z^2 + 3, holomorfa en todo el plano complejo, y la circunferencia C de radio 2 centrada en el origen. Como a = 1 está dentro de C, la fórmula integral de Cauchy establece sin calcular parametrizaciones que (1 / 2πi) ∮_C (z^2 + 3)/(z - 1) dz = f(1) = 1^2 + 3 = 4.

## Para su negocio
Se aplica en ingeniería eléctrica, control automático, aerodinámica, procesamiento de señales y cálculo de integrales complejas en estadística y finanzas. Ilustra cómo imponer condiciones de coherencia estrictas puede revelar estructura profunda en un sistema.

## Referencias
- Autor: Augustin-Louis Cauchy
- Autor: Bernhard Riemann
- Autor: Karl Weierstrass
- Obra: Mémoire sur les intégrales définies, prises entre des limites imaginaires (1825)

## Relacionados
[[Serie de Taylor]] · [[Transformada de Fourier]] · [[Función zeta e hipótesis de Riemann]] · [[Teorema de Stokes]]
