# AI Scheduling Agent

Conversational AI agent that manages Google Calendar appointments through WhatsApp and Telegram, using natural language.

## What it does
- Understands requests via chat (WhatsApp/Telegram) and creates, checks, or cancels calendar events in real time
- Runs a ReAct-style reasoning loop with tool-calling (4 Google Calendar tools: create, check availability, list events, cancel)
- Keeps short-term conversation memory per session

## Stack
- **Orchestration:** n8n
- **LLM:** Llama 3.3 70B via Groq
- **WhatsApp bridge:** WAHA
- **Calendar:** Google Calendar API (OAuth2)
- **Infra:** Docker, ngrok (for Telegram webhook tunneling)

## Files
- `workflow.json` — exported n8n workflow (import into n8n to view/run)
- `docker-compose.yml` — container setup for n8n + WAHA

## Status
Live, actively used.