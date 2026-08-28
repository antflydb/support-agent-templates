# Antfly Doc Support Kickstart

Build a grounded documentation support agent that customers can search, chat
with, customize, evaluate, and deploy.

This Kickstart combines a production-oriented reference application with a
portable retrieval and answer contract. Connect your documentation to Antfly,
choose an integration path, replace the example branding, run the validation
suite, and deploy.

> **Release status:** v1 launch candidate. The Next.js reference is the golden
> path. Integrations have explicit maturity labels in the
> [support matrix](templates/README.md); a listed integration is not necessarily
> live-verified.

## What you get

- grounded answers based on retrieved document chunks;
- public, friendly citations instead of private storage paths;
- adaptive semantic-first and hybrid retrieval;
- bounded fallbacks, retries, and failure behavior;
- read-only Antfly credentials and tool allowlists;
- a deployable Next.js support experience;
- portable evaluations and performance tests;
- integration paths for agent SDKs, coding agents, and workflow platforms.

## Golden path

Use the [Next.js/Vercel reference](templates/nextjs/README.md) when you want the
shortest path to a branded public or embedded documentation assistant.

1. Prepare a document-search table in Antfly Cloud.
2. Create an instance-scoped, read-only API key.
3. Configure and run the Next.js reference application.
4. Replace the example identity, documentation links, and escalation contact.
5. Run the shared validation and product-specific evaluations.
6. Deploy and complete the live launch gates.

Start with the [customer quickstart](docs/quickstart.md). Use the
[integration selection guide](docs/harness-comparison.md) only when the Next.js
golden path is not the right delivery surface.

## How it works

```text
Customer documentation
        |
        v
Antfly extraction, chunking, full-text and vector indexes
        |
        v
Read-only Antfly retrieval
        |
        v
Grounded answer, citations, feedback, and escalation
        |
        v
Next.js golden path or a supported integration adapter
```

The portable contract selects one semantic-first query for broad conceptual
questions or one hybrid BM25/vector query for exact technical questions. It
allows at most one focused sequential fallback when evidence is insufficient.

## Validate the Kickstart

```bash
npm install
npm test
```

`npm test` validates the manifest, shared contract, adapter structure, security
rules, links, and benchmark client behavior. Live retrieval and answer-quality
checks require a revocable test credential and are documented in
[validation and release gates](docs/validation.md).

## Integration paths

The Kickstart supports multiple delivery surfaces without changing its evidence
contract. See the [support matrix](templates/README.md) for Stable, Beta, and
Preview labels. Preview means the recipe is available; it does not mean the
integration has passed a current live smoke test.

## Repository map

| Path | Purpose |
| --- | --- |
| [`kickstart.json`](kickstart.json) | Machine-readable product, maturity, validation, and ownership contract |
| [`shared/`](shared) | Framework-neutral retrieval, safety, prompt, and evaluation assets |
| [`templates/`](templates) | Delivery-surface adapters and companion reference applications |
| [`docs/quickstart.md`](docs/quickstart.md) | Customer setup path |
| [`docs/validation.md`](docs/validation.md) | Automated and live release gates |
| [`docs/launch-plan.md`](docs/launch-plan.md) | September 15 execution plan and release checklist |
| [`docs/kickstart-standard.md`](docs/kickstart-standard.md) | Reusable standard for future Antfly Kickstarts |

## Kickstart, not framework starter

A Kickstart is an opinionated, testable path to a customer outcome. Framework
adapters are supporting material; they are not the product identity. Retrieval
quality should remain consistent whether Next.js, n8n, Copilot, Claude, OpenAI,
Gemini, or another runtime writes the final response.

Licensed under [Apache-2.0](LICENSE).
