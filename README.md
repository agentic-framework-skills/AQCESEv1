# AQCESEv1

**AUTONOMOUS QCOBJECTS & CLOUDFLARE EDGE SYNTHESIS ENGINE** — an agent-agnostic skill that
turns a single sentence (`WHAT <sentence>`) into a complete, production-ready
[QCObjects](https://github.com/QCObjects) 2.x (latest at generation time) web application deployed on
[Cloudflare Workers / Pages](https://developers.cloudflare.com), architected strictly for the
**Cloudflare Free Tier** ($0.00 / month), with **mandatory RFC 2119 normative language** from
[SPECv1](https://github.com/agentic-framework-skills/SPECv1).

The skill follows the same `WHAT` → `INIT` pattern, terminal codes, stage pipeline, and
constraint discipline as [AESEv2](https://github.com/agentic-framework-skills/AESEv2), and adds
the SPECv1 normative vocabulary as a non-negotiable output contract.

The skill is a self-contained system prompt in [`AQCESEv1/SKILL.md`](AQCESEv1/SKILL.md). It can be
loaded by any agent that supports system prompts — and ships first-class integration with the
[`skills`](https://github.com/vercel-labs/skills) CLI (`npx skills`).

---

## What it does

1. You describe an app with **`WHAT <sentence>`**. The skill validates the idea against
   QCObjects capabilities and Cloudflare Free Tier limits and — if something is ambiguous or
   risky — asks up to three clarifying questions.
2. You send **`INIT`**. Inputs are locked and the skill runs autonomously through its
   stage pipeline (`STAGE-100` → `STAGE-700`) to a terminal code:

| Terminal code | Meaning |
|---|---|
| `STAGE-999: SUCCESS_DELIVERY` | App fully specified, RFC 2119 compliant, optimized (≤ 10 ms CPU), Free-Tier compliant, pinned to exact resolved versions, delivered to GitHub, and deployed with a green CI run. |
| `BURNOUT-000: FREE_TIER_OVERFLOW` | The `WHAT` requires resources beyond the Free Tier or an unresolvable QCObjects/Cloudflare incompatibility remains after three Lean pivots. |

Burnout reason codes: `QUOTA`, `QCOBJECTS_EDGE_INCOMPATIBLE`, `CI_UNRECOVERABLE`.

Because the skill usually runs without a persistent disk, it writes the resulting codebase
**directly to a GitHub repository via the GitHub API**, then opens a CI run that deploys it to
Cloudflare Pages/Workers and watches the result back to you. A temporary working copy is allowed;
the remote repository remains the source of truth.

---

## Why QCObjects + Cloudflare

QCObjects is a full-stack, N-Tier JavaScript framework: components, controllers, views, services,
microservices, recursive routing, and a PWA shell. Cloudflare’s edge gives it free global delivery,
D1/KV/R2 storage, and Workers compute. The skill bridges the two:

| QCObjects concept | Cloudflare Free Tier realization |
|---|---|
| PWA shell + `public/` | Pages static hosting or Workers Static Assets |
| `Service` / `JSONService` | Same-origin `/api/*` requests |
| `BackendMicroservice` | Worker `fetch` adapter (verb dispatch, CORS, JSON body) |
| `config.json` routes | Shared route manifest consumed by the Worker router |
| `$ENV()` placeholders | Wrangler `vars` + secrets |
| `fs` file sinks / SQLite | D1 tables and R2 objects |
| Node SSR (`FileDispatcher`) | Build-time prerender or CSR — never runtime SSR on Workers |
| socket.io / WebSocket server | Workers `WebSocketPair` for per-connection push, SSE, or HTTP polling; stateful fan-out needs Durable Objects (excluded by policy) |

QCObjects has no native Cloudflare adapter at the resolved baseline, so the skill generates a
dependency-free edge adapter that preserves QCObjects route semantics without importing Node-only
modules. `config.json` remains the source of truth for local QCObjects development, and the edge
route manifest is kept in parity by CI.

---

## Architecture diagram

```text
 WHAT <QCObjects app sentence>
        │
        ▼  INIT: fetch product specs (SPEC-SNAPSHOT) + resolve @latest, pin exact
 ┌──────────────────────────────────────────────────────────────┐
 │ QCObjects PWA (components/controllers/services/templates)    │
 │        │  config.json routes  ──parity──▶  edge route table  │
 │ Worker adapter (fetch handler: verbs, CORS, JSON, env binds) │
 └──────────────────────────────────────────────────────────────┘
        │                │
   Pages (static)   Workers (dynamic /api/*)
        └────── CI deploy (green) ──────┘
        │
   STAGE-999: SUCCESS_DELIVERY   /   BURNOUT-000: FREE_TIER_OVERFLOW
```

---

## Requirements

- Any agent capable of loading a system prompt (or the `skills` CLI).
- A free [Cloudflare](https://dash.cloudflare.com/) account, with a
  **`CLOUDFLARE_API_TOKEN`** in your environment that can create/edit Workers & Pages projects
  and manage the declared D1/KV/R2 bindings. `CLOUDFLARE_ACCOUNT_ID` is needed for CI.
- Git transport over **SSH** plus an authenticated `gh` session with the `repo` and `workflow`
  scopes. API writes use HTTPS with the `gh` token; `git clone`/`git push` use SSH.
- Local/CI Node.js **>= 22** and npm **>= 10** for the QCObjects build chain
  (`npm ci --legacy-peer-deps`, or `npm install --legacy-peer-deps` when generating the lockfile).
- Outbound HTTPS access at `INIT` to `product-specs.readthedocs.io` (or the `QCObjects/product-specs`
  repository) for the live spec refresh. Without it the run proceeds from the embedded baseline and
  records `SPEC_SOURCE=UNVERIFIED`.

---

## Spec refresh at `INIT` (source of truth)

QCObjects product specs can change at any time, so the skill re-reads them at `INIT` instead of
trusting a frozen snapshot:

1. Fetches the published index, the canonical scaffold example, and the specs that govern the
   delivered file set (CLI, app structure, schemas/config, build scripts, license).
2. Records a `SPEC-SNAPSHOT` — final URLs, UTC timestamp, HTTP status, SHA-256 — in `STAGE-400`
   and `TRACEABILITY.md`.
3. Follows fetched specs over the embedded baseline and logs every delta as an ADR.
4. Treats specs 01–14 as current and spec 15 as the v3 roadmap; roadmap-only behavior is not
   implemented unless the request targets v3.
5. Keeps npm `@latest` authoritative for published version numbers — if the docs pin older
   versions, the latest gated set still wins and the discrepancy is recorded.
6. Marks `SPEC_SOURCE=UNVERIFIED` or `PARTIAL` if a source cannot be fetched; it never fabricates
   a snapshot.

---

## Version policy (latest first)

At `INIT`, the skill resolves `@latest` for `qcobjects`, `qcobjects-sdk`, `qcobjects-cli`,
`qcobjectsnewapp`, and `wrangler`, records the resolved versions and date, and runs `npm test` and
`npm run build` against that exact set. The delivered `package.json` and `package-lock.json`
contain exact pins — never `@latest`, `^`, or `~` for those packages.

If the latest release fails the gates, the skill falls back to the newest release that passes,
records the tested versions and an `ADR`, and never ships a red baseline. At the `v1.2.0` release
the verified set was `qcobjects@2.7.7`, `qcobjects-sdk@2.7.4`, `qcobjects-cli@2.7.19`,
`qcobjectsnewapp@2.5.26-ts`, and `wrangler@4.171.0` — evidence, not a pin.

The verified build contract is:

```bash
rm -rf build public
npm ci --legacy-peer-deps
npm test
npm run build
```

---

## Installation

### One-shot (no install)

```bash
npx skills use agentic-framework-skills/AQCESEv1
```

### Add to a project or agent

```bash
# Project-level
npx skills add agentic-framework-skills/AQCESEv1
# Global / across agents
npx skills add agentic-framework-skills/AQCESEv1 -g --all
```

### Or load directly

Drop the contents of [`AQCESEv1/SKILL.md`](AQCESEv1/SKILL.md) as the system prompt for your agent.

---

## Usage

```
WHAT <sentence>     # describe your app; optional clarifying questions may follow
INIT                # lock inputs and build autonomously through STAGE-100 → 700
```

Example:

```
WHAT a QCObjects PWA for a community garden that lists plots, lets members reserve a plot,
     and sends a confirmation email through a same-origin edge API
INIT
```

After `INIT`, the skill emits each stage in order (`STAGE-100`, `STAGE-200`, …, `STAGE-700`)
and terminates with either `STAGE-999: SUCCESS_DELIVERY` or
`BURNOUT-000: FREE_TIER_OVERFLOW`.

Optional post-delivery audit:

```
AUDIT [normative|edge|drift]
# Defaults to all three. Emits AUDIT-REPORT.md with PASS/FAIL, findings, and remediation.
```

---

## Stages produced after `INIT`

| Stage | Output |
|---|---|
| `STAGE-100` | Target persona, root human problem, value proposition, jobs-to-be-done, and user-facing `FR-###` statements. |
| `STAGE-200` | 5W2H matrix annotated with Free-Tier allocations, plus a normative ledger of RFC 2119 statements. |
| `STAGE-300` | Vision statement, mission statement, and product principles as normative requirements. |
| `STAGE-400` | QCObjects component/tree architecture, Cloudflare target, route map, D1/KV/R2 model, edge adapter, auth, SSR, PWA, security, and ADRs. |
| `STAGE-500` | Three edge hypotheses (CPU, D1 writes, bundle/PWA) with numeric thresholds, verification methods, and fallbacks. |
| `STAGE-600` | Execution stress simulation across three traffic scenarios — `PERSEVERE`, `PIVOT`, or `BURNOUT-000`. |
| `STAGE-700` | Full tree, exact deploy commands, and non-truncated key files (QCObjects app, Worker adapter, `wrangler.jsonc`, D1 migrations, PWA assets, CI workflow, `TRACEABILITY.md`); every remaining file is written via the GitHub API. |

---

## RFC 2119 normative output (mandatory)

Every stage MUST include a `## Normative Statements (RFC 2119)` block. Every requirement MUST use
a capitalized key word, a unique ID (`FR-###`, `NFR-###`, `EDGE-###`, `SEC-###`, `OPS-###`,
`ADR-###`), and a `Verification:` line. Lowercase `must`/`should`/`may` in requirement text is
prohibited.

Example:

> `FR-001`: The application MUST render its PWA shell from Cloudflare Workers Static Assets or
> Cloudflare Pages. `Verification:` `wrangler deploy --dry-run` includes `public/index.html`;
> the deployed URL returns HTTP 200.
>
> `NFR-001`: The edge Worker MUST complete each request within 10 ms of CPU time on the Workers
> Free plan. `Verification:` STAGE-500 CPU budget and STAGE-600 stress simulation.
>
> `EDGE-001`: The system SHOULD cache non-personalized GET responses for at least 60 seconds.
> `Verification:` response headers and a Cache API test.

---

## Free-Tier guardrails

The skill enforces these by design:

- **Workers**: ≤ 100,000 requests/day; ≤ 10 ms CPU/request; ≤ 128 MB memory;
  ≤ 50 subrequests/request.
- **Static assets**: ≤ 20,000 files; ≤ 25 MiB/file; Pages ≤ 500 builds/month.
- **D1**: ≤ 500 MB per database; ≤ 5 GB per account; ≤ 5M rows read/day; ≤ 100k rows written/day.
- **KV**: ≤ 100,000 reads/day; ≤ 1,000 writes/day; ≤ 1 GB; ≤ 25 MiB/value.
- **R2**: ≤ 10 GB-month; ≤ 1M Class A/month; ≤ 10M Class B/month; free egress.
- **Cron**: ≤ 5 triggers/account; ≤ 10 ms CPU and 15 min wall time/invocation; `waitUntil` ≤ 30 s
  for HTTP-triggered work.
- **Rate limiting**: 1 basic IP rule/zone with a 10-second counting period; managed WAF rules and
  advanced rate limiting are paid.
- **Excluded by baseline policy** (available on Free, not used here): Durable Objects (100k
  requests/day, 13k GB-s/day), Queues (10k operations/day), and stateful WebSocket fan-out that
  would require Durable Objects. Per-connection `WebSocketPair`, SSE, and polling are allowed.
- **Not Free / paid**: managed WAF rules, advanced rate limiting, paid AI inference, Image
  Resizing beyond free limits, and any binding that requires a paid plan.
- **Node built-ins forbidden** in Worker code: `fs`, `http2`, `net`, `tls`, `child_process`,
  `worker_threads`, and other Node-only modules.

If a feature in your `WHAT` needs paid infrastructure, the skill pivots to an edge/client-side
alternative during `STAGE-600`, or returns `BURNOUT-000: FREE_TIER_OVERFLOW`.

The skill also hardens the template before delivery:

- Replaces the permissive CSP with a strict policy served as an HTTP header. The baseline keeps
  `style-src 'unsafe-inline'` because QCObjects component templates embed `<style>` blocks; the
  exception is documented in an ADR and the engine extracts styles when it can.
- Removes every inline `on*=` handler and re-wires the behavior with `addEventListener`, so
  `script-src 'self'` does not break navigation.
- Removes template demo components and services that call third-party hosts (GitHub API, badge
  images, Unsplash) so `img-src 'self'` and `connect-src 'self'` hold during a headless page load.
- Disables shell-command/autodiscover switches, removes default credentials, and deletes other-host
  deployment artifacts.
- Rewrites package identity, lockfile root metadata, manifest, service-worker cache names, and page
  metadata; no `qcobjectsnewapp` or `newapp.qcobjects.dev` string survives.
- Replaces the template service worker with a hardened one: no third-party Workbox CDN, no precache
  of `_headers`/`_redirects`/sources/maps, and no caching of `/api/*`, non-GET, cross-origin, or
  authenticated requests.
- Defines caching in `_headers` and Worker responses (`HTML` and `sw.js` are `no-cache`), drops
  template lifecycle hooks such as `prepare`/`preversion`, and strips production source maps.

> Cloudflare quotas change. The skill re-verifies current official limits before `STAGE-500` and
> records the checked date; the table above is the baseline used when documentation is unreachable.

---

## Repository layout

```text
AQCESEv1/            # skill folder
  SKILL.md           # the system prompt (do not edit unless evolving the skill)
README.md            # this file (you are here)
LICENSE              # MIT
.gitignore           # repository ignore rules
```

> The generated apps and per-skill CI are written to a **new repository** for your `WHAT` at
> runtime via the GitHub API — they are not stored here.

### Contributing

Develop in a topic branch from the default branch: `git checkout -b feature/<topic> main` (or
`fix/<topic>`, `bugfix/<topic>`), then open a pull request into `main`. After review, merge and
tag on `main`:
`git tag -a vMAJOR.MINOR.PATCH -m "…" && git push origin vMAJOR.MINOR.PATCH`. Prefer plain
`git pull` — **no rebasing**.

---

## References

- QCObjects product specs: <https://product-specs.readthedocs.io/en/latest/>
- QCObjects scaffold example: <https://product-specs.readthedocs.io/en/latest/examples/npx-create-app/>
- Cloudflare Workers limits: <https://developers.cloudflare.com/workers/platform/limits/>
- Cloudflare D1 limits: <https://developers.cloudflare.com/d1/platform/limits/>
- Cloudflare KV limits: <https://developers.cloudflare.com/kv/platform/limits/>
- Cloudflare Pages limits: <https://developers.cloudflare.com/pages/platform/limits/>
- Cloudflare R2 pricing/free tier: <https://developers.cloudflare.com/r2/pricing/>
- SPECv1: <https://github.com/agentic-framework-skills/SPECv1>
- AESEv2: <https://github.com/agentic-framework-skills/AESEv2>

---

## Author

Developed by **Jean Machuca** — [GitHub @jeanmachuca](https://github.com/jeanmachuca) ·
[Sponsor on GitHub Sponsors](https://github.com/sponsors/jeanmachuca).

---

## License

The **AQCESEv1 skill itself is MIT-licensed**. Generated applications must preserve the actual
license of the resolved `qcobjectsnewapp` template. The current `qcobjectsnewapp@latest` is
**MIT**; older or explicitly pinned templates (for example `2.4.40-ts`) are **LGPL-3.0-or-later**.
The skill inspects the resolved template's `license` field and `LICENSE` file, preserves the
upstream notices, and records the result in the generated `README.md`.
