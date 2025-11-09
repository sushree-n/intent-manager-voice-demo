# Intent Manager (Voice + Chat) – FastAPI

An API service that runs an **Intent Manager** for software development scoping:
- Conversationally gathers requirements from a user (text or voice).
- Iteratively builds a **structured requirements JSON**.
- Generates a **Requirements Document (Markdown)**.
- Speaks responses using **ElevenLabs TTS** with a built-in default voice.

## Stack
- **FastAPI** (Python) for the API.
- **OpenAI** (GPT) by default; simple adapter allows Gemini via REST.
- **Whisper** (OpenAI) for STT from uploaded audio (you can swap to ElevenLabs STT later).
- **ElevenLabs** Text-to-Speech (TTS) for voice replies.

## Endpoints
- `POST /session/start` — Start/reset a session; optionally seed known context.
- `POST /chat/text` — Send a text message, receive agent reply and the evolving `requirements_state`.
- `POST /chat/voice` — Upload audio (`multipart/form-data` file=`audio`), receive transcript, reply text, and TTS audio using the default voice.
- `POST /doc/finalize` — Returns a Markdown requirements document (and the JSON state).

## Quickstart

1) Create `.env` from sample and fill in keys:
```bash
cp .env.example .env
```

2) Create and activate a virtualenv, then install:
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

3) Run the server:
```bash
uvicorn app.main:app --reload --port 8080
```

4) Try it (text chat):
```bash
curl -X POST http://localhost:8080/session/start -H "Content-Type: application/json" -d '{"session_id":"demo"}'
curl -X POST http://localhost:8080/chat/text -H "Content-Type: application/json" -d '{
  "session_id":"demo",
  "message":"I want a web app to manage my gym memberships. Budget around $2k."
}'
```

5) Voice chat (send audio file: wav/m4a/mp3):
```bash
curl -X POST "http://localhost:8080/chat/voice?session_id=demo" -F "audio=@/path/to/your.wav"
```

## Notes
- The **requirements JSON schema** is in `app/schemas.py` and incrementally filled by the agent.
- You can plug **LangGraph** by replacing the simple planner in `agents/intent_manager.py` with a graph.
- The TTS uses **ElevenLabs /v1/text-to-speech/{voice_id}** with a default project voice; streaming mode can be added if you prefer realtime.
- For Gemini, implement `GeminiClient` in `services/llm_adapter.py` and set `LLM_PROVIDER=gemini` in `.env`.

---

MIT License


## Using OpenRouter (LLM)
Set in `.env`:
```
LLM_PROVIDER=openrouter
OPENROUTER_API_KEY=your-openrouter-key
OPENROUTER_MODEL=openai/gpt-4o-mini  # or anthropic/claude-3.5-sonnet, etc.
OPENROUTER_REFERER=http://localhost:8080   # optional but recommended
OPENROUTER_TITLE=Intent Manager (Dev)
```
The adapter posts to `https://openrouter.ai/api/v1/chat/completions` with standard Chat Completions schema.
