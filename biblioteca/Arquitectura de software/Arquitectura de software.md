---
type: concepto
status: activo
id: arquitectura-de-software
titulo: "Arquitectura de software"
ingles: "Software architecture"
tipo: concepto
area: "Arquitectura de software"
nivel: básico
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Mary Shaw", "David Garlan", "Len Bass"]
obras: ["Software Architecture: Perspectives on an Emerging Discipline (1996)", "Software Architecture in Practice (1998)"]
relacionados: ["arquitectura-por-capas", "deuda-tecnica", "registro-de-decisiones-de-arquitectura", "monolito-y-microservicios"]
sinonimos: ["arquitectura de software", "diseno de software", "estructura del sistema"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Arquitectura de software

## En una frase
Conjunto de decisiones sobre cómo se divide un sistema, qué hace cada parte y cómo se comunican entre ellas.

## Explicación
La arquitectura de software es el conjunto de decisiones estructurales que definen cómo se organiza un sistema: qué partes existen, qué responsabilidad tiene cada una y cómo se comunican. Es comparable al plano de un edificio: no dice qué color tendrá la pintura, pero fija cimientos, muros de carga y circulaciones. Esas decisiones se toman temprano, cuestan poco en papel y mucho después, porque cambiar la estructura de un sistema en funcionamiento obliga a revisar todo lo construido sobre ella. Una arquitectura clara permite que varias personas trabajen sin pisarse, que un cambio en una zona no rompa otra y que el sistema pueda crecer o integrarse con servicios externos. Una arquitectura confusa produce retrabajo, fallas difíciles de rastrear y dependencia de quien lo construyó. Por eso importa tanto como el presupuesto o el plazo: condiciona el costo de mantener el sistema durante años.

## Ejemplo
Supongamos que una pyme de Santa Cruz encarga un sistema de facturación. La primera versión funciona en una sola pantalla donde todo está mezclado. Un año después necesita agregar notas de crédito. Si las reglas del negocio están separadas de la pantalla y de la base de datos, el cambio toca dos archivos. Si todo está mezclado, hay que revisar el sistema completo y crece el riesgo de error.

## Para su negocio
Le ayuda a preguntar, antes de contratar un desarrollo, cómo estará dividido el sistema y qué pasa si mañana cambia una regla del negocio. Esa conversación revela si el proveedor piensa en el largo plazo o solo en entregar la primera versión.

## Referencias
- Autor: Mary Shaw
- Autor: David Garlan
- Autor: Len Bass
- Obra: Software Architecture: Perspectives on an Emerging Discipline (1996)
- Obra: Software Architecture in Practice (1998)

## Relacionados
[[Arquitectura por capas]] · [[Deuda técnica]] · [[Registro de decisiones de arquitectura (ADR)]] · [[Monolito y microservicios]]
