# Nightingale-alpha

**The agent-orchestration and knowledge estate.** This org holds the machinery
that runs agents and moves knowledge (platform **NG** -- Nightingale) and the
knowledge asset + operator cockpit that machinery serves (platform **BR** -- Brain).
It sits beside the **32sqd** consumer org (platform **LG** -- Leadgen) under
**EPK Ventures**. The boundary rule between the two platforms here: *would it
survive a machinery rebuild?* Survives = BR (the asset), does not = NG (the machinery).

Everything below runs on the Google Cloud project `nightingale-core-prod`.

## What repo does what

| Repo | Carries (systems) | Capability | Status |
| --- | --- | --- | --- |
| [`knowledge-substrate`](https://github.com/Nightingale-alpha/knowledge-substrate) | **front-door** (the single write/read gateway for all knowledge), **mcp-bridge** (how agents reach it), **enrichment functions** (summaries, embeddings, governed tags on every write) | NG/knowledge-machinery + NG/agent-gateway | live |
| [`brain-app`](https://github.com/Nightingale-alpha/brain-app) | **brain-app** -- the operator cockpit: read, comment, and process the knowledge asset | BR/operator-cockpit | building (ENG-72/73) |
| [`infra-core-night`](https://github.com/Nightingale-alpha/infra-core-night) | NG infrastructure-as-code: Terraform roots, App Hub applications, Application Design Center designs, IAP/load-balancer edge, doc-lake bucket, Knowledge Catalog | NG platform substrate | building (greenfield) |
| [`.github`](https://github.com/Nightingale-alpha/.github) | this org surface: profile, org-wide CI/policy (cross-org reusable CI is ENG-71, open) | EPK/org-governance | building |

One repo, one clear job. If a system is not in this table it does not live in
this org (leadgen systems live in `32sqd`; the account operating surface lives
in `32sqd/ed-account-config`).

## Where things run

Live Cloud Run services in `nightingale-core-prod` (us-central1), grouped by
what they do for you:

| Doing what | Service | Notes |
| --- | --- | --- |
| Operator cockpit | `brain-app` | https://brain.nightingalealpha.com (IAP-protected) |
| Knowledge gateway (sole canon writer) | `front-door` | every knowledge write and read goes through here |
| Agent access to knowledge | `brain-mcp-bridge` | MCP gateway; wraps the front-door + Linear reads |
| Enrichment on write | `enrich-doc`, `enrich-comment` | summaries, embeddings, governed-vocabulary tags |
| Cockpit worker (process-to-new-version) | `kms-processing-service` | rename to a `brain-*` name is a pending infra task |
| Superseded predecessor | `knowledge-app`, `kms-ingestion-service` | earlier surface; `brain-app` is the cockpit now |
| Leadgen-serving machinery | `landing-page-builder`, `landing-gateway`, `projection-worker`, `render-worker` | NG machinery serving LG (32sqd) capabilities |

Knowledge bodies live in the GCS bucket `nightingale-doc-lake`; metadata in
Firestore (`knowledge` + `identity-ledger`); governed vocabulary in Knowledge
Catalog (Dataplex). `infra-core-night` owns the Terraform and App Hub wiring
for all of it.

## How to read the estate

1. **Start at the cockpit:** https://brain.nightingalealpha.com -- Focus /
   Work / Knowledge / Agents planes over the knowledge asset.
2. **The macro read is the Capability Map** (platforms EPK / NG / BR / LG,
   23 capabilities, systems table). It is a governed artifact, not a repo file:
   artifact id `019f4b67-f444-7067-b21b-ddc19ca8ba5d` on the front-door
   (`GET /docs/<id>/body`). If reality contradicts it, flag it -- do not
   silently follow either.
3. **The doc rules** (what counts as a system doc, how docs are classified)
   are the System Documentation Standard: artifact id
   `019f4b28-748f-7f36-b5d6-a0b83cb31705` on the front-door.
4. **Per-repo truth:** each repo's `README.md` says what it is in capability
   terms; its `AGENTS.md` carries the operating rules. Implementation facts
   always live in the repo, never in this profile.
5. **Action state lives in Linear** (workspace `32squared`; ENG team for this
   estate). This profile never carries task status.

## Ground rules (org-wide)

- **One writer:** canon knowledge is written only by the front-door service
  identity. Apps and agents are clients.
- **Machinery vs asset:** NG code must be rebuildable without losing anything;
  BR content must survive any rebuild.
- **App Hub (live truth) -> Terraform (desired state) -> ADC (design)** for
  all infrastructure -- see `infra-core-night/AGENTS.md`.
- **ASCII in repo files**; PRs are held for the operator to merge.
