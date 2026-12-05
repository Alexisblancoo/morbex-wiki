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

## Pasos (con VaultSync)
1. Instala **Obsidian** y **VaultSync** desde la App Store.
2. En VaultSync elige agregar tu propio Syncthing y escanea o pega el **ID de la PC** de arriba.
3. Avisa a Claude Code o abre http://127.0.0.1:8384 en la PC para **aceptar el iPhone** y compartirle la carpeta `MORBEX_wiki`.
4. VaultSync detecta el vault y hace la primera copia. Después abres Obsidian y ahí está.
5. **Costumbre segura:** antes de editar en el iPhone, abre VaultSync para traer lo último. Al terminar, ábrelo otra vez para enviar tus cambios. iOS no deja que la sincronización corra libre en segundo plano.

## Reglas
- La PC tiene que estar prendida y en el mismo Wi-Fi para sincronizar.
- Si dos aparatos editan la misma nota al mismo tiempo, Syncthing guarda una copia `.sync-conflict`. Hay que revisarla y borrarla a mano.
- Los agentes (Claude Code, Codex, OpenCode) siguen trabajando en `C:\MORBEX_wiki`. El código encuentra el vault con `code/src/morbex/rutas.py`, o con la variable `MORBEX_VAULT` si está definida.

Fuentes: [VaultSync (GitHub)](https://github.com/psimaker/vaultsync) · [VaultSync en App Store](https://apps.apple.com/app/vaultsync/id6761845197) · [Synctrain en App Store](https://apps.apple.com/ua/app/synctrain/id6553985316) · [Foro Obsidian: Syncthing + Möbius](https://forum.obsidian.md/t/sync-mac-pc-and-ios-using-syncthing-mobius-sync/72022)
