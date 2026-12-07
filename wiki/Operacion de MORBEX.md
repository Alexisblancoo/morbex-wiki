---
type: concepto
status: activo
created: 2026-12-06
tags: [operacion, seguridad, servidor, runbook]
---
# Operación de MORBEX (qué hacer cuando algo falla)
← [[index]] · [[2026-12-06 Ingenieros y formas de trabajo]] · [[Decisiones]]

Página corta para el día a día. Si algo se cae, se sigue esto en orden y después se anota la caída en la bitácora del final.

## Dónde corre cada cosa
| Pieza | Hoy | Desde Oracle |
|---|---|---|
| Reporte de las 8:00 | GitHub Actions | Igual (no depende de la PC) |
| Bot de Telegram | PC del fundador (`iniciar_morbex.bat`) | Servicio `morbex` en la VM |
| Web | PC (`localhost:3000`) | VM, detrás de HTTPS |
| Respaldos del libro | `data/respaldos`, 14 días | VM y otra copia fuera de Oracle |

## Chequeos rápidos
- **¿El bot está vivo?** Escribirle `/dolar`: si responde, está vivo.
  - En la PC: ver si la ventana minimizada sigue abierta.
  - En la VM: `systemctl status morbex` y `journalctl -u morbex -n 50`.
- **¿Llegó el reporte de hoy?** Correr `uv run morbex vigilar`: si algo falló, avisa por Telegram.
- **¿El respaldo sirve?** Correr `uv run morbex probar-respaldo`: lo restaura en un archivo aparte y cuenta las filas. Hacerlo una vez por semana.

## Si pasa esto
| Síntoma | Qué hacer |
|---|---|
| El bot no responde | En la PC, abrir `code\iniciar_morbex.bat`. En la VM, `sudo systemctl restart morbex` |
| El BCB no responde | Nada: el bot sigue con el último dato guardado y lo marca como vencido si pasa su vigencia. Nunca inventa un número |
| CriptoYa (P2P) no responde | Nada: la fila P2P desaparece hasta que vuelva |
| Se filtró el token del bot | 1. En @BotFather, `/revoke` y crear un token nuevo. 2. Cambiarlo en `.env` y en los Secrets de GitHub. 3. Reiniciar el bot. Nunca pegarlo en un chat ni en el repo |
| Se perdió o se dañó el libro | `probar-respaldo` para elegir el respaldo bueno; después restaurarlo en un archivo **nuevo** con `libro.restaurar` y cambiar la ruta. Nunca encima del que está en uso |
| La VM se queda sin memoria | El servicio tiene un tope de 700 MB y systemd lo reinicia solo. Si se repite, revisar `journalctl` |

## Seguridad del servidor (lista antes de abrir Oracle)
- [ ] Entrar por SSH **solo con llave**; sin root y sin contraseñas (`instalar.sh` lo hace si ya entras con llave).
- [ ] En la consola de Oracle, permitir el puerto 22 solo desde tu IP, si se puede. El bot no necesita ningún puerto de entrada.
- [ ] Actualizaciones automáticas (`unattended-upgrades`) y fail2ban (los instala `instalar.sh`).
- [ ] El `.env` con permisos 600 y del usuario `morbex`. **Token nuevo** para producción.
- [ ] 2FA en GitHub y en Oracle, con app o llave, nunca por SMS.
- [ ] Respaldo fuera de Oracle y una restauración probada.
- [ ] El CI en verde: tests, gitleaks, pip-audit y npm audit.
- [ ] Logs sin datos personales: nunca el texto de `/sms` ni de `/responder`, nunca cuentas completas.

## Bitácora de caídas
Una entrada por caída, sin culpables: **fecha · síntoma · causa · arreglo · cómo evitarlo.**
- 2026-12-06 · El bot dejó de responder · La PC se quedó sin memoria y se cerró la ventana del bucle · Se reinició el `.bat` · En Oracle lo reinicia systemd y tiene tope de memoria.
