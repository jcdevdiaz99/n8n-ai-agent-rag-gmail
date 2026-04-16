# n8n AI Agent — RAG + Gmail + Memory

Agente de soporte conversacional construido en **n8n**, diseñado para responder mensajes entrantes de Facebook Messenger a través de ManyChat. Utiliza un modelo de lenguaje (GPT-4.1-mini), memoria de conversación, recuperación de información (RAG) con Pinecone, y escala automáticamente a un agente humano vía Gmail cuando detecta frustración del usuario.

---

## Arquitectura del flujo

```
Webhook (ManyChat)
    └─► Edit Fields
            └─► AI Agent (LangChain)
                    ├─ [LLM]   OpenAI GPT-4.1-mini
                    ├─ [Memory] Simple Memory (ventana de 20 mensajes)
                    ├─ [Tool]   RAG Memory → Pinecone Assistant
                    └─ [Tool]   Send a message in Gmail (escalamiento humano)
                            └─► HTTP Request → ManyChat API (envía respuesta al usuario)
```

---

## Funcionalidades

- **RAG con Pinecone** — antes de responder, el agente consulta una base de conocimiento vectorial; solo responde con información validada (score ≥ 0.82).
- **Memoria de conversación** — mantiene un historial de hasta 20 intercambios por usuario, identificado por su ID de ManyChat.
- **Detección de frustración** — evalúa un `frustration_score` (0–1) en cada mensaje. Si supera 0.65, escala automáticamente.
- **Escalamiento humano vía Gmail** — cuando se activa la escalación, envía un correo interno al equipo de soporte con el ID del usuario y contexto del caso.
- **Sin alucinaciones** — el agente tiene guardrails estrictos: solo responde con información del RAG; si no hay datos suficientes, escala en lugar de inventar.
- **Integración ManyChat** — envía las respuestas directamente al inbox de Messenger del usuario mediante la API de ManyChat.

---

## Stack

| Componente | Tecnología |
|---|---|
| Orquestación | n8n (LangChain nodes) |
| LLM | OpenAI GPT-4.1-mini |
| Memoria | n8n Memory Buffer Window |
| Base de conocimiento (RAG) | Pinecone Assistant |
| Canal de mensajería | Facebook Messenger via ManyChat |
| Escalamiento | Gmail Tool |
| Trigger | Webhook HTTP POST |

---

## Configuración

1. **Importa** el archivo `workflow.json` en tu instancia de n8n.
2. **Reemplaza** las siguientes variables con tus propios valores:

| Variable | Dónde |
|---|---|
| `YOUR_MANYCHAT_API_TOKEN` | Nodo `HTTP Request — ManyChat Response` → Authorization header |
| `YOUR_PINECONE_API_KEY` | Nodo `RAG Memory` → Api-Key header |
| `YOUR_ASSISTANT_NAME` | URL del nodo `RAG Memory` |
| `YOUR_SUPPORT_EMAIL@example.com` | Nodo `Send a message in Gmail` → sendTo |
| `YOUR_WEBHOOK_PATH` | Nodo `Webhook` → path |

3. **Conecta** tus credenciales de OpenAI y Gmail en n8n.
4. **Activa** el workflow y apunta el webhook de ManyChat a la URL generada.

---

## Cómo funciona el escalamiento

El agente evalúa señales de frustración en cada mensaje:

- Negaciones fuertes: *"no sirve"*, *"nada funciona"*, *"otra vez"*
- Repetición del mismo problema
- Expresiones de agotamiento: *"llevo días"*, *"nadie me ayuda"*
- `failed_attempts ≥ 2` con `rag_top_score < 0.82`

Cuando `frustration_score ≥ 0.65` (o se combinan 2+ señales), el agente envía un correo interno al equipo y responde al usuario con el mensaje institucional de transferencia, **sin revelar el motivo del escalamiento**.

---

## Estructura del payload esperado (Webhook)

```json
{
  "input_usuario": "Hola, no puedo acceder a mi cuenta",
  "id_contacto": "MANYCHAT_SUBSCRIBER_ID"
}
```

---

## Notas

- El workflow fue construido y probado en producción en **n8n Cloud**.
- El system prompt del agente está en español (México) y diseñado para soporte institucional, pero puede adaptarse a cualquier programa o idioma.
- No se incluyen credenciales reales en este repositorio.
