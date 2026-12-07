---
type: concepto
status: activo
id: patrones-de-diseno
titulo: "Patrones de diseño (Gang of Four)"
ingles: "Design patterns"
tipo: concepto
area: "Arquitectura de software"
nivel: intermedio
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Erich Gamma", "Richard Helm", "Ralph Johnson", "John Vlissides"]
obras: ["Design Patterns: Elements of Reusable Object-Oriented Software (1994)"]
relacionados: ["arquitectura-de-software", "diseno-guiado-por-el-dominio", "deuda-tecnica"]
sinonimos: ["gof", "patrones gof", "patrones de software", "design patterns"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Patrones de diseño (Gang of Four)

## En una frase
Catálogo de soluciones probadas y con nombre propio para problemas de diseño que se repiten en distintos sistemas.

## Explicación
Un patrón de diseño es una solución general, ya probada y con nombre, para un problema que aparece una y otra vez al organizar el código. No es código listo para copiar sino una forma de estructurar las piezas. El catálogo más conocido, publicado en 1994 por cuatro autores conocidos como Gang of Four, agrupa veintitrés patrones en tres familias: los que resuelven cómo crear objetos, los que ordenan cómo se combinan y los que definen cómo se comunican entre sí. Su mayor aporte es el vocabulario: decir que algo usa un observador o una fachada transmite una idea completa en una palabra. El riesgo es el sobreuso; aplicar un patrón donde una solución directa bastaba agrega capas, nombres y dificultad de lectura sin resolver nada.

## Ejemplo
En el sistema de inventario de una pyme, cuando el stock baja de cierto nivel se avisa al área de compras y al vendedor. Un patrón observador permite agregar interesados nuevos sin tocar el código que controla el stock; sin él, cada aviso se escribe a mano dentro del cálculo.

## Para su negocio
Le da un vocabulario para revisar propuestas técnicas sin dominar la programación. Si el equipo menciona patrones, puede preguntar qué problema concreto resuelve cada uno y qué pasaría si no se usara.

## Referencias
- Autor: Erich Gamma
- Autor: Richard Helm
- Autor: Ralph Johnson
- Autor: John Vlissides
- Obra: Design Patterns: Elements of Reusable Object-Oriented Software (1994)

## Relacionados
[[Arquitectura de software]] · [[Diseño guiado por el dominio (DDD)]] · [[Deuda técnica]]
