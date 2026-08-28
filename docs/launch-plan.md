# Doc Support Kickstart launch plan

Target: September 15, 2026.

The launch goal is a credible v1 with one stable golden path, not equal maturity
across every adapter.

## Scope

### Required for v1

- Doc Support Kickstart naming and outcome-led onboarding;
- Next.js/Vercel golden path pinned to a compatible release;
- runnable Antfly Docs example and public demo;
- shared structural, security, retrieval, and benchmark validation in CI;
- live evaluation results for the golden path;
- stable support status only for adapters with current proof;
- release notes, support ownership, rollback steps, and a `v1.0.0` tag.

### Allowed as Preview

- Claude Code and Claude Agent SDK;
- OpenAI Agents SDK and Codex;
- Google ADK;
- Hermes and Pi;
- adapters whose configuration is validated but whose live test evidence is not current.

### Out of scope for v1

- feature parity across all harnesses;
- automatic migration between harnesses;
- a generic Kickstart generator;
- production claims for unverified extension or agent runtimes.

## Work plan

| Window | Deliverable | Exit criterion |
| --- | --- | --- |
| Aug 28–Sep 1 | Product contract and repository packaging | Outcome, golden path, maturity model, manifest, and owners are explicit |
| Sep 2–5 | Golden path and customer onboarding | Clean checkout reaches a working sample; customization and deployment are documented |
| Sep 6–9 | Automated and live evaluation | CI is green; golden-path retrieval, citations, refusal, failure, and latency gates pass |
| Sep 10–12 | Release rehearsal | A person outside the implementation team completes setup; security and rollback are reviewed |
| Sep 13–14 | Release candidate | Documentation is frozen; demo, release notes, version pins, and launch assets are ready |
| Sep 15 | v1 release | Tag and release are published; demo and support monitoring are active |

## Workstreams and owners

Assign a directly responsible individual before release:

| Workstream | Owner | Required evidence |
| --- | --- | --- |
| Product and positioning | TBD | Approved README, demo script, and scope |
| Golden-path engineering | TBD | Clean-checkout recording and deployed commit |
| Retrieval and answer quality | TBD | Versioned evaluation report |
| Security and credentials | TBD | Read-only key and tool-list review |
| Documentation and DX | TBD | Independent setup rehearsal |
| Release and operations | TBD | CI, tag, rollback, monitoring, and support rotation |

## Launch gates

- [ ] Repository is renamed or launch naming is approved.
- [ ] GitHub description, topics, homepage, and social preview are configured.
- [ ] Golden-path source and compatible release are unambiguous.
- [ ] `npm test` passes in CI from a clean checkout.
- [ ] Golden-path lint, typecheck, unit tests, and production build pass.
- [ ] Live smoke test passes with a dedicated, revocable read-only key.
- [ ] Portable and Antfly Docs evaluation cases meet recorded thresholds.
- [ ] Public citations resolve and private storage paths never appear.
- [ ] Unsupported, unrelated, write, and outage cases behave as specified.
- [ ] Cold and warm latency results are recorded from the deployment region.
- [ ] Stable/Beta/Preview labels match current evidence.
- [ ] No secret literals or privileged credentials are committed.
- [ ] Independent clean-room setup is completed.
- [ ] Demo, release notes, support contact, monitoring, and rollback are ready.
- [ ] `v1.0.0` is tagged from the exact deployed commit.

## Release decision

The release owner makes a go/no-go decision on September 14. Any failure in the
golden path, credential boundary, citations, CI, clean-room setup, or rollback
procedure is a no-go. A Preview adapter failure does not block launch when the
adapter is clearly labeled and omitted from stable claims.

## Post-launch extraction

After v1, create the reusable Kickstart starter from evidence gathered here.
Use MemoryAF as the second conformance case, then Multimodal Search and Campaign
Agent. Do not freeze a generic generator until at least two domain Kickstarts
have passed the standard independently.
