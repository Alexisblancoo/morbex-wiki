---
type: concepto
status: activo
id: series-de-fourier
titulo: "Series de Fourier"
ingles: "Fourier series"
tipo: concepto
area: "Matemáticas: análisis"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- análisis|Mapa - Matemáticas: análisis]]"
autores: ["Joseph Fourier", "Peter Gustav Lejeune Dirichlet"]
obras: ["Théorie analytique de la chaleur (1822)"]
relacionados: ["transformada-de-fourier", "espacios-de-hilbert", "ecuaciones-en-derivadas-parciales", "tendencia-y-estacionalidad"]
sinonimos: ["analisis de fourier", "descomposicion armonica", "serie trigonometrica", "armonicos"]
fuentes: []
tags: [biblioteca, matematicas-analisis]
---
# Series de Fourier

## En una frase
Descomposición de una función periódica en una suma infinita de senos y cosenos con distintas frecuencias y amplitudes.

## Explicación
Las series de Fourier permiten expresar casi cualquier función periódica —incluso con esquinas o saltos finitos— como una combinación lineal de ondas sinusoidales puras cuyas frecuencias son múltiplos enteros de una frecuencia base. Cada término, llamado armónico, lleva un coeficiente que se obtiene mediante integrales definidas y mide cuánto contribuye esa frecuencia a la señal original. Este descubrimiento, formulado por Joseph Fourier al estudiar la difusión del calor, transformó el análisis moderno y motivó definiciones más rigurosas de función, convergencia e integral. Cerca de una discontinuidad de salto, las sumas parciales presentan un pequeño sobreimpulso persistente llamado fenómeno de Gibbs. En el marco de los espacios de Hilbert, los senos y cosenos forman una base ortogonal completa.

## Ejemplo
Una onda cuadrada periódica que alterna entre +1 y -1 se escribe como (4/π) [sen(x) + sen(3x)/3 + sen(5x)/5 + ...]. En x = π/2, el primer término da 4/π ≈ 1,273; al añadir el segundo (donde sen(3π/2) = -1) baja a 4/π * (1 - 1/3) ≈ 0,849, acercándose progresivamente a 1.

## Para su negocio
Se emplea para modelar ciclos repetitivos en series de ventas, consumo eléctrico y demanda estacional, así como en compresión de audio, imágenes y procesamiento de señales. Enseña a separar un fenómeno complejo en ciclos simples superpuestos.

## Referencias
- Autor: Joseph Fourier
- Autor: Peter Gustav Lejeune Dirichlet
- Obra: Théorie analytique de la chaleur (1822)

## Relacionados
[[Transformada de Fourier]] · [[Espacios de Hilbert]] · [[Ecuaciones en derivadas parciales]] · [[Tendencia y estacionalidad]]
