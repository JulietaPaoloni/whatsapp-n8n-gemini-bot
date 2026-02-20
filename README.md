# WhatsApp AI Assistant - n8n & Gemini 🤖

Este proyecto es un flujo de automatización desarrollado en **n8n** que integra la **API de WhatsApp Business Cloud** con el modelo de lenguaje **Google Gemini** para crear un asistente virtual inteligente y con memoria.

## 🚀 Características
- **IA Generativa:** Usa Google Gemini (1.5/2.5 Flash) para procesar consultas complejas.
- **Memoria de Corto Plazo:** Implementa un `Window Buffer Memory` para recordar hasta las últimas 20 interacciones por usuario.
- **Gestión de Webhooks:** Configuración manual de webhooks para recepción de mensajes en tiempo real.
- **Sanitización de Datos:** Lógica para normalización de prefijos telefónicos (Argentina +549).

## 🛠️ Tecnologías Usadas
- **n8n**: Orquestador de flujos de bajo código.
- **WhatsApp Cloud API**: Interfaz de mensajería oficial de Meta.
- **Google Gemini API**: Modelo de lenguaje para el cerebro del agente.
- **ngrok**: Túnel seguro para la exposición local del Webhook durante el desarrollo.

## 🔧 Configuración
1. Importar el archivo `workflow.json` en n8n.
2. Configurar las credenciales para **WhatsApp API** y **Google Gemini API**.
3. Establecer el `Verification Token` en el nodo Trigger y validarlo en el panel de Meta Developers.
