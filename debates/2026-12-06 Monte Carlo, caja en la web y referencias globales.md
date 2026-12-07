---
type: debate
status: decidido
created: 2026-12-06
tags: [debate, web, caja, montecarlo, competencia]
---
# Monte Carlo, caja en la web y referencias globales
← [[Backlog]] · [[Decisiones]] · [[Competencia]] · [[2026-12-06 Respuestas cortas, perfil y calculos avanzados]]

El fundador pidió desarrollar el Monte Carlo, completar `/caja`, mejorar la web y buscar lo más parecido a MORBEX en el mundo. Consultados: Codex, DeepSeek y Gemini (neon).

## Lo más parecido a MORBEX afuera
| Referencia | Qué hace | Qué tomamos |
|---|---|---|
| iBanFirst, HedgeFlows (desde ~£99/mes), Xe Business | Pagos y riesgo cambiario para pymes que importan; alertas de tasa | Alertas por umbral (ya tenemos `/alerta`); el recibo con la tasa usada |
| Corpay | Guías de riesgo cambiario para pymes | Fichas cortas por rubro, imprimibles |
| CashRun | Sube un CSV y corre 20.000 simulaciones: ¿cuándo me quedo sin caja? | La frase única «en X de cada 100…» |
| Bancóldex (Colombia) | Plataforma pública de coberturas con módulos de capacitación | Microlecciones de 3 minutos en la Biblioteca |
| Kantox, Kyriba | Tesorería y coberturas para empresas grandes | **Nada**: ejecutar coberturas implica recomendar instrumentos financieros |

Lo que ninguno hace: el dólar oficial boliviano verificado contra las operaciones del BCB.

## En qué coincidieron las 3 IAs
- Llevar a la web `/caja` con el Monte Carlo y «qué pesa más», **la frase primero**.
- «Qué pesa más» en **barras horizontales** (gráfico tornado).
- Para que no parezca pronóstico:
  - semanas, nunca fechas;
  - «de cada 100», sin decimales;
  - el aviso junto al resultado.
- Razones para volver:
  - guardar los últimos cálculos en el navegador, sin cuentas;
  - un **recibo del cálculo** con la tasa, la fecha y los supuestos, para mandarlo al socio o al contador.
- Bibliotecas: SVG propio (0 KB) o uPlot (MIT, ~45 KB). Evitar D3, Recharts y Three.js.

## Desacuerdos y veredicto
| Tema | Codex | DeepSeek | Gemini | Veredicto |
|---|---|---|---|---|
| Cómo mostrar el Monte Carlo | Frase + abanico discreto | Abanico de 3 líneas | **Cuadrícula de 100 cuadros**: el abanico parece bola de cristal | **Cuadrícula de 100**, en estilo grabado |
| Dónde corre la simulación | En TypeScript | En el servidor | En el navegador | **En Python**: regla del proyecto (los números los calcula código determinista en Python) |
| Subir CSV (CashRun) | — | Versión de pegar texto | No: la pyme rara vez tiene un CSV limpio | Después, cuando haya clientes reales |

## Qué se hizo
- `montecarlo.py`:
  - 2.000 caminos del dólar, sorteando los cambios semanales reales del oficial (23 semanas), **sin tendencia**;
  - semilla fija, así la misma consulta da el mismo resultado;
  - con menos de 8 semanas no simula;
  - control: con el dólar quieto da el mismo faltante que `/caja`.
- `caja.que_pesa_mas`: dólar +10 %, flete y aduana +20 %, ventas −20 % o 2 semanas tarde. `caja.ventas_para_no_perder`: punto de equilibrio.
- Bot: `/caja` completo con «¿Qué pesa más?», el punto de equilibrio y la simulación. La versión corta muestra el faltante, lo que más pesa y la chance de quedar en rojo.
- Web: pestaña **«¿Me alcanza la caja?»** (`/api/caja`) con:
  - la frase del faltante;
  - la cuadrícula de 100 cuadros, en rojo carmín los caminos con la caja en negativo;
  - las barras de «qué pesa más»;
  - las semanas clave.
- **Error real encontrado:** 8 consultas simultáneas a `/api/caja` daban error 500 porque faltaba el candado de un hilo. Está corregido y tiene una prueba.

## Ejemplo real (dólar Bs 12,09, 5/12/2026)
FOB USD 20.000, flete 2.500, aduana Bs 45.000, ventas Bs 400.000 y caja Bs 280.000:
- faltan Bs 37.025 en la semana 11;
- queda en rojo en 98 de cada 100 caminos;
- en 9 de cada 10 caminos, el faltante no pasa de Bs 63.278;
- lo que más pesa es el dólar (+Bs 19.948);
- para no perder hay que vender Bs 317.025.

Con Bs 330.000 de caja, el resultado baja a 25 de cada 100.
