# Bot de pedidos por WhatsApp - Arepa Mega Quesuda

Bot hecho con n8n que atiende pedidos por WhatsApp (API oficial de Meta) usando Gemini.

- `render.yaml`: despliegue de n8n en Render (plan gratis) con base de datos Postgres en Neon.
- `bot-pedidos-arepas.workflow.json`: el flujo de n8n (sin credenciales).
- `.github/workflows/keepalive.yml`: ping cada 10 minutos para que Render no duerma el servicio.

Las llaves (Gemini, token de WhatsApp, base de datos) no están en este repositorio: se configuran en Render y en n8n.
