---
type: concepto
status: activo
id: combinatoria
titulo: "Combinatoria"
ingles: "Combinatorics"
tipo: concepto
area: "Matemáticas: álgebra, lógica y discreta"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- álgebra, lógica y discreta|Mapa - Matemáticas: álgebra, lógica y discreta]]"
autores: ["Blaise Pascal", "Gottfried Wilhelm Leibniz", "Jakob Bernoulli", "Paul Erdős", "Gian-Carlo Rota"]
obras: ["Dissertatio de arte combinatoria (1666)", "Ars Conjectandi (1713)"]
relacionados: ["teoria-de-conjuntos", "teoria-de-grafos", "complejidad-computacional-y-p-vs-np", "pensamiento-probabilistico", "arbol-de-decision"]
sinonimos: ["permutaciones y combinaciones", "conteo matematico", "coeficiente binomial", "principio del palomar"]
fuentes: []
tags: [biblioteca, matematicas-algebra-logica-y-discreta]
---
# Combinatoria

## En una frase
Rama de la matemática discreta dedicada a contar, ordenar y seleccionar configuraciones posibles de elementos sujetos a restricciones precisas.

## Explicación
La combinatoria proporciona principios exactos para contar cuántos escenarios posibles existen sin tener que enumerarlos uno por uno. Sus dos reglas iniciales son la regla de la suma (si dos elecciones son incompatibles, sus opciones se suman) y la regla del producto (si una decisión tiene m opciones y la siguiente n, existen m * n secuencias posibles). A partir de ellas se distinguen las permutaciones, donde importa el orden —n objetos distintos admiten n! = n * (n - 1) * ... * 1 ordenamientos—, y las combinaciones, donde el orden es irrelevante: elegir k elementos de un grupo de n puede hacerse de C(n, k) = n! / (k! * (n - k)!) maneras. También incluye herramientas estructurales como el principio del palomar: si se reparten n + 1 objetos en n cajas, al menos una caja contendrá dos o más objetos.

## Ejemplo
Supongamos una ferretería en Barrio Lindo, Santa Cruz, que arma combos eligiendo 3 herramientas distintas de un catálogo de 10. Como el orden no importa, existen C(10, 3) = (10 * 9 * 8) / (3 * 2 * 1) = 120 combos posibles; si importa su orden en vitrina, hay 10 * 9 * 8 = 720 disposiciones.

## Para su negocio
Es la base del cálculo de probabilidades discretas, el control estadístico de lotes por muestreo, la seguridad de contraseñas y la planificación operativa. Advierte sobre la explosión combinatoria: agregar pocas variantes de talla, color o ruta multiplica drásticamente la complejidad logística y de inventarios.

## Referencias
- Autor: Blaise Pascal
- Autor: Gottfried Wilhelm Leibniz
- Autor: Jakob Bernoulli
- Autor: Paul Erdős
- Autor: Gian-Carlo Rota
- Obra: Dissertatio de arte combinatoria (1666)
- Obra: Ars Conjectandi (1713)

## Relacionados
[[Teoría de conjuntos]] · [[Teoría de grafos]] · [[Complejidad computacional y P vs NP]] · [[Pensamiento probabilístico]] · [[Árbol de decisión]]
