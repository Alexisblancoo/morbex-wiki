---
type: debate
status: decidido
created: 2026-12-06
tags: [competencia, investigacion, rea, bot, web]
---
# Análisis de competidores y lo que se adaptó
← [[Competencia]] · [[Backlog]] · [[2026-12-06 Monte Carlo, caja en la web y referencias globales]]

El fundador pidió aplicar REA a lo más parecido a MORBEX, revisar sus páginas y sus métodos de trabajo, y adaptar lo útil. También pidió el recibo, los últimos 5 cálculos y el libro del diferencial.

## Qué pasó con REA (honesto)
- REA se lanzó con Edge sin ventana. **Edge entró solo con la cuenta Microsoft del fundador** y mostró «sincronizando datos», así que REA analizó ese diálogo y no las páginas. Además respondió `target_not_allowed`.
- **Medidas tomadas:**
  - se cerraron las 13 ventanas que quedaron abiertas;
  - **se borró el perfil temporal**;
  - nunca más Edge para REA.
- Las páginas se leyeron con lectura simple, sin navegador y sin iniciar sesión, usando el método de REA (Comprobado / Suposición / No visto).

## Lo que muestra cada uno (superficie pública)
| Quién | Para quién | Método de trabajo | Señales de confianza |
|---|---|---|---|
| **iBanFirst** | Pymes con pagos internacionales | Cuentas en varias monedas, pagos, alertas de tasa, simulador de riesgo cambiario | «Más de 10.000 empresas»; regulado por el Banco Nacional de Bélgica |
| **Xe Business** | Empresas que pagan a proveedores afuera | Escribe el monto, la tasa se fija al confirmar, **comprobante descargable**, «FX Health Check» de 2 minutos | 17.000+ empresas; licencias; de Euronet |
| **CashRun** | Pymes con miedo a quedarse sin caja | Sube un CSV (monto, fecha, certeza, variación) y recibe un PDF con bandas p10–p90 a 180 días; USD 29 | Cifras de marketing **sin fuente** («95 % de precisión») |
| **Kantox** | Tesorerías medianas y grandes | Toma lo que debe en otras monedas del ERP, reglas de cobertura, **«proteger el dólar de presupuesto»** | Autorizado por la FCA, ISO 27001 |
| **Kyriba** | Tesorería de empresas grandes | Conectar, pronosticar, proteger, optimizar | Logos de clientes; afirmaciones sin fuente |
| **Bancóldex** | Pymes de Colombia | Curso gratis de 1 hora con simulador de forwards y certificado | Banco de desarrollo del Estado |
| **Fluenccy** | Pymes de Australia y Nueva Zelanda | Conecta facturas; muestra lo que pagas de más por el dólar sin verlo («hidden FX costs») | Licencia AFSL |
| **HedgeFlows** | — | No se pudo leer: la herramienta rechazó el dominio | — |

**Ninguno muestra el dólar oficial boliviano verificado.** Todos los que mueven dinero tienen licencia; MORBEX no mueve dinero, y por eso sigue siendo solo información.

## Qué se adaptó (hecho)
| Idea | De quién | En MORBEX |
|---|---|---|
| Comprobante del cálculo | Xe | **Recibo**: botón en el bot y `/recibo`; en la web, «Recibo para imprimir o guardar en PDF». Lleva fecha, dólar usado, fuente y un código que cambia si cambia el cálculo |
| Lo que pagas de más por el dólar sin verlo | Fluenccy | **Libro del diferencial**: `/compre 5000 a 12,40` y `/diferencial` (cuánto costó la brecha en el año, mes por mes) |
| Cuánto pago de más con esta cotización | Xe, Fluenccy | **`/cotizacion 12,40 5000`**: la diferencia frente al oficial por dólar, en % y en total |
| Proteger el dólar de presupuesto | Kantox | **`/perfil presupuesto 12,20`**: `/dolar`, `/cuanto` y `/cotizacion` dicen cuántos centavos está el oficial por encima o por debajo |
| Bandas de caja | CashRun | Ya lo hacía `/caja` (Monte Carlo y cuadrícula de 100) |
| Volver sin cuenta | — | **Últimos 5 cálculos** en el navegador, con «Repetir con el dólar de hoy». No salen de la PC del usuario |

## Lo que NO se copia
- Ejecutar pagos o coberturas (iBanFirst, Kantox, Kyriba): exige licencia y sería recomendar instrumentos financieros.
- Cifras de marketing sin fuente (CashRun, Kyriba): va contra «explica, no adivina».
- Conectar con ERP o con bancos: todavía no hay clientes que lo necesiten.

## Pendiente (backlog)
- «Chequeo cambiario de 2 minutos» (como el FX Health Check de Xe): 5 preguntas que terminan en qué comando usar.
- Curso corto con simulador (como Bancóldex): microlecciones en la Biblioteca.
- `/cotizacion` y el dólar de presupuesto en la web.
- Repetir REA con un Chromium aislado en la PC nueva.
