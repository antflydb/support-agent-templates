# Antfly Kickstart standard

This standard defines how Antfly packages an opinionated, testable path to a
customer outcome. It applies to Doc Support, Multimodal Search, Memory,
Campaign Agent, and future Kickstarts.

## Product contract

Every Kickstart must answer five questions above the fold:

1. What customer outcome does it produce?
2. What can a customer run immediately?
3. What Antfly capabilities does it demonstrate?
4. What is the supported golden path?
5. How does a customer prove that it works?

A Kickstart is not a framework matrix, SDK, product documentation collection,
or isolated code sample. Those can be included, but they support the outcome.

## Required layers

| Layer | Required content |
| --- | --- |
| Outcome | Concise promise, intended audience, demo, and explicit non-goals |
| Reference application | One runnable golden path covering the complete outcome |
| Domain kit | Schemas, prompts or policies, sample data, and executable evaluations |
| Integration paths | Optional delivery adapters with honest maturity labels |
| Operations | Deployment, observability, security, troubleshooting, and rollback guidance |

## Required repository assets

- `README.md` with the outcome and shortest working path;
- `kickstart.json` conforming to `kickstart.schema.json`;
- a runnable reference or an explicitly versioned companion reference;
- a deterministic sample configuration;
- domain-specific evaluation cases;
- `npm test` or an equivalent single validation command;
- continuous integration using that command;
- a support matrix with `stable`, `beta`, `preview`, or `planned` maturity;
- a launch checklist, changelog, license, and security-reporting path.

## Maturity definitions

- **Stable:** current automated checks and live end-to-end smoke tests pass;
  documentation and rollback paths have been rehearsed.
- **Beta:** the implementation works end to end, but production operations or
  compatibility coverage remain incomplete.
- **Preview:** code or a recipe exists and passes structural checks; live
  verification is incomplete or stale.
- **Planned:** the intended interface is documented but is not launchable.

Repository-wide release status and per-adapter maturity are separate. A stable
Kickstart may contain preview adapters as long as its golden path is stable and
the distinction is prominent.

## Golden-path rule

Each Kickstart has exactly one golden path for its initial stable release. The
golden path must be possible to evaluate from a clean checkout and must not
require customers to assemble multiple undocumented repositories.

If the implementation lives in a companion repository, the manifest must say
so and pin a compatible release before the Kickstart is marked stable.

## Validation evidence

Validation must cover structure, behavior, live integration, and domain quality.
Passing structural validation alone cannot confer a Stable label.

## Applying the standard to MemoryAF

A Memory Kickstart would use persistent agent memory as its outcome, an API plus
dashboard as its reference application, and MCP/HTTP/agent adapters as delivery
paths. Its domain kit would define memory types, identity and visibility,
ephemeral lifecycle, deletion, recall quality, and isolation evaluations.

This packaging standard is intentionally shared; Doc Support retrieval rules
are not. Future Kickstarts reuse release discipline without inheriting an
unrelated domain contract.
