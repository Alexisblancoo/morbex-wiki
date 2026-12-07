---
type: concepto
status: activo
id: diseno-antipatron
titulo: "Diseño antipatrón"
ingles: "Anti-pattern"
tipo: concepto
area: "Diseño web e interfaces"
nivel: intermedio
verificado: "Codex, 2026-12-06"
arriba: "[[Mapa - Diseño web e interfaces]]"
autores: ["Andrew Koenig", "William J. Brown"]
obras: ["AntiPatterns: Refactoring Software, Architectures, and Projects in Crisis (1998)"]
relacionados: ["patrones-oscuros", "experiencia-de-usuario", "carga-cognitiva", "prueba-de-usabilidad"]
sinonimos: ["antipatron", "antipattern", "mala practica de diseno", "patron problematico"]
fuentes: []
tags: [biblioteca, diseno-web-e-interfaces]
---
# Diseño antipatrón

## En una frase
Solución repetida que parece razonable pero genera más problemas de los que resuelve, sobre todo en el uso cotidiano.

## Explicación
Un antipatrón es una solución recurrente que parece adecuada pero produce consecuencias peores que el problema original. El término se popularizó en el desarrollo de software, aunque también se aplica a interfaces y procesos. En diseño web aparecen como menús que esconden lo esencial, carruseles que nadie controla, ventanas emergentes que interrumpen o botones deshabilitados sin explicación. Suelen nacer de una decisión local que ignora el recorrido completo y el costo de mantenimiento. Detectarlos exige observar el uso real, no solo la pantalla aislada. No todo patrón repetido es un antipatrón: el contexto y la ejecución cambian el resultado. Documentar el problema, la alternativa y el efecto ayuda a evitar que vuelva. La crítica debe apuntar a la solución, no a las personas.

## Ejemplo
Una tienda cruceña coloca un carrusel automático con cinco ofertas en la portada. Supongamos que los clientes solo ven la primera imagen y no encuentran el enlace de contacto. Al sustituirlo por tres accesos fijos y un texto claro, el equipo comprueba que la información importante deja de depender del movimiento.

## Para su negocio
Permite reconocer soluciones que se repiten por costumbre y evaluar su costo real en el recorrido del cliente y en el mantenimiento.

## Referencias
- Autor: Andrew Koenig
- Autor: William J. Brown
- Obra: AntiPatterns: Refactoring Software, Architectures, and Projects in Crisis (1998)

## Relacionados
[[Patrones oscuros (dark patterns)]] · [[Experiencia de usuario (UX)]] · [[Carga cognitiva]] · [[Prueba de usabilidad]]
