---
type: plan
status: borrador
created: 2026-12-05
tags: [banca, b2b, dossier]
---
# Dossier para bancos (borrador de una página)
← [[Reporte de mejoras 2026-12-05]]

> Borrador interno. No se envía a nadie sin la aprobación del fundador ni antes de la beta con comerciantes.

## Qué es MORBEX
Un motor de datos cambiarios de Bolivia, **verificable**, para pymes e importadores de Santa Cruz. Baja los datos públicos del BCB cada día, **recalcula el tipo de cambio oficial con las operaciones publicadas** y lo explica en bolivianos.

## Evidencia (verificable hoy)
- **112 de 112** publicaciones del TCO recalculadas coinciden con el BCB (27-jun al 5-dic-2026). CSV descargable.
- Manifiesto de auditoría por reporte, con hora UTC, versión de código y de reglas, URL y SHA-256 del CSV del BCB.
- Chequeos de calidad que marcan sin borrar: salto mayor a 3 %, brecha P2P mayor a 15 %, huecos, totales que no cuadran, archivo truncado.
- Aritmética decimal exacta con el redondeo del BCB. Historial de pagos de solo agregar, con idempotencia, reversos y auditoría en Postgres.
- La IA solo redacta sobre números ya calculados. Un validador descarta cifras inventadas y consejos de inversión, y un test lo hace cumplir en cada cambio.
- Más de 520 tests automáticos.

## Qué podría ofrecer a un banco
1. **Informe mensual de exposición cambiaria de la cartera pyme:** agregado y anonimizado, con escenarios aritméticos del costo de importar, sin predicciones.
2. **Feed o API de datos verificados:** TCO recalculado, dispersión entre bancos, P2P y brecha, con linaje y huella.
3. **Calculadoras en marca blanca** para la banca pyme: costo de importar, caja y precio con margen.

## Lo que MORBEX no hace
No predice el tipo de cambio, no recomienda comprar ni vender, no mueve dinero, no guarda tarjetas y no capta fondos.

## Pendiente antes de mostrarlo
- [ ] Beta con 3 a 5 comerciantes reales y sus comentarios.
- [ ] Servidor 24/7 con página de estado y disponibilidad medida.
- [ ] Permiso escrito de CriptoYa para el uso comercial del P2P.
- [ ] Un informe de muestra con una cartera ficticia.
- [ ] Revisión legal del alcance (proveedor tecnológico, no entidad financiera).
