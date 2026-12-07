---
type: concepto
status: activo
id: rendimiento-web-y-core-web-vitals
titulo: "Rendimiento web y Core Web Vitals"
ingles: "Web performance and Core Web Vitals"
tipo: concepto
area: "Diseño web e interfaces"
nivel: intermedio
verificado: "Codex, 2026-12-06"
arriba: "[[Mapa - Diseño web e interfaces]]"
autores: ["Google"]
obras: ["Web Vitals (2020)"]
relacionados: ["diseno-responsivo", "movimiento-reducido", "experiencia-de-usuario", "narrativa-con-scroll"]
sinonimos: ["core web vitals", "cwv", "web vitals", "metricas de rendimiento web"]
fuentes: []
tags: [biblioteca, diseno-web-e-interfaces]
---
# Rendimiento web y Core Web Vitals

## En una frase
Métricas de experiencia web centradas en carga, respuesta e estabilidad visual, medidas con datos de usuarios reales.

## Explicación
Core Web Vitals es un conjunto de métricas de Google para describir la experiencia de carga y respuesta de una página. Largest Contentful Paint mide cuándo aparece el elemento principal; Interaction to Next Paint, la demora de respuesta a las interacciones; y Cumulative Layout Shift, la estabilidad visual. Google considera buenos valores cuando LCP está en 2,5 segundos o menos, INP en 200 milisegundos o menos y CLS en 0,1 o menos, medidos en el percentil 75 de usuarios reales. Los datos de laboratorio ayudan a diagnosticar, pero no reemplazan las mediciones de campo. Imágenes pesadas, scripts bloqueantes y avisos que empujan el contenido son causas frecuentes. La métrica no mide la calidad total del producto, pero sí una parte concreta de la experiencia.

## Ejemplo
La portada de un importador tarda en mostrar la foto principal porque carga un video pesado. Supongamos que el elemento más grande tarda 5 segundos en aparecer. Al servir una imagen comprimida y reservar su espacio, la carga visible mejora y el contenido deja de saltar durante la lectura.

## Para su negocio
Permite relacionar lentitud, cambios de diseño y estabilidad visual con la experiencia concreta de quien usa el sitio.

## Referencias
- Autor: Google
- Obra: Web Vitals (2020)

## Relacionados
[[Diseño responsivo]] · [[Movimiento reducido (prefers-reduced-motion)]] · [[Experiencia de usuario (UX)]] · [[Narrativa con scroll (scrollytelling)]]
