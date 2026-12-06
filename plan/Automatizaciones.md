---
type: plan
status: activo
created: 2026-12-05
tags: [automatizacion, operacion, github-actions]
---
# Automatizaciones de MORBEX
← [[Backlog]] · [[Reporte de mejoras 2026-12-05]] · [[Plan de incidentes]]

Las tres IAs coincidieron en lo mismo: *los grandes no tienen más talento, tienen más documentado y automatizado.* Todo corre gratis en GitHub Actions y avisa por el Telegram privado del fundador.

| # | Automatización | Cuándo | Qué hace | Estado |
|---|---|---|---|---|
| 1 | **Reporte diario** | 08:07 (respaldos 08:41 y 09:53) | Tests, baja el BCB y el P2P, envía el reporte y guarda la auditoría | ✅ desde el 04-12 |
| 2 | **Aviso si el reporte falla** | Al fallar el n.º 1 | Telegram al fundador con el enlace al error | ✅ nuevo |
| 3 | **Vigilancia diaria** | 10:47 | Revisa que salió el reporte, que el recálculo del TCO coincidió y que hubo P2P. Si todo está bien, no envía nada | ✅ nuevo |
| 4 | **Resumen semanal** | Lunes 08:23 | Dólar de la semana, brecha P2P, reportes enviados, recálculos y avisos | ✅ nuevo |
| 5 | **Pruebas en cada cambio** | Cada push | Ruff, los más de 530 tests de Python, tipos y compilación de la web | ✅ nuevo |
| 6 | **Dependabot** | Lunes (librerías); mensual (Actions) | Abre un pull request si hay versiones nuevas o arreglos de seguridad | ✅ nuevo |
| 7 | **Alertas del dólar** (bot) | Cada 30 min, con la PC o el servidor prendidos | Avisa a cada usuario cuando el dólar cruza su umbral | ✅ desde el 05-12 |
| 8 | **Nota de mercado en Obsidian** (bot) | Al refrescar datos | Escribe la nota del día en `diario/mercado` | ✅ desde el 05-12 |
| 9 | Respaldo de la base de Postgres y prueba de restauración mensual | Diario y mensual | — | ⬜ cuando exista el servidor de Oracle |
| 10 | Monitor de la web publicada (cada 5 min) | — | — | ⬜ al publicar (por ejemplo, UptimeRobot gratis) |

## Cómo verlas
En GitHub: repo `morbex` → pestaña **Actions**. Cada flujo tiene el botón **Run workflow** para correrlo a mano.
