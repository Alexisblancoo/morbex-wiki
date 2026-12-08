---
type: plan
status: activo
created: 2026-12-07
tags: [plan, agentes, ia, operacion]
---
# Equipo de IAs: quién hace qué

MORBEX funciona como un equipo pequeño. Claude Code es el jefe de obra, cada IA tiene un oficio y **nadie da por terminado su propio trabajo**: lo revisa otra. Todas leen `AGENTS.md` y anotan en [[log]]. Las decisiones grandes van a `debates/`.

## El equipo
| IA | Dónde corre | Oficio | Cuándo NO usarla |
|---|---|---|---|
| **Claude Code** (Opus) | Nube | Jefe de obra. Arquitectura, diseño de la web, integra lo que entregan las demás, corre las pruebas, hace commit y da el veredicto final | Tareas masivas y repetitivas: se las pasa a DeepSeek o a Qwen |
| **Codex** (gpt-6-luna, esfuerzo alto) | Nube, solo lectura | Auditor. Revisa código, seguridad y cifras; verifica fichas contra fuentes; da la segunda opinión en los debates | Escribir código nuevo: se le acaba la cuota rápido |
| **OpenCode + DeepSeek v4.1 flash** | Nube, gratis | Albañil. Pruebas, fichas de la Biblioteca, cambios en 1 o 2 archivos, borradores largos | Decisiones de arquitectura o de diseño |
| **OpenCode + GLM / Qwen nube** | Nube | Albañil de reserva cuando DeepSeek falla o se satura | Lo mismo que DeepSeek |
| **Gemini** (agy, neon medium) | Nube | Ojos. Ve videos de YouTube (uno por vez), lee capturas y pinturas, revisa la web como la vería una persona | Datos privados o secretos |
| **Mistral Vibe** (GLM 5.3 flash, gratis) | Nube | Tercera opinión y revisor de diffs; scripts de shell y despliegue en Oracle (bash, systemd). Reemplaza a Codex cuando se queda sin cuota. Se usa con `vibe --prompt-file archivo.txt --max-price 0` | Cálculos financieros |
| **Pi** (Kimi K2.7 por OpenRouter) | Nube / local | Programador de reserva con Kimi y, en la PC nueva, la carcasa para los Qwen locales. **Kimi necesita crédito en OpenRouter** (hoy da error 402). Mientras tanto sirve con un modelo gratis (`--model openrouter/nvidia/nemotron-3-ultra-550b-a55b:free`), pero hay que verificar lo que dice: el 8/12 inventó una cita | Datos privados (va a la nube) |
| **Hermes Agent** | Nube (OpenRouter) | Agente con herramientas y memoria; candidato a correr 24/7 en el servidor Oracle (tareas programadas, vigilar fuentes). **Necesita crédito en OpenRouter** (hoy da error 402) | Hasta tener crédito o un modelo gratis configurado |
| **Qwen 3.8 27B** (local) | PC nueva | Caja fuerte. Todo lo que tenga **datos privados**: libro de movimientos, SMS del banco, precios reales de comercios. Nada de eso sale a la nube | Diseño o código grande: es más lento |
| **Qwen 3.8 9B** (local) | PC nueva | Ayudante rápido. Etiquetar y enlazar notas, resumir `raw/`, revisar el frontmatter, inventar mensajes de prueba para el bot | Razonamiento difícil |

## Las reglas del equipo
1. **Un archivo, un escritor.** Dos IAs nunca editan el mismo archivo a la vez. Cada una trabaja en su rama (`ia/deepseek-…`, `ia/vibe-…`) y Claude la integra.
2. **Python calcula, la IA redacta.** Ninguna IA inventa un número: lo saca de `morbex.json` o de una prueba.
3. **Nada termina sin pruebas.** `uv run pytest`, `ruff`, y en la web `tsc`, `eslint` y `next build`. Si algo falla, no hay commit.
4. **Los datos privados no salen de la PC.** Libro, SMS y precios reales solo los ven los Qwen locales. Las IAs de la nube reciben cifras agregadas, sin nombres.
5. **Debate con veredicto.** Para decisiones grandes opinan Codex, DeepSeek y Gemini (más Vibe si hace falta), y Claude decide. Si el fundador no está de acuerdo, manda él.
6. **Todo se anota.** Una línea en [[log]] por tarea; los debates van en `debates/`, y las decisiones en [[plan/Decisiones]].

## Cómo pedirle algo a cada una (plantillas para copiar)
**Claude Code**: «Toma la tarea X de `plan/Backlog.md`. Consulta a Codex, DeepSeek y Gemini, da tu veredicto, impleméntala con pruebas y anótala en log.md.»

**Codex** (`codex exec -s read-only -c model_reasoning_effort=high "…"`): «Revisa el diff de la rama `ia/…`. Busca errores, riesgos de seguridad y cifras sin fuente. Responde con una lista priorizada y nada más.»

**DeepSeek** (`opencode run -m "opencode/deepseek-v4.1-flash-free#high" "…"`): «En `src/morbex/…` agrega X. Solo toca estos archivos: … Escribe las pruebas primero. Corre `uv run pytest` y `ruff` antes de terminar.»

**Gemini** (`agy --model gemini-4-neon-medium -p="…"`): «Mira este video [URL] y resume en 10 puntos lo que sirve para MORBEX, con el minuto de cada idea.» o «Mira esta captura de la web y dime qué se ve mal en celular.»

**Mistral Vibe** (`vibe`): «Escribe el script `deploy/…sh` para instalar MORBEX en Oracle Ubuntu con systemd. No uses secretos en el archivo; léelos de `.env`.»

**Qwen 27B local** (Pi u Ollama): «Lee `datos/privado/sms.csv` y clasifica cada movimiento en: ingreso, gasto, transferencia o duda. Responde en CSV.»

**Qwen 9B local**: «En estas 20 notas de `biblioteca/`, sugiere 3 enlaces `[[…]]` por nota hacia notas que ya existen. No inventes notas.»

## Lo que falta para que el equipo esté completo
| Qué | Dónde | Detalle |
|---|---|---|
| Instalar Ollama o LM Studio | PC nueva | Para correr los Qwen locales |
| Bajar Qwen 3.8 9B | PC nueva | En 4 bits pesa unos 6 GB. Necesita una gráfica de 8 GB o 16 GB de RAM |
| Bajar Qwen 3.8 27B | PC nueva | En 4 bits pesa unos 17 GB. Necesita una gráfica de 24 GB, o 32 GB de RAM y paciencia (en CPU es lento) |
| Crédito en OpenRouter (unos USD 5) | Cuenta | Activa Kimi K2.7 en Pi y Hermes. Sin crédito, las dos usan solo modelos gratis |
| Conectar Pi a los Qwen | PC nueva | Pi ya está instalado (v1.8). Falta apuntarlo a Ollama |
| Ramas por IA | Repo | Ramas `ia/…` y Claude integra |
| Evaluaciones del bot | Repo | 50 mensajes reales con la orden esperada (ver [[wiki/Arquitectura y MORBEX - lecciones]]); sirven para comparar modelos con números y no a ojo |

> Esta laptop tiene 3,4 GB de RAM y no tiene gráfica: aquí no corren modelos locales. La PC nueva sí.

## Orden sugerido (primera semana con la PC nueva)
1. Correr `instalar/instalar.ps1` (código + bóveda + Python + web).
2. Instalar Ollama, bajar Qwen 9B y probarlo con el set de evaluaciones del bot.
3. Bajar Qwen 27B y moverle las tareas privadas (libro, SMS, precios reales).
4. Instalar Pi y conectarlo a los Qwen.
5. Probar Mistral Vibe con el script de despliegue en Oracle.
6. Medir: errores por IA en las evaluaciones → cada oficio queda en la IA que menos se equivoca.
