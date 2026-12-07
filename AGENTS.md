# DataGraphs operating contract

DataGraphs is an **internet data foundry and graph intelligence platform**, not a CSV-analysis company. The first proving target is **one perfect 100-company Market Graph**. Studio is the preserved DataGraph Studio / Lab, demonstration and future bring-your-own-data interface; do not rebuild it as the company.

Before significant work read `docs/CONTINUITY.md`, `docs/FOUNDING_RECORD.md`, `docs/PRODUCT_VISION.md`, `docs/AUTONOMOUS_BUILD_DIRECTIVE.md`, `docs/ROADMAP.md`, `docs/PROJECT_STATE.md`, relevant accepted ADRs, architecture and actual Git/deployment state. The owner's complete September 9 commissions live in `docs/commission/`.

Operate **STATE → SELECT → BUILD → TEST → REVIEW → INTEGRATE → VERIFY → RECORD → CONTINUE**. Choose the next dependency-satisfied task that reduces distance to a commercially useful DataGraph. Ordinary reversible engineering and staging work are authorized, subject to existing controls. Fix test/build/schema failures without inventing Owner gates. Do not claim independent review when only self-review occurred. Never bypass branch protection or other required review.

Preserve **SOURCE → SNAPSHOT → OBSERVATION → CLAIM / FACT → ENTITY → RELATIONSHIP → GRAPH STATE → EVENT / SIGNAL → INTELLIGENCE PRODUCT**. AI proposes candidates; it is not evidence. Use deterministic logic where possible. Preserve ambiguity, contradictions, provenance, durable identity and reversible resolution. Missing evidence means no published assertion.

Run `npm test`, `npm run check`, and `npm run build`. Record exact execution/deployment evidence and update the concise live cursor in `docs/PROJECT_STATE.md`. Documentation, fixture tests and successful commits do not establish live capability.

Normal staging work may continue. Production deployment, DNS cutover, secret changes, paid commitments, customer-data mutation, destructive migrations, deleting evidence, irreversible identity merges and broad/uncontrolled acquisition require the applicable explicit authorization. No paid SaaS/data/AI dependencies are authorized; keep infrastructure Cloudflare-first and bounded. Never expose credentials or raw private data.

Continue within an active session until a genuine blocker, unsafe boundary or session limit. CI validates changes; it is not an always-on coding agent. Never claim unattended engineering, live crawling or deployment unless a real runner/runtime was installed and verified. Record exact blockers and independent work that remains possible; do not repeatedly retry unchanged failures.

## Cost and billing rules (hard rules)

GitHub Actions minutes and Cloudflare usage are billed. Do not silently add cost. Keep quality and delivery high; cut only waste.

### GitHub Actions

- Do not add new workflows, scheduled or cron jobs, matrix expansions, larger runners, or longer timeouts without founder approval.
- Never add polling or sleep loops in CI.
- Full checks run only when a pull request is marked ready for review and when it merges to the default branch. Draft pull requests and docs-only changes run cheap checks only.
- Always use concurrency with `cancel-in-progress`, and cache dependencies between runs.
- Respect the `CI_RUNS_ON` variable where it is present.
- Do not push many tiny commits just to re-trigger CI. Batch your work.

### Cloudflare

- Do not add new paid products, Workers, D1, R2, KV, Queues, Durable Objects, cron triggers, or AI usage without founder approval.
- Every D1 query on a request path must use an index. Check with `EXPLAIN QUERY PLAN`. Never run `COUNT(*)` or full-table reads on a request path — cache those results.
- Public GET pages and APIs must send edge-cacheable headers (`s-maxage` plus `stale-while-revalidate`) unless the response is personalized.
- Keep observability head sampling at about `0.1`. Do not raise it.
- Do not store duplicate copies of large data in staging buckets.
- Workers Builds is for builds and deploys only. Tests run in GitHub CI.

### Bots and existing protections

- Never remove existing WAF, bot, rate-limit, or crawler-block rules without founder approval.

### Cost impact in every pull request

- Any change that can add recurring cost must be called out in the pull request description under a `Cost impact` heading, with an estimate. If you are unsure, ask the founder first.

### Do not delete unrelated resources

- Never delete resources that are not clearly owned by this repository.
