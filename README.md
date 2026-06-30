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

## Files

`docker-compose.yml` — single service, SQLite-backed n8n
`workflows/job-posting-evaluator.json` — the workflow itself
