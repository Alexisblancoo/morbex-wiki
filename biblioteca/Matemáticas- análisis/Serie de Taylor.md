---
type: concepto
status: activo
id: serie-de-taylor
titulo: "Serie de Taylor"
ingles: "Taylor series"
tipo: concepto
area: "Matemáticas: análisis"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- análisis|Mapa - Matemáticas: análisis]]"
autores: ["Brook Taylor", "Colin Maclaurin", "James Gregory"]
obras: ["Methodus Incrementorum Directa et Inversa (1715)"]
relacionados: ["derivada", "series-infinitas-y-criterios-de-convergencia", "el-numero-e", "analisis-complejo-y-formula-integral-de-cauchy", "opciones-financieras"]
sinonimos: ["polinomio de taylor", "serie de maclaurin", "expansion en serie", "aproximacion polinomial"]
fuentes: []
tags: [biblioteca, matematicas-analisis]
---
# Serie de Taylor

## En una frase
Representación de una función suave como una suma infinita de potencias construida a partir de sus derivadas en un punto.

## Explicación
La serie de Taylor aproxima una función infinitamente derivable cerca de un punto c mediante polinomios cada vez más precisos: f(x) ≈ f(c) + f'(c)(x - c) + f''(c)(x - c)^2 / 2! + f'''(c)(x - c)^3 / 3! + ... Cuando c = 0 se denomina serie de Maclaurin. El primer término captura el nivel, el segundo la pendiente lineal y el tercero la curvatura. El teorema de Taylor cuantifica además el error o residuo cometido al truncar la suma en un grado finito. Sin embargo, que una función tenga todas sus derivadas no garantiza automáticamente que su serie converja a ella en todo dominio; las funciones que sí coinciden localmente con su serie de Taylor se llaman analíticas.

## Ejemplo
Para aproximar e^x cerca de x = 0, su serie de Taylor es 1 + x + x^2/2 + x^3/6 + ... En x = 0,1, el valor real de e^0,1 es aproximadamente 1,10517. Usando solo los tres primeros términos obtenemos 1 + 0,1 + 0,01/2 = 1,105, con un error inferior a 0,0002.

## Para su negocio
Se utiliza en finanzas cuantitativas para aproximar cambios en precios de bonos y opciones mediante aproximaciones de primer y segundo orden (duración y convexidad, delta y gamma), así como en calculadoras y algoritmos numéricos de software.

## Referencias
- Autor: Brook Taylor
- Autor: Colin Maclaurin
- Autor: James Gregory
- Obra: Methodus Incrementorum Directa et Inversa (1715)

## Relacionados
[[Derivada]] · [[Series infinitas y criterios de convergencia]] · [[El número e]] · [[Análisis complejo y fórmula integral de Cauchy]] · [[Opciones financieras]]
