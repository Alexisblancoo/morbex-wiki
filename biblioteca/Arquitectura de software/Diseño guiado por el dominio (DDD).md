---
type: concepto
status: activo
id: diseno-guiado-por-el-dominio
titulo: "Diseño guiado por el dominio (DDD)"
ingles: "Domain-driven design"
tipo: concepto
area: "Arquitectura de software"
nivel: avanzado
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Eric Evans", "Vaughn Vernon"]
obras: ["Domain-Driven Design: Tackling Complexity in the Heart of Software (2003)", "Implementing Domain-Driven Design (2013)"]
relacionados: ["arquitectura-hexagonal", "patrones-de-diseno", "arquitectura-por-capas"]
sinonimos: ["ddd", "domain driven design", "diseno dirigido por el dominio", "modelado del dominio"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Diseño guiado por el dominio (DDD)

## En una frase
Diseña el software a partir del lenguaje y las reglas del negocio, no de la estructura de la base de datos.

## Explicación
El diseño guiado por el dominio propone construir el sistema con las palabras que usa el negocio. Un lenguaje común, acordado entre quienes venden y quienes programan, evita traducciones confusas. El dominio se divide en contextos delimitados: zonas donde un término tiene un significado preciso. La palabra producto, por ejemplo, puede significar cosas distintas en catálogo y en contabilidad, y eso no es un error sino dos contextos. Dentro de cada contexto se identifican las entidades con identidad propia, los objetos que se modifican en conjunto y las reglas que no pueden romperse. La ventaja es que el software responde a cómo opera realmente la empresa. La crítica habitual es que exige acceso sostenido a expertos internos y puede resultar un esfuerzo desproporcionado en problemas simples.

## Ejemplo
En un importador de repuestos, el área de catálogo define un repuesto por código de fábrica y medidas; el área contable lo define por precio y cuenta. Modelar ambos como el mismo objeto genera discusiones y errores; separarlos en dos contextos con su propio lenguaje los evita.

## Para su negocio
Le ayuda a exigir que el sistema hable el idioma de su empresa. Cuando un informe dice producto y cada área entiende algo distinto, la discusión suele ser de definiciones y no de programación.

## Referencias
- Autor: Eric Evans
- Autor: Vaughn Vernon
- Obra: Domain-Driven Design: Tackling Complexity in the Heart of Software (2003)
- Obra: Implementing Domain-Driven Design (2013)

## Relacionados
[[Arquitectura hexagonal (puertos y adaptadores)]] · [[Patrones de diseño (Gang of Four)]] · [[Arquitectura por capas]]
