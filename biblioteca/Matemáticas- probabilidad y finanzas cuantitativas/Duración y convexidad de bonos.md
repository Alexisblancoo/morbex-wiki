---
type: concepto
status: activo
id: duracion-y-convexidad-de-bonos
titulo: "Duración y convexidad de bonos"
ingles: "Bond duration and convexity"
tipo: concepto
area: "Matemáticas: probabilidad y finanzas cuantitativas"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- probabilidad y finanzas cuantitativas|Mapa - Matemáticas: probabilidad y finanzas cuantitativas]]"
autores: ["Frederick Macaulay", "John Hicks"]
obras: ["Some Theoretical Problems Suggested by the Movements of Interest Rates, Bond Yields and Stock Prices in the United States since 1856 (1938)"]
relacionados: ["bonos-y-rendimiento", "estructura-temporal-de-tasas-de-interes", "valor-actual-neto", "riesgo-de-liquidez"]
sinonimos: ["duracion de macaulay", "duracion modificada", "sensibilidad de bonos"]
fuentes: []
tags: [biblioteca, matematicas-probabilidad-y-finanzas-cuantitativas]
---
# Duración y convexidad de bonos

## En una frase
Son dos medidas matemáticas que cuantifican cuánto cambia el precio de un bono ante variaciones en las tasas de interés de mercado.

## Explicación
El precio de un bono se mueve en dirección opuesta a la tasa de interés: cuando las tasas suben, los bonos ya emitidos valen menos. La duración de Macaulay mide el plazo promedio ponderado hasta recibir todos los flujos de caja del bono, y su versión ajustada —la duración modificada (D_mod)— indica el cambio porcentual aproximado del precio por cada variación de 1 % en la tasa: ΔP/P ≈ -D_mod × Δy. Como esta aproximación es lineal y la relación real precio-tasa es curva, para movimientos grandes pierde exactitud. Ahí interviene la convexidad, basada en la segunda derivada del precio respecto a la tasa, que corrige la estimación agregando un término positivo: +(1/2) × Convexidad × (Δy)^2. Mayor convexidad hace que el bono suba más cuando bajan las tasas y caiga menos cuando suben.

## Ejemplo
Supongamos un bono de 1.000 dólares con duración modificada de 5 años y convexidad de 30. Si la tasa de mercado sube 2 % (Δy = +0,02), la aproximación solo por duración estima una caída de -5 × 0,02 = -10 % (-100 dólares). Al sumar el ajuste por convexidad, +(0,5 × 30 × 0,02^2) = +0,6 %, la caída estimada mejora a -9,4 % (-94 dólares).

## Para su negocio
Es esencial en tesorerías bancarias, fondos de pensiones y gestión de pasivos e inventarios financieros de largo plazo. Entrena el pensamiento no lineal para medir la sensibilidad real de compromisos futuros frente a cambios de tasas.

## Referencias
- Autor: Frederick Macaulay
- Autor: John Hicks
- Obra: Some Theoretical Problems Suggested by the Movements of Interest Rates, Bond Yields and Stock Prices in the United States since 1856 (1938)

## Relacionados
[[Bonos y rendimiento]] · [[Estructura temporal de tasas de interés]] · [[Valor actual neto (VAN)]] · [[Riesgo de liquidez]]
