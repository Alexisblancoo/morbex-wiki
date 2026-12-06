---
type: debate
status: reemplazado
created: 2026-12-05
tags: [web, stack, decision]
---
# Stack de la web: Astro vs Next.js
> [!warning] Reemplazado el mismo día por [[2026-12-05 Stack web 2 - Next.js + FastAPI]]: la web pasó a ser el producto principal.
← [[Decisiones]] · [[Bibliotecas de animación]] · [[Espacio de diseño]]

**Pregunta del fundador:** ¿usamos Next.js? Consultados: DeepSeek (OpenCode) y Codex, por separado y con la misma pregunta. Veredicto: Claude.

## Opciones
- A) HTML generado por Python + GSAP (lo actual)
- B) Next.js
- C) Astro con islas de React
- D) Vite + React (SPA)

## DeepSeek: C) Astro
**Veredicto: C) Astro con islas de React.**

- **Por qué:** Astro es estático por defecto → poco JS, carga rápida en celulares bolivianos con 3G y SEO limpio. Las islas te dejan usar React Bits / Magic UI / Aceternity y GSAP solo donde hay animación, sin arrastrar una SPA completa. Para agentes es más predecible que Next y `generar.py` sigue siendo la única fuente de verdad.
- **Por qué no las otras:** A se queda corto para animaciones React; B es overkill (SSR que aún no necesitas, más costo y más piezas); D pierde SEO y es la más pesada de mantener a ciegas.
- **Datos Python → web:** `generar.py` deja de escribir HTML y escribe `web/src/data/*.json` (dólar, costos, respuestas reales del bot). GitHub Actions corre `uv run generar.py && astro build` a diario; el JSON queda versionado como respaldo. Sin API mientras la web sea privada: menos superficie y costo cero. Si luego hay tiempo real, un endpoint en la VM y `fetch` desde una isla.
- **Hosting:** Cloudflare Pages (gratis, CDN global, TLS, tráfico ilimitado aquí). La VM Oracle queda para el bot; GitHub Pages solo como respaldo.
- **Futuro login:** si se vuelve real, Astro SSR en la VM o Pages Functions + D1, sin reescribir la landing.
- **Riesgo:** dos runtimes (`.astro` vs `.tsx`) confunden al agente → islas duplicadas, hidratación de más y JS que se cuela. Mitigación: una isla = un componente, `client:visible` por defecto, y un check en CI del esquema del JSON y del peso del build.

## Codex: C) Astro
**Veredicto: C) Astro con islas de React.** Para MORBEX hoy, la web es principalmente una página editorial y estática; Astro deja que el contenido se cargue como HTML y reserva JavaScript para los componentes interactivos. Así se puede usar React para las animaciones deseadas sin convertir toda la página en una SPA. [Documentación de Astro sobre islas](https://docs.astro.build/en/concepts/islands/)

1. **Mantenimiento y rendimiento:** Mantiene la página simple para que los agentes la modifiquen, y el HTML estático es adecuado para SEO y celulares con conexiones lentas. GSAP puede animar las islas. A queda como alternativa válida si la web actual ya cumple el diseño; migrar solo por React Bits puede costar más de lo que aporta. Next.js y Vite + React añaden más JavaScript o complejidad para una landing.  
   **Login futuro:** Astro no impide añadir un panel, pero el login exigiría un backend o servicio aparte. Si el panel se convierte pronto en una parte central del producto, reconsideraría Next.js antes de construirlo.
2. **Datos de Python:** generar un JSON durante el build junto con los datos del BCB y ejemplos reales del bot; Astro lo incorpora al HTML o lo entrega como archivo estático. La web presenta esos datos: Python sigue siendo quien calcula. Para datos que deban actualizarse durante el día, publicar un JSON actualizado o servirlo mediante una API; no hace falta API para la landing.
3. **Alojamiento:** Cloudflare Pages para la web estática, con costo inicial cero y distribución global según sus límites publicados. [Límites de Pages](https://developers.cloudflare.com/pages/platform/limits/) Oracle para el bot Python; evitaría servir la web desde la misma VM para mantener ambos despliegues independientes.
4. **Riesgo:** demasiadas islas y animaciones pueden empeorar el rendimiento móvil. Mitigación: animar solo secciones visibles, respetar `prefers-reduced-motion` y medir el peso de JavaScript antes de publicar.

Next.js admite exportación estática, pero sus funciones de servidor no están disponibles en ese modo; al añadirlas habrá que cambiar el despliegue. [Guía oficial de exportación estática](https://nextjs.org/docs/app/guides/static-exports)

## Veredicto de Claude: **C) Astro con islas de React** (decidido el 2026-12-05)
1. **La web es contenido con algunas partes vivas.** Astro manda HTML ya armado (rápido en celulares con mala señal, bueno para Google) y carga React **solo** en las piezas animadas.
2. **React Bits, Magic UI y Aceternity funcionan igual**, como islas de React. Lo que quiere el fundador entra entero.
3. **Next.js no se descarta para siempre.** Si algún día el panel con login de clientes pasa a ser el centro del producto, se evalúa de nuevo. Hoy el canal principal es Telegram, y Next.js sumaría servidor y complejidad que no necesitamos.
4. **Python sigue siendo el que calcula.** `web/generar.py` deja de escribir HTML y escribe un JSON con los datos reales y las respuestas del bot; Astro lo muestra.
5. **Alojamiento:** mientras sea privado, se ve en la PC. Al publicarse, Cloudflare Pages (gratis, con red global); la VM de Oracle queda solo para el bot.

**Reglas para los agentes:**
- Una isla es un componente, con `client:visible` por defecto.
- Respetar «reducir movimiento».
- Medir el peso del JavaScript antes de publicar.
- Conservar el aviso de licencia de cada componente copiado (React Bits: MIT + Commons Clause).
