---
type: persona
status: activo
id: barbara-liskov
titulo: "Barbara Liskov"
ingles: "Barbara Liskov"
tipo: pensador
area: "Arquitectura de software"
nivel: avanzado
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Barbara Liskov"]
obras: ["Abstraction Mechanisms in CLU (1977)", "Data Abstraction and Hierarchy (1987)", "Program Development in Java (2000)"]
relacionados: ["patrones-de-diseno", "arquitectura-hexagonal", "pruebas-automatizadas"]
sinonimos: ["liskov", "barbara liskov", "principio de liskov", "principio de sustitucion"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Barbara Liskov

## En una frase
Informática estadounidense que formalizó la abstracción de datos y las reglas para sustituir unas piezas por otras sin romper el sistema.

## Explicación
Barbara Liskov (1939, Estados Unidos) es profesora del MIT y una de las primeras mujeres en obtener un doctorado en informática en ese país. Sus ideas centrales: los datos pueden organizarse como abstracciones con un comportamiento definido y detalles internos ocultos, base del diseño moderno de software; un tipo derivado debe poder reemplazar a su tipo base sin alterar lo que el sistema espera, principio formulado en 1987; los sistemas distribuidos necesitan mecanismos explícitos para tolerar fallas; y el diseño de lenguajes influye en qué errores se pueden evitar. Dirigió el lenguaje CLU y el sistema Argus. Recibió el Premio Turing en 2008. Se le critica que su principio se enseña a veces como una regla mecánica de herencia, perdiendo el razonamiento sobre contratos que lo originó.

## Ejemplo
Un sistema de facturación tiene distintos tipos de comprobante: factura, nota de crédito y recibo. Si todos respetan el mismo comportamiento esperado, el área que imprime puede tratarlos igual; si uno cambia las reglas por su cuenta, el sistema falla en silencio.

## Para su negocio
Ayuda a entender por qué una pieza nueva debe comportarse como la que reemplaza. Cuando un módulo recién agregado obliga a modificar todo lo demás, suele haber un problema de contratos, no de esfuerzo.

## Referencias
- Autor: Barbara Liskov
- Obra: Abstraction Mechanisms in CLU (1977)
- Obra: Data Abstraction and Hierarchy (1987)
- Obra: Program Development in Java (2000)

## Relacionados
[[Patrones de diseño (Gang of Four)]] · [[Arquitectura hexagonal (puertos y adaptadores)]] · [[Pruebas automatizadas]]
