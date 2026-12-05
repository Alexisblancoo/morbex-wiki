---
type: plan
status: activo
created: 2026-12-05
tags: [syncthing, obsidian, iphone, sincronizacion]
---
# Sincronizar el vault con el iPhone (Syncthing)

## Cómo quedó la PC (hecho por Claude Code, 2026-12-05)
- El vault se movió de OneDrive a **`C:\MORBEX_wiki`**, para que OneDrive y Syncthing no se peleen por los mismos archivos.
- **Syncthing v2.1.7** quedó instalado y arranca solo con Windows (acceso directo en Inicio). Su panel está en http://127.0.0.1:8384 y solo se abre desde esta PC.
- La carpeta compartida se llama `morbex-wiki` (etiqueta "MORBEX_wiki").
- **ID de la PC:** `3DGQVCA-ZLSBMAD-KNUG23I-TL4UTQN-2G2IHGO-NAMFQWB-ADYAWDG-ONSWUQD`
- **No se sincroniza** (archivo `.stignore`):
  - `.git`: el historial queda solo en la PC;
  - `.obsidian/workspace*.json`: cada aparato guarda sus propias pestañas;
  - `.trash`.
- El firewall de Windows ya permite a Syncthing en el Wi-Fi de la casa.

## Qué app usar en el iPhone
Syncthing no tiene app oficial para iOS. Estas son las opciones (búsqueda del 2026-12-05):

| App | Precio | Ventaja | Límite |
|---|---|---|---|
| **VaultSync** (recomendada) | Gratis. Hay una suscripción opcional "Plus" para sincronizar en segundo plano | Hecha para Obsidian: deja el vault donde Obsidian lo busca. Es de código abierto (MPL-2.0) | Requiere iOS 18 o más nuevo. Sin Plus, sincroniza solo cuando abres la app |
| Synctrain | Gratis | Cliente general de Syncthing | Hay que apuntar la carpeta a Obsidian a mano. Algunos usuarios tuvieron que desactivar Face ID en la app |
| Möbius Sync | De pago para uso completo | La opción más antigua | Tarda en sincronizar en segundo plano |

## Pasos (con VaultSync), según su guía oficial de solución de problemas
**Estado:** el iPhone (`76BYSPT-…-Q3MWNAD`) ya está aceptado en la PC y tiene compartida la carpeta `MORBEX_wiki` (hecho el 2026-12-05).
1. **En Obsidian del iPhone, crea un vault vacío** con **«Store in iCloud» apagado**. El nombre da igual, por ejemplo `prueba`. Sin esto, la carpeta de Obsidian no aparece en el iPhone.
2. **En VaultSync toca «Connect Obsidian Folder»** → abajo **Browse** → **On My iPhone → Obsidian** → **Open**. Abre la carpeta Obsidian, sin entrar en ningún vault. No crees tú una carpeta llamada "Obsidian".
3. **En VaultSync, en «Pending Shares»**, acepta `MORBEX_wiki`. Deja la app abierta 20 a 30 segundos, con la PC prendida y en el mismo Wi-Fi.
4. Espera la primera copia: son unos 600 archivos y 5 MB. Después abre Obsidian, cambia de vault y elige **MORBEX_wiki**. El vault `prueba` se puede borrar.
5. Si Obsidian te pregunta por los plugins de la comunidad, actívalos: se usa solo **Templater**.

**Si no aparece:**
- Cierra y vuelve a abrir VaultSync: cambiar de app no basta.
- Mira la sección «Sync Issues».
- Si dice «Obsidian access expired», toca «Reconnect Obsidian Folder».

## Reglas
- La PC tiene que estar prendida y en el mismo Wi-Fi para sincronizar.
- Si dos aparatos editan la misma nota al mismo tiempo, Syncthing guarda una copia `.sync-conflict`. Hay que revisarla y borrarla a mano.
- Los agentes (Claude Code, Codex, OpenCode) siguen trabajando en `C:\MORBEX_wiki`. El código encuentra el vault con `code/src/morbex/rutas.py`, o con la variable `MORBEX_VAULT` si está definida.

Fuentes: [VaultSync (GitHub)](https://github.com/psimaker/vaultsync) · [VaultSync en App Store](https://apps.apple.com/app/vaultsync/id6761845197) · [Synctrain en App Store](https://apps.apple.com/ua/app/synctrain/id6553985316) · [Foro Obsidian: Syncthing + Möbius](https://forum.obsidian.md/t/sync-mac-pc-and-ios-using-syncthing-mobius-sync/72022)
