# AI Content Curator

![Workflow screenshot](n8n-ai-content-curator-workflow.png)

A no-API-key AI-powered content analysis workflow built for n8n. Accepts a URL, fetches the page, and classifies it into **Tutorial**, **News**, **Opinion**, or **Research** — with entity extraction, sentiment analysis, readability scoring, and topic tagging.

## Quick start

```bash
docker compose up -d
# open http://localhost:5678
```

Import the workflow from `workflows/ai-content-curator.json` or drop it into the `workflows/` folder before starting n8n.

Test it:

```bash
curl -X POST http://localhost:5678/webhook/ai-curate \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com"}'
```

## How it works

1. **Receive URL** — webhook at `/webhook/ai-curate` expecting `{"url": "..."}`
2. **Fetch Content** — HTTP request with 20s timeout and full response capture
3. **Clean Text** — strips scripts, nav, header, footer, aside; extracts title; caps at 10k chars
4. **AI Analyze** — keyword-signal-based classification; entity extraction (technologies, organizations); summary via sentence scoring; sentiment detection; readability estimation; topic tagging
5. **Route by Type** — single Code node that classifies content and adds category-specific formatting metadata, then responds directly as the webhook response

The workflow runs entirely with built-in n8n nodes — no API keys required.

## Sample output

```json
{
  "url": "https://example.com",
  "title": "Example Domain",
  "category": "tutorial",
  "contentType": "Tutorial",
  "difficulty": "beginner",
  "estimatedSteps": 3,
  "summary": "This domain is for use in documentation examples without needing permission.",
  "sentiment": "neutral",
  "readabilityScore": 83,
  "tags": ["artificial-intelligence"],
  "wordCount": 20
}
```

## Extending

Swap the **AI Analyze** Code node for an OpenAI or Anthropic LLM node to get genuine AI classification and summarization. The **Route by Type** node can also post to Slack, save to a database, or trigger downstream workflows.

## Files

`docker-compose.yml` — single service, SQLite-backed n8n
`workflows/ai-content-curator.json` — the AI content curator workflow
