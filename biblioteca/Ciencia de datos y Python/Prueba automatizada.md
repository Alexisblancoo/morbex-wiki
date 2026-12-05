---
type: concepto
status: activo
id: prueba-automatizada
titulo: "Prueba automatizada"
ingles: "Automated test"
tipo: concepto
area: "Ciencia de datos y Python"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Ciencia de datos y Python]]"
autores: ["Kent Beck"]
obras: ["Test-Driven Development: By Example (2002)"]
relacionados: ["control-de-versiones-con-git", "reproducibilidad-cientifica", "calidad-de-datos", "python-como-lenguaje"]
sinonimos: ["test", "prueba automatica", "pruebas automatizadas"]
fuentes: []
tags: [biblioteca, ciencia-de-datos-y-python]
---
# Prueba automatizada

## En una frase
Una prueba automatizada ejecuta un cálculo o una regla con datos conocidos y verifica que el resultado sea el definido.

## Explicación
Una prueba automatizada es un fragmento de código que ejecuta una parte del programa con entradas conocidas y compara el resultado con un valor definido de antemano. Si ambos coinciden, la prueba pasa; si no, falla y señala una posible regresión. Las pruebas unitarias revisan funciones o cálculos aislados; las de integración verifican cómo colaboran varios componentes. Su valor está en la repetición: pueden ejecutarse muchas veces, incluso después de cada cambio, sin depender de la memoria de una persona. También documentan reglas del negocio mediante ejemplos concretos. No demuestran que un programa esté libre de errores, porque solo cubren los casos previstos y los datos elegidos. Por eso se combinan con revisión, validación de datos y pruebas con escenarios reales. Kent Beck popularizó el desarrollo guiado por pruebas, una práctica que escribe primero el caso de prueba y luego el código necesario para satisfacerlo.

## Ejemplo
Supongamos que una tienda en Los Pozos aplica un descuento del 10 % a compras mayores a 1.000 bolivianos. Una prueba automatizada verifica que una compra de 1.200 devuelva 1.080 y que otra de 800 quede en 800. Si alguien cambia la regla por error, la prueba falla antes de enviar el reporte.

## Para su negocio
Ayuda a pensar qué reglas del negocio pueden quedar expresadas como casos verificables, de modo que un cambio en precios, descuentos o impuestos no pase inadvertido.

## Referencias
- Autor: Kent Beck
- Obra: Test-Driven Development: By Example (2002)

## Relacionados
[[Control de versiones con Git]] · [[Reproducibilidad científica]] · [[Calidad de datos]] · [[Python como lenguaje]]
