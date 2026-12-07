---
type: concepto
status: activo
id: movimiento-reducido
titulo: "Movimiento reducido (prefers-reduced-motion)"
ingles: "Reduced motion (prefers-reduced-motion)"
tipo: concepto
area: "Diseño web e interfaces"
nivel: básico
verificado: "Codex, 2026-12-06"
arriba: "[[Mapa - Diseño web e interfaces]]"
autores: ["World Wide Web Consortium (W3C)"]
obras: ["Web Content Accessibility Guidelines 2.1 (2018)"]
relacionados: ["animacion-con-proposito-y-curvas-de-easing", "narrativa-con-scroll", "pautas-wcag-y-contraste-minimo", "rendimiento-web-y-core-web-vitals"]
sinonimos: ["prefers reduced motion", "reduccion de movimiento", "menos movimiento", "motion reduce"]
fuentes: []
tags: [biblioteca, diseno-web-e-interfaces]
---
# Movimiento reducido (prefers-reduced-motion)

## En una frase
Preferencia del sistema que pide reducir o eliminar animaciones no esenciales para evitar molestias y mareos.

## Explicación
La preferencia de movimiento reducido permite que el sistema operativo indique que una persona quiere menos animación. En CSS se consulta con la media query prefers-reduced-motion. No se trata solo de personas con epilepsia o trastornos vestibulares: también ayuda a quien se distrae o trabaja en equipos lentos. Al activarla, se reducen o eliminan movimientos no esenciales, como parallax, zooms, rebotes y transiciones largas. La información no puede depender del movimiento para entenderse. Las animaciones esenciales pueden conservarse en una forma más sobria, sin desplazamientos amplios. Probar con la preferencia activada revela componentes que se rompen o pierden contexto. La accesibilidad mejora cuando el movimiento es una capa opcional y no la única forma de explicar.

## Ejemplo
Una web de importador usa parallax en la portada. Supongamos que una clienta activa movimiento reducido porque las transiciones le marean. Al desactivar el desplazamiento y mantener solo cambios instantáneos, la información sigue completa y la página se vuelve más cómoda de leer.

## Para su negocio
Sirve para revisar qué animaciones son esenciales y cuáles pueden desaparecer cuando la persona pide menos movimiento.

## Referencias
- Autor: World Wide Web Consortium (W3C)
- Obra: Web Content Accessibility Guidelines 2.1 (2018)

## Relacionados
[[Animación con propósito y curvas de easing]] · [[Narrativa con scroll (scrollytelling)]] · [[Pautas WCAG y contraste mínimo]] · [[Rendimiento web y Core Web Vitals]]
