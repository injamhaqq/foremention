# Open-source discovery and recommendation engineering — candidate review

Date: 2026-12-28. Status: proposal for review; no new runtime dependency, integration, customer claim, or release is implied. This document is subordinate to CLAUDE.md, docs/integration-boundaries.md and the approved Recommendation Engineering core-loop design. Preserve the current public positioning, canonical identity, navigation, Recommendation Record, Change Specification, and private-beta posture.

## Objective

Make the existing buyer-question → evidence → decision → comparable verification loop easier to use and more valuable, while preparing a portable, evidence-backed discovery interface for future AI agents. Capture existing AI visibility / GEO / AEO demand without inventing search-volume data or guaranteeing ranking. Do not fork a competing application, duplicate existing ledgers, or introduce a second control plane.

## Candidate register

Licenses below are preliminary upstream statements, not approval to import. Verify exact release, transitive dependencies, notices, security advisories, data rights and runtime fit before adopting.

| Upstream | Reported license | Proposed use | Decision |
| --- | --- | --- | --- |
| [Canonry/agent-readiness](https://github.com/Canonry/agent-readiness) | MIT | Offline HTML readiness audit and versioned finding codes; evaluate free domain-audit wedge | P0 isolated pilot |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | MIT | Adversarial and extraction regression fixtures complementing existing eval harness | P0 development only, conditional |
| [GEO-optim/GEO](https://github.com/GEO-optim/GEO) | Apache-2.0 repository | Research methods and benchmark design | P0 reference; dataset rights separately |
| [Canonry/canonry](https://github.com/Canonry/canonry) | MIT | Competitive reference for agent-first evidence-to-action workflows | Reference only |
| [shadowresearch/auto-geo](https://github.com/shadowresearch/auto-geo) | MIT | Audit-to-change-to-retest workflow reference | Reference only |
| [AI2HU/gego](https://github.com/AI2HU/gego) | Verify | Brand alias, citation aggregation and scheduled-prompt patterns | Reference only |
| [limelit-co/open](https://github.com/limelit-co/open) | Verify | Auditable mention metrics and read-only MCP patterns | Reference only |
| [AR-BABER/geocheck](https://github.com/AR-BABER/geocheck) | Verify | Human-labelled extractor evaluations and deterministic metric definitions | Reference only |
| [pgvector/pgvector](https://github.com/pgvector/pgvector) | PostgreSQL license | Optional semantic question/source retrieval within existing Postgres | P1 conditional |
| [getzep/graphiti](https://github.com/getzep/graphiti) | Apache-2.0 | Bitemporal facts and provenance patterns for a derived brand model | P1 reference; separate service only if justified |
| [schemaorg/schemaorg](https://github.com/schemaorg/schemaorg) | Apache-2.0 repository | Standards-aligned vendor/product identity and structured-data validation | P1 reference |
| [modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) | MIT legacy / Apache-2.0 new contributions | Authenticated read-only customer evidence interface | P1 conditional |
| [browserbase/stagehand](https://github.com/browserbase/stagehand) | MIT | Authorized browser task tests for vendor discovery, separate from provider measurements | P2 separate runtime |
| [a2aproject/A2A](https://github.com/a2aproject/A2A) | Apache-2.0 | Agent interoperability contract | P2 research |
| [universal-commerce-protocol/ucp](https://github.com/universal-commerce-protocol/ucp) | Apache-2.0 | Future commerce compatibility; no payment or checkout implementation | P3 research |

## First vertical slice: domain → diagnostic → reviewed next action

1. Inspect existing public Score / Source Gap / design-partner surfaces, current route map, evaluation harness, Change Specification path, and all related tests. Reuse rather than create duplicate products.
2. Test a bounded offline website-readiness diagnostic against owned fixtures. Evaluate agent-readiness as a pinned dev-only dependency or implement minimal independent checks if dependency cost is not justified. Do not install in the Cloudflare runtime until compatibility and resource limits are proven.
3. Return only inspectable findings (robots directives, structured data validity, content extractability) with source URL, timestamp, rule/version, limitation and remediation. A technical audit is not a Recommendation Record and does not measure ranking, buyer demand, or likelihood of citation.
4. Present one prioritized controllable next step, using the existing evidence gate and Change Specification semantics. Keep public anonymous diagnostics separate from private workspace records and review state.
5. For a consented workspace, measure the existing approved question/provider baseline and later exact-comparable run. Do not attribute causation from temporal change.
6. Preserve current navigation and branding; follow founder visual approval process before material UI work. Use existing routes, contextual links and tools directory.

## Acceptance gates

- Offline fixtures cover valid structured data, malformed data, blocked crawlers, absent data, misleading claims and injected instructions; no provider charges or live customer data.
- For any URL retrieval, block private/loopback/link-local and metadata hosts, revalidate redirect and DNS targets, enforce robots policy, time/size/concurrency budgets and no credential forwarding. Prefer a separately isolated crawler if required by integration boundaries.
- All findings retain evidence and diagnostic version. Unavailable evidence stays unknown. No claim that llms.txt, schema, or another signal guarantees AI visibility.
- Existing eval gate remains authoritative. Promptfoo may add labelled regression cases, not replace it or send private records to a third-party grader by default.
- For vectors, prove retrieval usefulness against a deterministic baseline; RLS and tenant isolation apply to embeddings; semantic similarity never grants exact longitudinal comparison.
- For a future brand digital twin, derive versioned facts from canonical records and reviewed evidence. Record effective/observed time, ingestion time, provenance, contradiction and unknown states. Do not add a graph service until measurable need, economics and isolation are demonstrated.
- MCP pilot exposes only authorized read-only reviewed records and vendor evidence, with scopes, revocation, pagination, rate limits and cross-tenant negative tests. Treat external tool results as untrusted. No action or payment capability.
- Browser/agent tests use authorized sites, isolated credentials, explicit budgets, and never bypass access controls; separate agent accessibility from provider-returned citation measurements.
- Keep demo credential-free, billing fail-closed and production secrets server-only. No new runtime or public claims without review.
- Run pnpm test, pnpm lint, pnpm typecheck, pnpm build, existing evaluation gates and applicable exact-head release/QA gates before any production merge.

## Customer and distribution validation

Use current search terminology in approved public acquisition experiments: AI visibility checker, AI search optimization, generative engine optimization, answer engine optimization, AI brand mentions, AI citation tracking. These are candidate phrases, not verified volumes. Obtain geographically scoped dated keyword estimates from an authorized source before ranking them; separate traditional search estimates, observed provider answers, synthetic scenarios and actual first-party buyer behavior.

Measure time to first useful diagnostic, first reviewed Recommendation Record, decision/action ownership, second comparable cycle and verified commercial events. Suggested initial experiment: five design partners, observe workflow completion and interview for willingness to pay. Treat thresholds and timelines as hypotheses. Only expand to graph/MCP/agent commerce when retained use and customer demand justify it.

## Codex / Claude implementation handoff

Read CLAUDE.md, integration boundaries, canonical operating docs and the approved core-loop spec. Inspect current main and relevant open PRs for duplication and inconsistencies. Produce a gap report with file paths and exact commit. Implement only the first offline diagnostic slice in a separate reviewable branch after confirming existing capabilities. Pin dependencies, document license/provenance and benchmark baseline, keep lockfile changes explicit. Never import a whole competitor, add production secrets, modify live billing, rewrite the app, or deploy automatically. Return test results and unresolved gaps, not a percentage-complete claim.

Future direction: one retained evidence-to-change-to-verification workflow, then a versioned discovery knowledge layer, then authorized agent access. This is a hypothesis for durable infrastructure, not evidence of market leadership or a valuation.
