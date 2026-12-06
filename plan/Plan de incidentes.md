---
type: plan
status: activo
created: 2026-12-06
tags: [operacion, incidentes, runbook]
---
# Plan de incidentes (qué hacer si algo falla)
← [[Automatizaciones]] · [[Qué es MORBEX - posicionamiento]] · [[Dossier para bancos]]

Para cuando algo sale mal. Cada caso dice **cómo te enteras**, **qué hacer primero** y **qué decirle a los usuarios**. La regla es una sola: **antes que un número falso, ningún número.**

## Niveles
| Nivel | Qué significa | Ejemplo | Tiempo para actuar |
|---|---|---|---|
| **Grave** | Puede llegar un número falso a un usuario | El recálculo del TCO no coincide | En la hora |
| **Medio** | Falta información, pero lo que se muestra es correcto | No hubo P2P hoy | En el día |
| **Leve** | Algo se ve mal o anda lento | Un texto cortado en la web | En la semana |

## Casos
### 1. El reporte diario no salió
- **Te enteras por:** el Telegram "el reporte diario falló" o la vigilancia de las 10:47.
- **Primero:** en GitHub, pestaña Actions → «Reporte diario» → abrir la corrida en rojo y leer el paso que falló.
- **Si fue el BCB** (su web caída o el archivo cambió de formato): esperar y correrlo a mano con **Run workflow**. Si el formato cambió, se ajusta el código **con tests** antes de volver a enviar.
- **A los usuarios:** nada, salvo que pase el mediodía. En ese caso: "Hoy el BCB no publicó a tiempo; el reporte sale apenas publique."

### 2. El recálculo del TCO no coincide con el BCB (grave)
- **Te enteras por:** la vigilancia, o la sección «Para revisar» del reporte.
- **Primero:** no mostrar ese día a nadie nuevo. Revisar en `historial/auditoria/<fecha>.json` la huella del archivo y la regla aplicada.
- **Las causas posibles:** el BCB cambió la regla (una resolución nueva), corrigió el dato o hay un error nuestro.
- **Después:** si cambió la regla, se registra en **Cambios** con su fecha, nunca en silencio.

### 3. Una fuente se cae por varios días (P2P o CriptoYa)
- **Primero:** el reporte ya avisa "P2P no disponible". No se inventa ni se repite el dato viejo como si fuera de hoy.
- **Si son más de 3 días:** evaluar una fuente alternativa con un debate en `debates/`.

### 4. Se filtró una clave (token de Telegram u otra)
1. **Revocarla de inmediato:** en @BotFather, `/revoke` para el bot.
2. Poner la nueva en `code/.env` y en GitHub → Settings → Secrets.
3. Revisar en GitHub que la clave nunca haya quedado en un commit. Si quedó, rotarla igual: borrar el commit no alcanza.
4. Anotar en `log.md` qué pasó y cómo se resolvió.

### 5. La web o el bot no responden
- **Hoy:** el bot corre en la PC del fundador, así que primero hay que ver si está prendida y si está abierto `iniciar_morbex.bat`.
- **Con el servidor de Oracle:** `systemctl status morbex` y revisar los registros. El servicio se reinicia solo.

### 6. Un usuario reporta un número raro
1. Pedirle una captura y la hora.
2. Buscar el código de auditoría del día y comparar.
3. Contestarle siempre, aunque el número esté bien, con la explicación y el enlace a **Metodología**.

## Después de cada incidente (5 minutos)
Una línea en `log.md` con qué pasó, por qué, cómo se arregló y qué cambiamos para que no se repita. Si hubo un número equivocado, también una entrada en **Cambios** de la web.
