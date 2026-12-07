---
type: debate
status: decidido
created: 2026-12-06
tags: [debate, estrategia, sectores, clinica]
---
# MORBEX para clínicas y otros sectores
← [[Backlog]] · [[2026-12-06 Tres ideas de los videos y qué sumar ahora]]

Pregunta del fundador: ¿podría funcionar MORBEX para una clínica? ¿Adaptamos las ideas a sectores diferentes?

## Lo que dijo cada IA
| | Codex | DeepSeek | Gemini |
|---|---|---|---|
| ¿La clínica sufre el dólar? | Sí si importa reactivos, implantes, equipos o paga licencias en USD; poco si compra a distribuidores locales | Sí, pero menos de lo que parece: 15–30 % del costo en una clínica con laboratorio; casi nada en un consultorio. El dolor fuerte es «no llega el insumo» | Sí, sobre todo odontología, laboratorios y clínicas chicas; los seguros pagan aranceles fijos a 30–90 días |
| Datos de pacientes | Nunca | Nunca (secreto médico, aseguradoras) | Nunca: «suicida» para un fundador solo |
| Veredicto | Esperar | Esperar | No pivotar ni programar sectores aún |
| Primeros sectores | Repuestos, ferretería, agroinsumos | Farmacia, repuestos, ferretería | Celulares/tecnología, repuestos/ferretería, odontología/laboratorios chicos |
| Experimento | Hoja manual de 10–20 insumos de una clínica, costo de reposición y margen; ofrecer repetirlo pagado | 3 clínicas, facturas de 3 meses, PDF por WhatsApp; señal = «¿y mañana cuánto?» | 15 consultorios/laboratorios; señal = 3 vuelven solos en la semana 2 y pagan Bs 70–100/mes |

## Veredicto (Claude)
- **No pivotar a clínicas.** Las tres coinciden: el problema hoy no es el sector, es que todavía nadie vuelve cada semana. Cambiar de rubro no arregla eso.
- **No programar «perfiles de sector» todavía.** El patrón ya existe y es el mismo para todos: *compro o repongo en dólares, cobro en bolivianos, tengo que cuidar margen y caja*. Lo que cambia por rubro son los ejemplos y el vocabulario, no el código.
- **Regla dura:** MORBEX nunca recibe datos de pacientes (nombres, CI, diagnósticos, historias). Solo costos agregados de insumos.
- **Repuestos y ferretería** aparecen en las tres listas: son el primer lugar donde buscar invitados. Odontología o laboratorio chico es la versión «salud» con menos fricción que una clínica grande.
- **Experimento de 2 semanas, sin código:** con 1 o 2 negocios reales (un repuestero, una ferretería y, si aparece, un consultorio odontológico o laboratorio), tomar sus 10 insumos importados principales, calcular a mano con MORBEX (`/importar`, `/precio`) el costo de reposición y el margen, entregarlo por WhatsApp y medir si vuelven a pedirlo.

## Lo que queda en el backlog
- Hoja «10 insumos» como servicio manual del piloto (sin código).
- El «precio de reposición guardado + alerta de margen» que ya estaba en el backlog es justamente el patrón común: cuando exista, sirve para cualquier rubro.
