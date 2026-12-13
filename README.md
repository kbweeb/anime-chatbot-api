# Anime Chatbot API

A small chat API for anime questions and recommendations, built twice: once as an **ASP.NET Core minimal API in C#**, and once as a **Vercel serverless function in JavaScript**. Both call any OpenAI-compatible LLM endpoint. Groq is the default.

🌐 **Live:** https://anime-chatbot-api.vercel.app

## Endpoint

```http
POST /chat
Content-Type: application/json

{ "message": "Recommend something like Attack on Titan" }
```
returns `{ "reply": "..." }`. Without an API key, it returns a mock reply so the frontend still works.

## Configuration

| Variable | Default |
|---|---|
| `AI_API_KEY` (or `OPENAI_API_KEY`) | none (mock mode) |
| `AI_BASE_URL` | `https://api.groq.com/openai/v1` |
| `AI_MODEL` | a Llama 3 model |

## Layout

```
Program.cs   ASP.NET Core minimal API, with CORS enabled
api/chat.js  the same endpoint as a Vercel serverless function
web/         a simple chat UI (HTML, CSS, TypeScript)
vercel.json  rewrites /chat to /api/chat
```

## Run locally

```bash
dotnet run          # C# version, needs the .NET SDK
# or
vercel dev          # serverless version and web UI
```
