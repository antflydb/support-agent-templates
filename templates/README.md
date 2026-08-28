# Integration paths

These adapters deliver the Doc Support outcome through different runtimes. The
[Next.js/Vercel reference](nextjs/README.md) is the Kickstart's golden path.

Maturity labels describe current evidence:

- **Stable:** automated and current live end-to-end release gates pass.
- **Beta:** works end to end, with incomplete production or compatibility proof.
- **Preview:** implementation or recipe exists, but live verification is incomplete.

Each harness directory must contain:

1. A customer-generic configuration with placeholders or environment variables.
2. A working Antfly Docs example.
3. A read-only tool allowlist.
4. A connection smoke test.
5. A grounded-answer evaluation command or walkthrough.
6. Deployment and secret-management guidance appropriate to the harness.
7. Troubleshooting for authentication, invalid queries, empty chunks, timeouts, connection closure, and instance restarts.

Harnesses consume the shared contract rather than maintaining independent copies of the behavior rules.

| Integration | Adapter | Maturity | Current evidence |
| --- | --- | --- | --- |
| Next.js / Vercel | [`nextjs/`](nextjs/) | Beta | Working companion reference; must be release-pinned and re-run through live v1 gates |
| Knowledge Support | [`knowledge-support/`](knowledge-support/) | Preview | Product direction and companion implementation; ingestion/admin work is not yet the v1 golden path |
| n8n | [`n8n/`](n8n/) | Beta | Recipe captured from a validated deployment; requires current launch smoke test |
| Microsoft Copilot | [`copilot/`](copilot/) | Beta | Published recipe previously reached 10/10; requires current launch smoke test |
| Claude Code | [`claude-code/`](claude-code/) | Preview | Configuration validated; live approval and test key required |
| Claude Agent SDK | [`claude-agent/`](claude-agent/) | Preview | Installed and syntax checked; live credentials required |
| OpenAI Agents SDK | [`openai-agents/`](openai-agents/) | Preview | Reference Python agent; live credentials required |
| Codex | [`codex/`](codex/) | Preview | Project MCP configuration and instructions reviewed; live test required |
| Google ADK / Agents | [`google-agents/`](google-agents/) | Preview | Reference Python agent; live runtime test required |
| Hermes | [`hermes/`](hermes/) | Preview | Configuration ready; Hermes runtime and live key required |
| Pi | [`pi/`](pi/) | Preview | Extension type checked; Pi runtime and live key required |
