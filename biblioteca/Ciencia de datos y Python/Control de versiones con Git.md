---
type: concepto
status: activo
id: control-de-versiones-con-git
titulo: "Control de versiones con Git"
ingles: "Version control with Git"
tipo: concepto
area: "Ciencia de datos y Python"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Ciencia de datos y Python]]"
autores: ["Linus Torvalds"]
obras: []
relacionados: ["reproducibilidad-cientifica", "prueba-automatizada", "python-como-lenguaje", "calidad-de-datos"]
sinonimos: ["git", "control de versiones", "git y versiones"]
fuentes: []
tags: [biblioteca, ciencia-de-datos-y-python]
---
# Control de versiones con Git

## En una frase
Git registra la historia de los cambios de un proyecto y permite volver a versiones anteriores sin sobrescribir el trabajo.

## Explicación
El control de versiones es una práctica que registra los cambios de un proyecto a lo largo del tiempo. Git es un sistema distribuido creado por Linus Torvalds en 2005 para gestionar el desarrollo del núcleo de Linux. Cada conjunto de cambios se guarda en un commit, que conserva una instantánea del proyecto, un mensaje y la referencia a la versión anterior. Las ramas permiten trabajar en líneas separadas y luego integrar los avances mediante fusiones. Al existir copias completas del historial en distintos equipos, el trabajo no depende de un único servidor. Git también facilita comparar versiones, identificar cuándo apareció un cambio y revertir modificaciones sin borrar la historia. No reemplaza por sí solo una copia de seguridad ni una revisión de calidad, pero aporta trazabilidad. En proyectos de datos, permite vincular un cálculo con la versión exacta del código que lo produjo.

## Ejemplo
Supongamos que un equipo de dos personas en Santa Cruz mantiene un script que resume 50 ventas. Una versión calcula un total de 10.000 dólares; un cambio posterior lo deja en 9.000 porque omite una venta de 1.000. Git permite comparar ambas versiones y ver qué línea cambió, sin reconstruir el archivo desde cero.

## Para su negocio
Ayuda a pensar la trazabilidad de los cálculos y a distinguir entre una copia de respaldo y un historial que explica quién cambió qué, cuándo y por qué.

## Referencias
- Autor: Linus Torvalds

## Relacionados
[[Reproducibilidad científica]] · [[Prueba automatizada]] · [[Python como lenguaje]] · [[Calidad de datos]]
