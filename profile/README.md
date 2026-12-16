# Lenz

Lenz checks the facts, figures, and citations in your work so you can sign off or publish with confidence.

Lenz is an accuracy verification API for documents and publishing pipelines. Send a draft, a public URL, or a file. The API returns structured JSON with findings, verdicts, and reasoning. Your code can use `result` to decide whether to publish, block publication, or send the draft to a reviewer.

[Developer overview](https://lenz.io/developers) · [API docs](https://lenz.io/api/v1/docs/) · [Integrations](https://lenz.io/integrations) · [lenz.io](https://lenz.io)

## API

Base URL `https://lenz.io/api/v1`

| Endpoint | What it does | Returns |
|---|---|---|
| `POST /review`<br>`POST /review/file` | Reviews a whole document, public URL, or uploaded file within `max_checks` | `findings[]` + `unchecked[]` |
| `POST /extract`<br>`POST /extract/file` | Extracts checkable statements from text, a public URL, or an uploaded file without checking them | `statements[]` |
| `POST /check` | Runs one verifier (`fact`, `citation`, `math`, or `logic`) on 1–20 structured items | `findings[]` |

Start with `/review` to check a draft in one call. To build your own pipeline, compose `/extract` and `/check`.

Each finding includes a `triage` value (`fix`, `review`, `ok`, or `not_checked`). Statements and citations beyond `max_checks` appear in `unchecked[]`.

## Five verifiers

- **`fact`** checks factual claims against primary and authoritative sources or your own reference documents.
- **`citation`** checks whether cited sources exist and support what the draft says.
- **`math`** checks arithmetic, percentages, rates, and table sums.
- **`visual`** compares embedded charts and figures with the surrounding text. It runs only on `.docx` and `.pdf` files uploaded to `/review/file`.
- **`logic`** checks whether statements are consistent with the rest of the document.

## Repositories

| Repository | What it contains |
|---|---|
| [lenz-io-python](https://github.com/lenzhq/lenz-io-python) | Python SDK · `pip install lenz-io` |
| [lenz-io-node](https://github.com/lenzhq/lenz-io-node) | TypeScript SDK for Node.js · `npm install lenz-io` |
| [lenz-mcp](https://github.com/lenzhq/lenz-mcp) | Setup instructions for the hosted Lenz MCP server (`https://lenz.io/mcp`) and the Claude Code plugin |
| [lenz-research](https://github.com/lenzhq/lenz-research) | Accuracy benchmarks and methodology |

## Integrations

For automated workflows, install the `n8n-nodes-lenz` community node or [connect Lenz on Zapier](https://zapier.com/apps/lenz/integrations).

Lenz also works in ChatGPT, Claude, Google Docs, and Chrome. For Word, upload a `.docx` to the [Workbench](https://lenz.io/workbench) and download an annotated copy.

[View all integrations](https://lenz.io/integrations)

## Evidence and accountability

Fact checks return the sources examined (`fact.sources`) and the reasoning behind the verdict (`rationale`). When available, `fact.url` links to the full report, where you can inspect the evidence and the reviewers’ reasoning.

Lenz is unaffiliated with any model vendor. We back qualifying fact checks with a [warranty](https://lenz.io/warranty).