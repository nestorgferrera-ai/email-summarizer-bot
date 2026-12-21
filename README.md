# 📧 Email Summarizer Bot

Resume automático de correos Ionos enviados por Telegram cada mañana a las 07:00.

## 🚀 Características

- ✅ Lee correos desde Ionos IMAP
- ✅ Resume con Claude API
- ✅ Envía por Telegram a las 07:00 (horario España)
- ✅ Busca correos desde las 07:00 del día anterior hasta las 07:00 del día actual
- ✅ Comando `/buscar` en Telegram para buscar correos por texto, remitente o asunto
- ✅ Comando `/sinleer` en el menú para ver los correos no leídos de un toque
- ✅ Botón 🤖 IA en cada resultado de `/buscar`: eliges acuse de recibo, respuesta positiva, negativa o desarrollada según tus comentarios
- ✅ Servidor MCP (`mcp-email-server.js`) para buscar correos directamente desde Claude
- ✅ Gratuito en Render.com

## 🔍 Búsqueda de correos por Telegram

El bot de email entiende el comando `/buscar` en lenguaje natural — usa la API de Claude para
interpretar la frase (remitente, asunto, cuántos resultados quieres) antes de buscar:

```
/buscar factura selava                          → busca "factura" y "selava" en todo el mensaje
/buscar de José Roca                            → busca correos de José Roca (remitente)
/buscar de José Roca, los últimos 5             → busca de José Roca, máximo 5 resultados
/buscar de Jerónimo que mencione a Carlos Roca  → combina remitente + contenido
/buscar de Mapfre del último mes                → limita la búsqueda a un rango de tiempo
/buscar correos sin leer de Jerónimo            → filtra solo correos no leídos (IMAP UNSEEN)
/buscar asunto presupuesto                      → busca por asunto
/buscar de:mapfre                               → también funciona con la sintaxis literal de:/asunto:
```

Rangos de tiempo admitidos: "hoy", "ayer", "última semana", "último mes", "últimos N días/meses",
"último año", etc. También se puede combinar "sin leer"/"no leídos" con cualquiera de los ejemplos
anteriores.

Devuelve hasta 15 resultados por defecto (asunto, remitente, fecha y una vista previa), más
recientes primero. Si Claude no está disponible (o falla la interpretación), el bot cae de vuelta
al modo literal con los prefijos `de:`/`asunto:`.

### 📩 `/sinleer` — correos no leídos de un toque

Como los correos sin leer son la consulta más habitual, tienen comando propio en el menú de
Telegram, sin tener que escribir la frase completa:

```
/sinleer               → últimos correos sin leer (IMAP UNSEEN)
/sinleer de mapfre     → sin leer, afinando por remitente
/sinleer presupuesto   → sin leer que mencionen "presupuesto"
```

Con texto detrás se interpreta igual que `/buscar` (remitente, asunto, rango de tiempo, número de
resultados), pero el filtro de no leídos se aplica siempre. Los resultados llegan con el mismo
botón 🤖 IA que los de `/buscar`.

Cada resultado de `/buscar` se envía como un mensaje individual con un botón **🤖 IA** debajo.
Al pulsarlo el bot no mueve el correo directamente: primero pregunta **qué tipo de contestación**
quieres, con cuatro opciones:

| Opción | Qué borrador redacta Claude |
|---|---|
| 📨 **Acuse de recibo** | Confirma la recepción, agradece e indica que se responderá en breve, sin comprometerse a nada (el comportamiento de siempre). |
| ✅ **Respuesta positiva** | Acepta o confirma lo que pide o propone el remitente, con los siguientes pasos que correspondan. |
| ❌ **Respuesta negativa** | Declina la petición o la propuesta de forma cortés y profesional. |
| ✍️ **Según mis comentarios** | El bot te pide que escribas en el chat qué quieres decir y Claude desarrolla ese contenido hasta convertirlo en un correo completo. Escribe `/cancelar` si te arrepientes. |

Elegida la opción, el correo se mueve por IMAP de la bandeja de entrada a la carpeta **IA**
(usando `MOVE` si el servidor lo soporta, o `COPY` + borrado si no) y se anota el tipo de
contestación elegido — así no hace falta entrar al cliente de correo para arrastrarlo manualmente.
El movimiento no genera el borrador automáticamente: usa `/ia` después para que Claude analice la
carpeta IA y redacte cada respuesta en el sentido que pediste. Los correos arrastrados a mano desde
el cliente de correo, sin tipo anotado, se contestan con el acuse de recibo por defecto.

La elección se guarda en `data/ia-intents.json` (ruta configurable con `IA_INTENTS_FILE`),
indexada por `Message-ID` porque el UID del correo cambia al moverlo de carpeta. Cada entrada se
borra en cuanto `/ia` crea su borrador.

## 🧺 Lavandería: puesto en `/diario` y control de turnos

`/diario` empieza preguntando el **puesto** con botones (UCA100 · Aux. noche, UCA400 · Refuerzo mañana,
URA300 · Refuerzo mañana, URA500 · Aux. mañana, LIMPIEZA · Aux. limpieza) y después el nombre, que se sigue escribiendo a mano
(hay bajas y cambios). El puesto se guarda en la **columna M** de la pestaña `Envío Diario`
(pon el encabezado `Puesto` en `M1`). `/nuevo`, `/recepcion` y `/resumen` no cambian.

El cuadro de qué puestos tocan cada día está en `lib/laundry-turnos.js`
(L-J-V: UCA100 y UCA400 · miércoles: los cinco puestos · sábado: UCA100 · domingo: UCA100 y LIMPIEZA).

| Control | Cuándo | Qué envía |
|---|---|---|
| Diario | todos los días a las 23:00 (Canarias) | puestos que han registrado y los que faltan |
| Semanal | lunes a las 09:00 (Canarias) | cuadro de la semana anterior con los turnos sin registrar resaltados en rojo (email) |

Los disparan dos tareas del Programador de tareas de Windows en el PC de la clínica
(`Lavanderia - Control diario` y `Lavanderia - Control semanal`) llamando a `POST /laundry-control/diario|semanal`.
Usan la hora local del PC, que debe estar encendido y con la sesión iniciada; para lanzarlas a mano: Programador de tareas → *Ejecutar*.
El registro queda en `%LOCALAPPDATA%\ControlLavanderia\registro.log`. El workflow `.github/workflows/laundry-control.yml`
está **desactivado** en GitHub desde el 10/12/2026 (llegaba con retraso); si se reactiva, los avisos llegarán duplicados. Variables de entorno en Render:
`LAUNDRY_CONTROL_CHAT_ID` (chat de Telegram que recibe el control; por defecto `TELEGRAM_CHAT_ID`),
`LAUNDRY_CONTROL_EMAIL_TO` (por defecto `RESUMEN_EMAIL_TO`) y `LAUNDRY_CONTROL_TOKEN`
(protege el endpoint: sin ella, acepta llamadas sin token; el PC guarda el mismo valor cifrado. Si se cambia, hay que volver a
ejecutar el instalador en el PC. Para reactivar el workflow, crear también el *secret* `LAUNDRY_CONTROL_TOKEN` en GitHub).

## 🤖 Servidor MCP — búsqueda de correo para Claude

`mcp-email-server.js` expone la búsqueda de correo como servidor [MCP](https://modelcontextprotocol.io)
para que Claude Desktop, Claude Code o cualquier cliente MCP puedan buscar correos directamente
como una herramienta más, usando las mismas credenciales IMAP de Ionos.

Herramientas expuestas:

- `search_emails({ query, days?, limit? })` — busca por texto libre, o con prefijo `de:`/`asunto:`.
- `list_recent_emails({ last?, days? })` — lista los correos más recientes.

### Configuración en Claude Desktop / Claude Code

Añade el servidor a tu configuración MCP (por ejemplo `claude_desktop_config.json` o vía `claude mcp add`):

```json
{
  "mcpServers": {
    "email-search": {
      "command": "node",
      "args": ["/ruta/absoluta/a/email-summarizer-bot/mcp-email-server.js"],
      "env": {
        "IONOS_EMAIL": "tu-correo@ionos.es",
        "IONOS_PASSWORD": "tu-password",
        "IONOS_IMAP_HOST": "imap.ionos.es",
        "IONOS_IMAP_PORT": "993"
      }
    }
  }
}
```

Con Claude Code también puedes registrarlo con:

```bash
claude mcp add email-search -- node /ruta/absoluta/a/email-summarizer-bot/mcp-email-server.js
```

(asegúrate de definir `IONOS_EMAIL` / `IONOS_PASSWORD` en el entorno donde se lanza Claude, o en un `.env`
junto al proyecto). Una vez conectado, puedes pedirle a Claude cosas como *"busca en mi correo la factura
de Selava de este mes"* y usará la herramienta `search_emails` automáticamente.

Para probarlo manualmente sin un cliente MCP:

```bash
npm run start:mcp
```

El servidor se comunica por stdio siguiendo el protocolo MCP; no tiene sentido ejecutarlo suelto en una
terminal interactiva, está pensado para que lo lance un cliente MCP.

## 📋 Requisitos previos

1. **Cuenta Render.com** (gratuita): https://render.com
2. **Clave Claude API**: https://console.anthropic.com/account/keys
3. **Telegram Bot Token** (ya tienes): `8717852588:AAFW6QgY8TNlpkwxhO7qqMWOm9xz2fnJEiY`
4. **Chat ID Telegram** (ya tienes): `1771192684`

## 🔧 Instalación Local (para testing)

```bash
# 1. Descargar los archivos
# Necesitas: email-bot-server.js, package.json, .env

# 2. Instalar dependencias
npm install

# 3. Configurar .env
# Edita el archivo .env y añade tu CLAUDE_API_KEY

# 4. Ejecutar
npm start

# 5. Testing: enviar resumen manualmente
curl -X POST http://localhost:3000/trigger
```

## 🌍 Despliegue en Render.com (RECOMENDADO)

### Paso 1: Crear repositorio GitHub

```bash
# Crear carpeta y repositorio
mkdir email-summarizer-bot
cd email-summarizer-bot
git init

# Copiar archivos
# - email-bot-server.js
# - package.json
# - .env (sin credenciales, solo variables)
# - Procfile
# - .gitignore
# - README.md (este archivo)

# Crear repositorio en GitHub
# Ir a https://github.com/new
# Nombre: email-summarizer-bot
# Descripción: Resume correos Ionos y envía por Telegram

# Subir código
git add .
git commit -m "Initial commit: Email summarizer bot"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/email-summarizer-bot.git
git push -u origin main
```

### Paso 2: Conectar Render.com

1. Ir a https://render.com/dashboard
2. Click en **New +** → **Web Service**
3. Seleccionar **Connect a repository**
4. Buscar y conectar: `email-summarizer-bot`
5. Configurar el servicio:
   - **Name**: `email-summarizer-bot`
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: `Free` (Starter)

### Paso 3: Configurar Variables de Entorno

En el dashboard de Render, ir a **Environment** y añadir:

```
CLAUDE_API_KEY = sk-ant-... (tu clave Claude)
```

### Paso 4: Deploy

Render automáticamente deployará cuando hagas push a main.

```bash
git push origin main
```

Esperar ~2 minutos a que se complete el deploy.

## ✅ Verificar que funciona

### Check 1: Health Check
```bash
curl https://email-summarizer-bot.onrender.com/
```

Respuesta esperada:
```json
{
  "status": "online",
  "service": "Email Summarizer Bot",
  "scheduled": "07:00 diariamente"
}
```

### Check 2: Estado detallado
```bash
curl https://email-summarizer-bot.onrender.com/status
```

### Check 3: Trigger manual (testing)
```bash
curl -X POST https://email-summarizer-bot.onrender.com/trigger
```

Deberías recibir un mensaje en Telegram en ~10 segundos.

## 🔧 Solucionar problemas

### "Error: CLAUDE_API_KEY no está configurada"
- Ve a Render dashboard → Settings → Environment
- Verifica que CLAUDE_API_KEY esté bien configurada
- Redeploy: en el dashboard, **Manual Deploy** → **Clear build cache and deploy**

### "No se conecta a Ionos IMAP"
- Verifica que usuario/contraseña sean correctos
- Comprueba que Ionos no tenga bloqueada la conexión IMAP
- Intenta manualmente: `telnet imap.ionos.com 993`

### "No envía a Telegram"
- Verifica el token y chat_id
- Prueba el token: `curl https://api.telegram.org/botTOKEN/getMe`

### El bot no se ejecuta a las 07:00
- Render usa UTC por defecto
- El código ajusta a horario España (CET/CEST)
- Los logs aparecen en el dashboard de Render
- En el tab **Logs** puedes ver si se ejecutó

## 📝 Logs y Monitoreo

Los logs aparecen en tiempo real en Render dashboard:
- **Info**: conexiones exitosas, correos procesados
- **Errores**: problemas con IMAP, Claude API, Telegram

Cada ejecución registra:
```
🚀 Iniciando resumen diario...
✅ Conectado a Ionos IMAP
📧 Se encontraron X correos
✅ Resumen generado por Claude
✅ Mensaje enviado por Telegram
```

## 🛠️ Personalizaciones

### Cambiar hora de ejecución

En `email-bot-server.js`, línea ~30:
```javascript
summary_hour: 7,      // cambiar a tu preferencia (0-23)
summary_minute: 0,    // minuto exacto
range_hour: 7         // la hora del rango (desde esta hora del día anterior)
```

Para las 08:00:
```javascript
summary_hour: 8,
summary_minute: 0,
range_hour: 8         // buscaría desde las 08:00 del día anterior
```

### Cambiar rango de correos

El rango automático es desde las 07:00 del día anterior hasta las 07:00 del día actual.

Para modificarlo, edita en `fetchEmailsFromToday()`:
```javascript
const rangeStart = new Date(now.getFullYear(), now.getMonth(), now.getDate() - 1, 7, 0, 0);
const rangeEnd = new Date(now.getFullYear(), now.getMonth(), now.getDate(), 7, 0, 0);
// Cambiar el 7 a la hora que prefieras
```

### Ajustar prompt de Claude

En `summarizeEmailsWithClaude()`, ajusta el contenido del `prompt` según tus necesidades.

## 💡 Tips

1. **Free tier de Render**: El servidor se "duerme" después de 15 minutos sin uso. A las 07:00 se despierta automáticamente.
   El workflow `.github/workflows/health-check.yml` llama a `/health` cada 10 minutos: lo mantiene despierto y comprueba
   con Telegram que los webhooks de los dos bots apuntan a Render (si alguien los ha cambiado, los vuelve a registrar y
   lo anota en los logs con la URL que había). Para ver el estado a mano: https://email-summarizer-bot.onrender.com/health
4. **Bot de lavandería por polling**: Render (Cloudflare) respondía `429 Too Many Requests` a las peticiones de Telegram,
   así que el bot de lavandería ya no usa webhook: el servidor pregunta a Telegram por los mensajes nuevos (`getUpdates`).
   Telegram guarda los mensajes hasta 24 h. El servidor se llama a sí mismo cada 10 min para no dormirse (`KEEP_ALIVE=0`
   lo desactiva; ojo con las 750 h gratuitas al mes de Render si hay más servicios). `LAUNDRY_MODE=webhook` vuelve al modo
   anterior. En `/health`, `webhooks.lavanderia.polling.alive` indica si el polling está funcionando.
2. **Historial**: Los logs se guardan en Render, accesibles desde el dashboard.
3. **Upgrades**: Si necesitas mayor disponibilidad, Render ofrece planes de pago desde $7/mes.

## 📞 Soporte

Si algo no funciona:

1. Revisa los **Logs** en Render dashboard
2. Verifica las credenciales en el archivo `.env`
3. Ejecuta `/trigger` manualmente para testear
4. Comprueba conectividad IMAP a Ionos

---

**Hecho para Clínica Bandama | Nestor Garcia**
