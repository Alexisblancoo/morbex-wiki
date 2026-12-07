---
type: concepto
status: activo
id: monolito-y-microservicios
titulo: "Monolito y microservicios"
ingles: "Monolith and microservices"
tipo: concepto
area: "Arquitectura de software"
nivel: básico
verificado: "Gemini y Codex, 2026-12-07"
arriba: "[[Mapa - Arquitectura de software]]"
autores: ["Martin Fowler", "James Lewis", "Sam Newman"]
obras: ["Microservices (2014)", "Building Microservices (2015)"]
relacionados: ["arquitectura-de-software", "ley-de-conway", "deuda-tecnica"]
sinonimos: ["monolito", "microservicios", "monolito vs microservicios"]
fuentes: []
tags: [biblioteca, arquitectura-de-software]
---
# Monolito y microservicios

## En una frase
Dos formas de repartir un sistema: una sola aplicación integrada o varias piezas independientes que se comunican por red.

## Explicación
El monolito concentra todo en una sola aplicación que se instala y se actualiza como un bloque. Los microservicios reparten el sistema en servicios pequeños e independientes que se comunican por red y suelen gestionar sus propios datos. La comparación comercial es un solo local con todas las secciones frente a varios locales especializados que se pasan clientes entre sí. El monolito suele ser más simple de operar y corregir cuando el equipo es chico; los microservicios permiten que equipos distintos avancen con más autonomía, pero agregan complejidad: llamadas que fallan, datos duplicados, versiones desincronizadas y un costo operativo mayor. Ninguno es superior en abstracto; la elección depende del tamaño del equipo, del volumen de cambios y de la tolerancia a fallas parciales.

## Ejemplo
Un importador con tres empleados maneja facturación, inventario y catálogo en un solo sistema. Con doce empleados y tres áreas que cambian a ritmos distintos, separar el catálogo del resto puede tener sentido; con tres personas, multiplicar los servicios agrega trabajo diario sin beneficio claro.

## Para su negocio
Ayuda a dimensionar la solución según su equipo real. Un sistema partido en muchas piezas exige más personal y más control; uno integrado exige menos coordinación pero concentra el riesgo en un solo punto.

## Referencias
- Autor: Martin Fowler
- Autor: James Lewis
- Autor: Sam Newman
- Obra: Microservices (2014)
- Obra: Building Microservices (2015)

## Relacionados
[[Arquitectura de software]] · [[Ley de Conway]] · [[Deuda técnica]]
