---
type: concepto
status: activo
id: aritmetica-modular
titulo: "Aritmética modular"
ingles: "Modular arithmetic"
tipo: concepto
area: "Matemáticas: álgebra, lógica y discreta"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- álgebra, lógica y discreta|Mapa - Matemáticas: álgebra, lógica y discreta]]"
autores: ["Leonhard Euler", "Carl Friedrich Gauss"]
obras: ["Disquisitiones Arithmeticae (1801)"]
relacionados: ["numeros-primos", "grupos", "anillos-y-cuerpos", "criptografia-de-clave-publica", "facturacion-electronica"]
sinonimos: ["congruencias", "modulo", "aritmetica del reloj", "residuo modular"]
fuentes: []
tags: [biblioteca, matematicas-algebra-logica-y-discreta]
---
# Aritmética modular

## En una frase
Sistema aritmético donde los enteros vuelven al inicio al alcanzar un módulo fijo, clasificando los números según el resto de su división.

## Explicación
Conocida coloquialmente como aritmética del reloj, la aritmética modular agrupa los números enteros según el residuo que dejan al dividirse entre un entero positivo fijo m, llamado módulo. Dos enteros a y b son congruentes módulo m, escrito a ≡ b (mod m), cuando su diferencia a - b es múltiplo exacto de m. La suma, la resta y la multiplicación respetan esta equivalencia: se puede reducir cada operando módulo m antes o después de operar y obtener siempre el mismo resto final, lo que evita manejar cifras gigantescas. La división, en cambio, solo es posible cuando el divisor y el módulo no comparten factores primos mayores que 1, caso en el que existe un inverso multiplicativo único calculable con el algoritmo extendido de Euclides. Carl Friedrich Gauss introdujo su notación y teoría sistemática en 1801.

## Ejemplo
Supongamos que un contenedor destinado a Santa Cruz zarpa un martes y tarda 100 días en llegar a almacén. Como la semana tiene módulo 7 y 100 = 7 * 14 + 2, resulta 100 ≡ 2 (mod 7). Basta avanzar 2 días desde el martes: el contenedor arriba un jueves, sin necesidad de contar las 14 semanas completas.

## Para su negocio
Opera detrás de los dígitos verificadores en códigos de barras EAN, cuentas bancarias, tarjetas de pago e identificadores fiscales, que detectan errores de tipeo mediante sumas módulo 10 u 11. También sustenta la criptografía moderna, los calendarios financieros y las funciones hash.

## Referencias
- Autor: Leonhard Euler
- Autor: Carl Friedrich Gauss
- Obra: Disquisitiones Arithmeticae (1801)

## Relacionados
[[Números primos]] · [[Grupos]] · [[Anillos y cuerpos]] · [[Criptografía de clave pública]] · [[Facturación electrónica en Bolivia]]
