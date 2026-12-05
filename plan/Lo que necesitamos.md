---
type: plan
status: activo
created: 2026-12-04
tags: [setup, checklist]
---
# Lo que necesitamos (verificado el 2026-12-04)

## ✅ Ya lo tienes
- [x] **Git**, configurado con tu nombre
- [x] **GitHub CLI** (`gh`), con sesión iniciada
- [x] **uv** 0.12 + **Python 3.14** (instalado vía uv). El `python` de la Microsoft Store no sirve; usaremos `uv run`.
- [x] **Node.js** (para la web más adelante)
- [x] **Codex CLI**: debates y code review
- [x] **OpenCode CLI**
- [x] **Antigravity**: CLI `agy` 1.5 + IDE
- [x] **Obsidian** con el vault `MORBEX_wiki`

## ⏳ Falta (en orden)
| # | Qué | Para qué | Costo | Quién |
|---|---|---|---|---|
| 1 | ✅ Repo privado `Alexisblancoo/morbex` creado (2026-12-04) | Guardar el código + automatizar con GitHub Actions | 0 | hecho |
| 2 | Canal de entrega: depende de [[Canales de entrega]] (si es Telegram privado: crear el bot con @BotFather) | Recibir el reporte diario para pruebas | 0 | TÚ (5 min) |
| 3 | **Clave API de Claude** (console.anthropic.com) | Que el bot redacte la explicación | ~5–15 USD/mes | TÚ |
| 4 | Cuenta de X y/o LinkedIn de MORBEX | Distribución, porque no hay contactos | 0 | TÚ |
| 5 | ✅ BCB: CSV oficial encontrado e implementado | Fuente nº 1 | 0 | hecho |
| 6 | Revisar los términos de uso de Binance P2P | Riesgo de scraping | 0 | GM/CX |
| 7 | Hermes Agent y Mistral Vibe accesibles desde la terminal | No aparecen en el PATH; no son urgentes (GitHub Actions hace de cron) | 0 | TÚ (después) |

## 🕒 Más adelante (cuando haya alguien dispuesto a pagar)
- **Cobros en Bolivia**: Stripe no opera en Bolivia. Las opciones son QR Simple (bancos), transferencia, Tigo Money o USDT. Hay que investigar las implicancias con la ASFI.
- **Formalización**: NIT en Impuestos Nacionales + registro en SEPREC + facturación electrónica (SIAT).
- Dominio `.bo` o `.com`, y hosting de la web.
- 1 hora con un abogado: la línea entre "información" y "asesoría", y la publicación de cotizaciones.

## ❌ No lo necesitamos por ahora
Docker, Postgres, servidor propio, Vercel, WhatsApp API, pasarela de pagos.

Relacionado: [[Roadmap]] · [[Backlog]]
