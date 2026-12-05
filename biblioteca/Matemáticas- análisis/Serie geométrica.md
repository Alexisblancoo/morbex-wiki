---
type: concepto
status: activo
id: serie-geometrica
titulo: "Serie geométrica"
ingles: "Geometric series"
tipo: concepto
area: "Matemáticas: análisis"
nivel: básico
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- análisis|Mapa - Matemáticas: análisis]]"
autores: ["Euclides", "Arquímedes"]
obras: []
relacionados: ["series-infinitas-y-criterios-de-convergencia", "valor-del-dinero-en-el-tiempo", "valor-actual-neto", "multiplicador-keynesiano", "retencion-y-churn"]
sinonimos: ["progresion geometrica", "suma geometrica infinita", "razon constante", "perpetuidad matematica"]
fuentes: []
tags: [biblioteca, matematicas-analisis]
---
# Serie geométrica

## En una frase
Serie infinita donde cada término se obtiene multiplicando el anterior por una razón constante, con suma finita cuando esa razón es menor que uno en valor absoluto.

## Explicación
Una serie geométrica tiene la forma a + ar + ar^2 + ar^3 + ..., donde a es el primer término y r es la razón constante entre términos consecutivos. La suma de los primeros n términos es a * (1 - r^n) / (1 - r) cuando r es distinto de 1. Si el valor absoluto de r es estrictamente menor que 1, entonces r^n tiende a cero al crecer n, y la suma infinita converge exactamente a a / (1 - r). Si |r| >= 1 y a no es cero, la serie diverge. Por su sencillez y fórmula cerrada, la serie geométrica es el bloque básico para comparar otras series y el fundamento directo de las fórmulas de descuento financiero, anualidades, perpetuidades y multiplicadores económicos.

## Ejemplo
Supongamos un acuerdo comercial en Santa Cruz donde se pagan 1.000 dólares hoy, 500 el próximo mes, 250 el siguiente y así reduciendo a la mitad cada periodo (razón r = 0,5). La suma de infinitos pagos converge a 1.000 / (1 - 0,5) = 2.000 dólares. En los primeros cuatro pagos ya se acumulan 1.875 dólares.

## Para su negocio
Da origen a las fórmulas de valor presente de perpetuidades, cuotas fijas de créditos, valor de vida del cliente con tasa de retención constante y el multiplicador del gasto. Resume en una sola división efectos que se repiten periodo tras periodo.

## Referencias
- Autor: Euclides
- Autor: Arquímedes

## Relacionados
[[Series infinitas y criterios de convergencia]] · [[Valor del dinero en el tiempo]] · [[Valor actual neto (VAN)]] · [[Multiplicador keynesiano]] · [[Retención y tasa de abandono (churn)]]
