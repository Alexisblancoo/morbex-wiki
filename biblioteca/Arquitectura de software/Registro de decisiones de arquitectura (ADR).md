---
type: concepto
status: activo
id: registro-de-decisiones-de-arquitectura
titulo: "Registro de decisiones de arquitectura (ADR)"
ingles: "Architecture decision record"
tipo: concepto
area: "Arquitectura de software"
nivel: básico
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Michael Nygard"]
obras: ["Documenting Architecture Decisions (2011)"]
relacionados: ["arquitectura-de-software", "deuda-tecnica", "pruebas-automatizadas"]
sinonimos: ["adr", "registro de decisiones", "decisiones de arquitectura"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Registro de decisiones de arquitectura (ADR)

## En una frase
Documento breve que anota una decisión técnica, su contexto, las alternativas consideradas y sus consecuencias.

## Explicación
Un registro de decisiones de arquitectura es una nota corta, numerada y fechada, que explica por qué el sistema quedó como quedó. Suele tener cinco partes: el problema, las opciones evaluadas, la decisión tomada, su justificación y las consecuencias aceptadas. Se guarda junto al código, de modo que cualquiera que llegue después pueda leer la historia sin interrogar a quien ya no está. La analogía es el acta de una reunión de directorio: no evita la discusión, pero deja constancia de lo acordado y de lo que se descartó. Su valor aparece cuando alguien propone volver sobre un tema ya resuelto o cuando hay que explicar una decisión ante un auditor. El formato es deliberadamente liviano: una página, no un documento extenso que nadie mantiene.

## Ejemplo
Al armar el sistema de facturación, la pyme duda entre una base de datos local y un servicio en la nube. Se escribe un registro con los costos, la dependencia de internet y los respaldos de cada opción, y se anota la elegida con su motivo y su fecha.

## Para su negocio
Le da un archivo del porqué. Cuando cambia el proveedor o el encargado de sistemas, esos registros permiten entender el sistema sin depender de la memoria de una persona y discutir cambios con información.

## Referencias
- Autor: Michael Nygard
- Obra: Documenting Architecture Decisions (2011)

## Relacionados
[[Arquitectura de software]] · [[Deuda técnica]] · [[Pruebas automatizadas]]
