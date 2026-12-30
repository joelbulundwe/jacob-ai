# Jacob AI

Jacob is an IT chatbot. He answers general IT questions, and when someone asks about my homelab he answers from runbooks I keep for it.

- **Try it:** https://joelbulundwe.tech/ai/jacobAI/
- **Write-up:** https://joelbulundwe.tech/ai/how-i-built-jacob/
- **Chat page code:** https://github.com/joelbulundwe/personal-websites/tree/main/tech/ai/jacobAI

This repository shows the code behind the API. The real runbooks, keys, resource names and deployment settings are kept private.

## How a question gets answered

1. The chat page sends the question and the recent conversation to the API.
2. The API checks the message and applies the per-visitor limits.
3. Azure AI Search finds the runbooks that best match the question.
4. Private IP addresses are removed from the runbook text.
5. Gemini writes the reply, and the API returns it with the runbooks it used.

This is retrieval-augmented generation (RAG). The model is not trained on my notes. It gets the relevant ones with each question.

## Files

| File | What it does |
|---|---|
| `function_app.py` | The API: validation, limits, search, prompt and reply |
| `host.json` | Azure Functions settings |
| `requirements.txt` | Python packages |
| `local.settings.example.json` | The settings the app needs, with placeholder values |
| `example-runbook.md` | A made-up runbook that shows the format |

## Request and reply

`POST /api/ask`

```json
{ "question": "What is a VLAN?", "history": [] }
```

```json
{ "answer": "...", "sources": ["example-runbook.md"] }
```

## Privacy and safety

- Runbooks are cleaned before they are indexed, so real addresses and hostnames never reach the model.
- Keys come from environment variables. None are in the code.
- Detailed errors go to private logs. Visitors only see a short message.
- Each visitor has a per-minute and a daily message limit.

## What I learned

- An empty search result can be a permissions problem, not a search problem.
- A prompt is not a security control. If a model must not reveal something, don't give it to the model.
- Context that is cut too short makes a model guess. Jacob got my VLANs wrong until he received the full runbook.
