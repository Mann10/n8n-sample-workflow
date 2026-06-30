# n8n Job Posting Evaluator

![Workflow screenshot](n8n-workflow-screenshot.png)

Built this for the Forward Deployed Engineer role at n8n. It takes a job URL, fetches the page, cleans the HTML, and scores it against an AI engineering profile. No API keys needed.

## Quick start

```bash
docker compose up -d
# open http://localhost:5678
```

Import the workflow from `workflows/job-posting-evaluator.json` or it'll auto-load if you drop it in the workflows folder before starting n8n.

Test it:

```bash
curl -X POST http://localhost:5678/webhook/job-evaluate \
  -H "Content-Type: application/json" \
  -d '{"url": "https://jobs.example.com/some-role"}'
```

## How it works

**Receive URL** — webhook that accepts POST requests with a `url` field.

**Fetch Job Posting** — HTTP request with a User-Agent header and 15s timeout. Has a second output for errors (403, 404, timeouts all get caught).

**Extract Text Content** — strips script tags, nav, footer from the HTML so you're left with just the job description text. Capped at 8000 chars to stay within reasonable context limits.

**Score Against Profile** — checks the text against a list of keywords from my CV (Python, agent, LLM, Kubernetes, etc.) and blocks manager/junior/.NET roles. Returns a score from 1-5 and a verdict.

If anything fails, the error handler catches it and returns a readable message instead of a raw error.

## Extending

Swap the Score node for an OpenAI call to get proper AI-powered matching instead of just keyword counting. Or add a Slack node that only fires if the score is above 4.

---

## AI Content Curator

A second workflow (`workflows/ai-content-curator.json`) for medium-difficulty AI-powered content analysis.

### What it does

Accepts a URL via webhook, fetches the page, cleans the HTML, then runs it through a multi-stage analysis pipeline that classifies content into one of four categories — **Tutorial**, **News**, **Opinion**, or **Research** — and extracts entities, sentiment, readability scores, topic tags, and a summary.

### How it works

1. **Receive URL** — webhook at `/webhook/ai-curate` expecting `{"url": "..."}`
2. **Fetch Content** — HTTP request with 20s timeout and full response capture
3. **Clean Text** — strips scripts, nav, header, footer, aside; extracts title; caps at 10k chars
4. **AI Analyze** — keyword-signal-based classification; entity extraction (technologies, organizations); summary via sentence scoring; sentiment detection; readability estimation; topic tagging
5. **Route by Type** — Code node that classifies content (tutorial/news/opinion/research) and adds category-specific formatting metadata in a single pass. Returns the enriched JSON directly as the webhook response.

The workflow runs entirely with built-in nodes — no API keys required, no external services.

### Test it

```bash
curl -X POST http://localhost:5678/webhook/ai-curate \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/some-article"}'
```

### Extending

Swap the `AI Analyze` Code node for an OpenAI or Anthropic LLM node to get genuine AI classification and summarization. Each category formatter can also be extended to post to Slack, save to a database, or trigger downstream workflows.

## Files

`docker-compose.yml` — single service, SQLite-backed n8n
`workflows/job-posting-evaluator.json` — job evaluator workflow
`workflows/ai-content-curator.json` — AI content curator workflow
