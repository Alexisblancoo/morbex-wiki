---
type: plan
status: activo
created: 2026-12-05
tags: [servidor, oracle, despliegue]
---
# Servidor Oracle Cloud: paso a paso
← [[Lo que necesitamos]] · decisión: servidor gratis 24/7 para el bot

**Para qué:** que @Morbex_bot responda y avise de alertas **aunque tu PC esté apagada**. El reporte de las 8:07 sigue en GitHub Actions; esto es solo para el bot.

## Tu parte (unos 20 minutos)
1. Entra a **cloud.oracle.com/free** y toca **Start for free**.
2. Llena los datos con tu correo. En país pones **Bolivia**.
3. **Región de inicio (Home Region):** elige **Brazil East (São Paulo)** o **Chile Central (Santiago)**, que son las más cercanas. **No se puede cambiar después.**
4. **Tarjeta:** Oracle la pide solo para verificar que eres una persona. Hace un cobro temporal pequeño y lo devuelve. **No actives "Upgrade to Pay As You Go"**: si te lo ofrece, dile que no, y así nunca te cobra.
5. Cuando entres al panel, ve a **menú ☰ → Compute → Instances → Create instance**:
   - **Name:** `morbex`
   - **Image:** toca *Change image* → **Canonical Ubuntu 24.04**.
   - **Shape:** toca *Change shape* → **Ampere → VM.Standard.A1.Flex**, con **1 OCPU y 6 GB**. Tiene que decir *Always Free-eligible*.
     - Si al crear te sale **"Out of capacity"**, vuelve y elige **Specialty and previous generation → VM.Standard.E2.1.Micro**, que también es gratis.
   - **Networking:** deja lo que viene por defecto, con **Assign a public IPv4 address** marcado.
   - **Add SSH keys:** elige **Generate a key pair for me** y toca **Save private key**. Se descarga un archivo `.key`. **Guárdalo bien: es la llave del servidor.**
6. Toca **Create** y espera a que diga **Running**, más o menos 2 minutos.
7. Copia la **Public IP address** (algo como `150.230.xx.xx`).

**Me pasas solo dos cosas:** la **IP pública** y **dónde quedó el archivo `.key`** (normalmente en `Descargas`). La llave **no la pegues en el chat**: solo dime la ruta.

## Mi parte (automática)
1. Me conecto por SSH con tu llave.
2. Corro `deploy/instalar.sh`, que hace esto:
   - actualizaciones automáticas de seguridad;
   - memoria extra;
   - zona horaria de Bolivia;
   - un usuario `morbex` sin permisos de administrador;
   - una **llave de solo lectura** para el repo privado;
   - instalación del código y una primera descarga de datos del BCB.
3. Copio el `.env` (token y chat) por SSH cifrado, con permisos que solo puede leer el bot.
4. Copio tus alertas activas.
5. **Apago el bot de tu PC.** Telegram no deja que dos copias escuchen el mismo bot a la vez.
6. Dejo el servicio `morbex` prendido: si se cae, se reinicia solo en 15 segundos, y también arranca solo si el servidor se reinicia.

**Seguridad:** el servidor no abre ningún puerto aparte de SSH, porque el bot sale a buscar los mensajes, nadie entra. El bot sigue respondiendo **solo a tu chat**.

## Para actualizar después
Cada vez que suba código nuevo, entro y corro `bash deploy/actualizar.sh`: trae el código y reinicia el bot.
