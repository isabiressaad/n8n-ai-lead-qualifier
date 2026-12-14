# AI Lead Qualifier — n8n + local AI

An **n8n automation** that reads a list of inbound leads, lets an AI **score and prioritize** each one,
**drafts a personalized reply** in the lead's language, and delivers a ranked **Excel report** for the sales team.

Runs **100% locally and for free**: n8n in Docker + an open-source model with [Ollama](https://ollama.com).
Swap one setting to use OpenAI, Claude (via an OpenAI-compatible gateway) or any other provider.

![Workflow](docs/workflow.png)

## What it does

| Step | Node | Result |
|---|---|---|
| 1 | **Read leads file** | Loads `files/leads.csv` (name, email, company, message) |
| 2 | **Loop over leads** | Sends leads to the AI one at a time, so a local model is never overloaded |
| 3 | **AI: qualify lead + draft reply** | For each lead: score 0-100, priority (hot / warm / cold / spam), need, one-line summary, reply email. Retries 3 times on error |
| 4 | **Combine & rank leads** | Hot leads first, spam emptied of any reply; a lead the AI couldn't handle is kept and marked `review` |
| 5 | **Build Excel report** | `files/leads-qualified.xlsx`, ready to open in Excel or Google Sheets |

Result (`files/leads-qualified.xlsx`), produced with Qwen 2.5 7B running locally:

![Excel report](docs/excel-report.png)

Replies are written in the **same language as the lead** (English or French in the sample data),
and the AI is told never to invent prices or facts.

## Run it

Requirements: [Docker Desktop](https://www.docker.com/products/docker-desktop/) and [Ollama](https://ollama.com) with a model:

```
ollama pull qwen2.5:7b
```

Then, in this folder:

```
docker compose up -d
```

1. Open **http://localhost:5678** and create your local n8n owner account (stays on your PC).
2. **Workflows → ⋯ → Import from file** → choose `workflow-ai-lead-qualifier.json`.
3. Click **Execute workflow**. After a minute, open `files/leads-qualified.xlsx`.

To use your own leads, replace `files/leads.csv` (keep the header `name,email,company,message`).

## Configuration

Everything is in the **Config** node:

| Field | Default | Change it to… |
|---|---|---|
| `llm_base_url` | `http://host.docker.internal:11434/v1` (Ollama) | `https://api.openai.com/v1` for OpenAI |
| `model` | `qwen2.5:7b` | e.g. `gpt-4o-mini` |
| `api_key` | `ollama` | your API key (better: an n8n credential) |
| `input_file` / `output_file` | `/files/...` | another file in the shared folder |

## Production ideas

This demo is the core of a real client automation. Typical extensions:

- **Trigger**: website form (n8n Form Trigger / webhook), Gmail inbox, Typeform, or a schedule every morning
- **Storage**: Google Sheets, Airtable, HubSpot or Pipedrive instead of an Excel file
- **Actions**: create Gmail drafts for each reply, Slack/WhatsApp alert for hot leads, CRM deal creation
- **Enrichment**: fetch the lead's website and add a company summary before scoring

## Troubleshooting

- **AI node fails with "connection refused"**: Ollama must be running (`ollama list`). If it still fails,
  set the Windows environment variable `OLLAMA_HOST=0.0.0.0`, restart Ollama, and run again.
- **"Access to the file is not allowed"**: files must be inside the `files` folder (mounted as `/files`).
- **"The connection was aborted"**: the AI took longer than the timeout. Leads are already sent one at a time; on a slow PC use a smaller model or raise the timeout in the AI node's options.
- **Slow on a laptop**: a 7B model takes a few seconds per lead. `llama3.2` (3B) is faster but less accurate.

## Tech

n8n · Ollama (Qwen 2.5) · OpenAI-compatible API · JavaScript (Code node) · Docker
