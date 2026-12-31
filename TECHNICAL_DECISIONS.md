# Technical Decisions, Limitations and Remediation

This document records why the Compliance Agent PoC is built the way it is, where it falls short, and how to close each gap. It was compiled from the commit history, the project's working sessions (Oct 28 – Nov 6, 2026) and a read of the current code. Items marked **(verified)** were observed in a run or test. Items marked **(not verified)** are inferred from the code or were never exercised.

## 1. System summary

A Slack PDF upload triggers: OCR (Azure Document Intelligence) → LangGraph ReAct agent (Azure OpenAI + Azure AI Search policy RAG + liability calculator) → structured findings pass → quote locator → Blob persistence → Slack scorecard, plus Slack/Trello/Jira escalation and a signed human-review page. It runs as a single Azure Container App in `rg-west-deployments-kenji` (westus).

## 2. Timeline of significant changes

| Change | Why |
|---|---|
| Initial agent, Slack webhook, Jira tool | Core PoC |
| Dockerfile + Azure AI Search replacing FAISS + file-ID dedup | Deployable container; stateless startup; policy updates without redeploy |
| `.env` load changed from `exit(1)` to a warning (`ingestion.py`, `document_parser.py`) | v1 image crash-looped in the container because there is no `.env` file |
| Blob storage, locator and review viewer | Human-in-the-loop review that shows *where* a violation is |
| Architecture diagrams moved to GitHub Pages (`docs/index.html`) | GitHub renders `.html` as source, not a page |
| AI Search and Blob nodes recast as "cloud" in the diagram | They are managed Azure services, not our own database |
| Rollback strategies added to README | Immutable tags, revision/config/data/index rollback |
| Redis-backed idempotency (`dedup.py`) | The in-memory dict could not span replicas or restarts |
| Concurrency tests (thread, 20-process, 20-POST) | Prove the claim is atomic, including on the real Redis path |

## 3. Technical decisions

### 3.1 Hosting: Azure Container Apps, standard environment, managed identity
- **Decision:** Container Apps (not App Service), image in ACR, pulled with a user-assigned managed identity holding `AcrPull`. Secrets are Container Apps secrets surfaced as `secretref:` env vars.
- **Why:** The first attempt used an "express" environment, which does not support managed-identity ACR pulls. The alternative was enabling the ACR admin user, a shared long-lived password. That was rejected in favour of a standard environment (`compliance-env2`) plus identity-based pulls.
- **Trade-off:** The standard environment is slightly more setup and the identity/role grant had to be run by the user, because the agent's permission check blocked role assignments.

### 3.2 Policy retrieval: Azure AI Search instead of FAISS
- **Decision:** `ingestion.py` only connects to the index; `ingest_policies.py` loads `data/*.txt` into it, with content-hash chunk IDs so re-runs overwrite rather than duplicate.
- **Why:** FAISS was rebuilt in memory at every boot, tying policy changes to a redeploy and making replicas inconsistent. Azure AI Search is stateless at startup and updatable independently.
- **Trade-off:** One more billable service. The free tier is in use.

### 3.3 OCR with geometry kept server-side
- **Decision:** `document_parser.py` uses `prebuilt-read` and keeps page, character offset and polygon for each line. Only the text goes to the LLM.
- **Why:** Gives the locator ground-truth geometry without spending tokens or inviting the model to invent coordinates.

### 3.4 Quote-based locating, not LLM coordinates
- **Decision:** A second structured call (`extract_findings`) returns one finding per violation with a verbatim `quote`. `locator.py` normalises whitespace and case, tries an exact match, then falls back to `rapidfuzz.partial_ratio_alignment` at threshold 90. Misses become `located=False` ("location not found") rather than a guess.
- **Why:** Highlights are deterministic and auditable, and the system degrades honestly instead of showing a wrong highlight.
- **Evidence (verified):** `tests/test_locator.py` (5 tests) and a manual run on the sample MSA. Exact, second-line and one-character-off quotes were located. An invented quote was correctly marked unlocated.

### 3.5 Deterministic escalation in Python, not by the LLM
- **Decision:** The agent has only the policy retriever and the liability calculator. Slack/Trello/Jira escalation runs in `main.py` when the scorecard contains `action required` or `🚨`.
- **Why:** Tool calls with side effects should not depend on model discretion, and this guarantees the webhooks fire once per run.

### 3.6 Review links: stateless HMAC-SHA256 signed URLs
- **Decision:** `/reviews/{id}?exp=…&sig=…`, where the signature is HMAC-SHA256 over `"{id}.{exp}"` with `REVIEW_LINK_SECRET`, a 7-day expiry and a constant-time compare (`review.py:28-40`).
- **Why:** No user database or login for a PoC, and the link can be pasted into Slack/Trello/Jira.
- **Trade-off:** See limitation 4.4.

### 3.7 Storage: Azure Blob with a cached container client
- **Decision:** `storage.py` writes `{id}/contract.pdf` and `{id}/review.json`. `_container()` is wrapped in `@lru_cache(maxsize=1)` so the client, credential and `exists()` check run once per process. It uses a connection string for Azurite/local and managed identity (`Storage Blob Data Contributor`, scoped to the account) in Azure. The account `kenjifcomplianceblob` has public access disabled and TLS 1.2 minimum.
- **Side effect:** Env vars are read once, so tests that change storage config must call `storage._container.cache_clear()`.

### 3.8 Idempotency: Redis `SET NX EX` with fail-open fallback
- **Decision:** `dedup.py` claims `slack:file:<file_id>` with an atomic `SET NX EX 900` (`processing`), moves it to `done` for 24 h on success, and deletes it on failure. A crash frees the key after 15 minutes. If `REDIS_URL` is unset or Redis errors, it falls back to a per-process in-memory guard.
- **Why:** Slack retries on slow ACKs and one upload fires several events (`message`, `file_shared`, `app_mention`). Keying on the *file* ID collapses them all. The earlier in-memory dict with a 300 s TTL could not survive restarts or span replicas.
- **Why fail open:** Dropping a compliance review because the cache is down is worse than a possible duplicate.
- **Evidence (verified):** 20 threads against the in-memory path, 20 separate OS processes against a real Redis, and 20 parallel POSTs to `/slack/events` through the real FastAPI app. In each case there was exactly one winner, and 20 distinct files were all processed. The Redis URL for tests comes from `TEST_REDIS_URL`, then `REDIS_URL`, then `localhost:6379/15`, and the tests skip if Redis is unreachable.

### 3.9 Model deployment naming
- **Decision:** The deployment named `gpt-4o-deploy` actually serves **gpt-5.1**, because gpt-4o had no quota on the student subscription. The name was kept so no config changed.
- **Cost:** The name is misleading. gpt-5.1 tool calling in this agent was **not** verified end to end.

### 3.10 Resource recreation
The original Azure OpenAI and Document Intelligence endpoints no longer resolved in DNS (no Cognitive Services accounts existed in the subscription). New resources `kenjif3-openai-west` and `kenjif3-docintel-west` were created, and the `.env` plus the container app were repointed.

## 4. Limitations and how to address them

Ordered roughly by risk.

### 4.1 Security

| # | Limitation | Impact | Remediation |
|---|---|---|---|
| S1 | `/slack/events` does not verify Slack request signatures. `SLACK_SIGNING_SECRET` is configured but unused. | Anyone who finds the URL can forge events and trigger paid OCR/LLM runs and Trello/Jira tickets. | Verify `X-Slack-Signature` (HMAC-SHA256 over `v0:{timestamp}:{raw body}`) and reject timestamps older than 5 minutes. Read the raw body first, then parse it. Use `slack_sdk.signature.SignatureVerifier`. **Highest priority.** |
| S2 | Secrets in local `.env`. During a session a Jira API token, domain and email were printed into the transcript, and the Azure keys were suspected stale. | Credential exposure. | Revoke and re-issue the Jira token. Rotate the Azure keys. Prefer Key Vault references or managed identity (Search and OpenAI both support Entra auth) over keys. Never print `.env` values. |
| S3 | Redis uses an access key in a connection string. | Key rotation requires updating the secret and a new revision. | Use Microsoft Entra auth on Azure Managed Redis, or at minimum put the key in Key Vault. |
| S4 | Review links are bearer tokens scoped to a whole review (see 4.4). Review and PDF endpoints are public if the link leaks. | A leaked link allows viewing the contract and changing every decision for 7 days. | Add Entra ID or Slack OIDC sign-in in front of `/reviews/*`, shorten the TTL, and bind decisions to a verified identity. |
| S5 | Slack file download and `files.info` calls use the bot token over plain `requests` with no timeout. | Hung requests, no retry. | Add timeouts, retries and error handling. |

### 4.2 Reliability and data integrity

| # | Limitation | Remediation |
|---|---|---|
| R1 | Work runs in FastAPI `BackgroundTasks` inside the web process. A restart, deploy or scale-in loses the job, and the Redis `processing` key then blocks re-delivery for up to 15 minutes. | Put jobs on a queue (Azure Service Bus or Storage Queue) with a separate worker, or use Container Apps Jobs. Tune `DEDUP_PROCESSING_TTL` to the real p99 runtime in the meantime. |
| R2 | Escalation (Slack webhook, Trello, Jira) has no per-step idempotency. A crash after Trello but before Jira duplicates or loses tickets on retry. | Persist an `escalated` record per review (and per target) in Blob or Redis. Use idempotency keys or search-before-create on Jira/Trello. |
| R3 | The `done` key lasts 24 h, so re-uploading the same file after a policy change is ignored. | Key on the file hash plus the policy version, or add an explicit "re-run" command. |
| R4 | The sync `requests.get` to `files.info` runs inside the async `slack_events` handler before the ACK. That blocks the event loop and risks Slack's 3 s limit. (not verified under load) | Move `files.info` into the background task. Use `httpx.AsyncClient`, or `run_in_threadpool`. |
| R5 | Redis fail-open means that during an outage, dedup is per replica and duplicates are possible with more than one replica. | Keep `--max-replicas 1` until Redis is monitored. Add an alert on the "Redis unavailable" log line. Accept it or fail closed, depending on the cost of a duplicate. |
| R6 | Blob data has no versioning or soft delete. The README gives the command, but it is **not** applied. | Run the `az storage account blob-service-properties update …` command from the README. |
| R7 | `review.json` has no schema version, so an older image may not read newer files after a rollback. | Add `schema_version` to `Review` and a tolerant loader. |
| R8 | Concurrent reviewers do read-modify-write on the whole `review.json`, so the last write wins. | Use blob ETags (`if_match`) for optimistic concurrency, or store one blob per finding decision. |
| R9 | `ingest_policies.py` only upserts, so stale chunks from removed policies stay in the index. | Delete the removed chunk IDs, or rebuild the index. Version the index by name and switch the app over. |
| R10 | `sha1` is used for chunk IDs. | Not a security use, but switch to SHA-256 so a scanner does not flag it. |

### 4.3 AI quality

| # | Limitation | Remediation |
|---|---|---|
| A1 | Escalation is decided by string-matching the model's prose (`"action required"` or `🚨`). A wording change in the model silently disables escalation. The vendor name is parsed by splitting on `*Compliance Scorecard: `. | Make the agent return structured output (status enum, vendor, findings) and branch on that. The scorecard then becomes a rendering of the structured result. |
| A2 | Two independent LLM passes: the report, then `extract_findings`. The findings can disagree with the scorecard, and the full contract is sent twice, which costs tokens. | Have the agent emit findings directly, or pass the report plus only the relevant excerpts. Add a check that finding count and status match the scorecard. |
| A3 | gpt-5.1 tool calling, the full agent run, and `extract_findings` have not been run against real Azure with a real contract. Only OCR and the locator were exercised. | Build an eval set of labelled contracts, run it in CI (LangSmith is already wired), and track precision/recall of violations. |
| A4 | `temperature=0.0` with a reasoning model: the sampling setting was reported to work on this deployment. Determinism is still not guaranteed. | Record the model, prompt and index version in every `review.json` for auditability. |
| A5 | Retrieval takes only the top 3 chunks of 500 characters. With a single policy file (`security_policy.txt`), rules can be missed as the policy set grows. | Increase `k`, use hybrid (vector + keyword) search with the semantic ranker, and add a recall test per rule. |
| A6 | The liability calculator is a basic tool, and the model decides whether to call it. | Extract numeric terms with structured output and compute compliance in Python. |
| A7 | There is no handling of prompt injection from contract text, which is untrusted input. The agent has no side-effect tools, which limits the damage, but a contract could still say "ignore all policies". | Delimit the contract as data in the prompt, add an injection test case, and keep side effects in Python (already the case). |
| A8 | Very long contracts may exceed the context window, and there is no chunking strategy. | Map-reduce review by section, then merge findings. |

### 4.4 Human-in-the-loop review

| # | Limitation | Remediation |
|---|---|---|
| H1 | **Nothing in the pipeline waits on or enforces the review.** The decision is stored in Blob and never flows back to Jira/Trello/Slack. | Add a callback on decision: update or close the ticket, post to the Slack thread, and track an overall review state (pending → resolved). |
| H2 | The signature covers only `review_id` and `exp`. It does not include the action, the finding or the viewer. One link authorises view and decide on everything. There is no reviewer identity or audit trail. | Authenticate reviewers (S4), record `who/when/what` per decision, and keep an append-only audit log. |
| H3 | Rotating `REVIEW_LINK_SECRET` invalidates every issued link. | Support two active secrets (`kid` in the link) to allow rotation without breaking links, or re-issue links on demand. |
| H4 | The locator matches the **first** occurrence of a quote only, and a fuzzy score of 90 (`partial_ratio`) on a short quote can match the wrong clause. | Return all candidates for ambiguous quotes, require a minimum quote length for fuzzy matching, and surface the match score in the UI. |
| H5 | OCR `prebuilt-read` returns lines, not tables or layout. A violation inside a table cell can be unlocatable or mis-boxed. | Use `prebuilt-layout` and match against paragraphs and table cells. |
| H6 | The UI was checked through `TestClient`, curl and a manual local run (Azurite, throwaway secret). It was **not** tested on the deployed app with real blobs. A 403 can occur if the role assignment is still propagating. | Do one end-to-end test in Azure and add an automated smoke test that runs after deploy. |
| H7 | If building the review fails, escalation still goes out **without** a link (by design), and nothing re-attempts the build. | Queue a retry of the review build and post the link later. |

### 4.5 Infrastructure and operations

| # | Limitation | Remediation |
|---|---|---|
| I1 | **Document Intelligence is on free F0.** It analyses only the first **2 pages** per PDF and about 500 pages a month, so longer contracts are silently truncated. A violation on page 3 or later is never seen. | Move to S0 before any real use. Also fail loudly when `page_count` exceeds what was analysed. |
| I2 | Azure AI Search is on the free tier, with no SLA, small quotas and no replicas. | Move to Basic for anything beyond the demo. |
| I3 | The app is pinned to 1 replica (`min 1 / max 1`) and Redis is Basic C0, which is a single node with no SLA. | Raise replicas once S1/R1 are fixed. Use Standard-tier Redis or Azure Managed Redis (only `REDIS_URL` changes). |
| I4 | The `gpt-4o-deploy` name points at gpt-5.1. | Rename the deployment to match the model, and update the env var in the same release. |
| I5 | `az containerapp logs show` crashed in this CLI, so deployed logs were never read. Log Analytics workspaces exist but no alerts or dashboards. | Query the workspace with KQL. Add alerts on 5xx, "Redis unavailable", and extraction failures. |
| I6 | Diagram source: `docs/index.html` was edited by hand once, and the `.archify/` source is git-ignored, so the generated HTML and its source can drift. The PNG was regenerated by screenshot and omits the explanation cards. | Commit the Archify `candidate.json` source (for example under `architecture/src/`) and regenerate both outputs from it. |
| I7 | Test coverage is concentrated on dedup and the locator. There are no tests for `agent.py`, `review.py` (signing, expiry, tampering), `storage.py` or `build_review`. | Add unit tests for signature/expiry/tamper, a `storage` test against Azurite in CI, and a mocked end-to-end test of `process_slack_file_background`. |
| I8 | Several `print`s are used for logging, and the deployed log shape is unverified. | Use structured logging with the Slack `file_id` and `review_id` as correlation fields. |
| I9 | Local `git` currently fails with an Xcode licence prompt (`sudo xcodebuild -license`), which blocks any git use. | Accept the licence on the dev machine. |

## 5. Suggested order of work

1. **S1:** verify Slack signatures (small, closes the biggest hole).
2. **S2:** rotate and revoke the exposed credentials.
3. **I1 and I2:** move OCR to S0, or add a page-limit guard, so reviews cannot be silently partial.
4. **A1 and A2:** replace string-matching with structured output.
5. **R1 and R2:** queue-based processing and idempotent escalation.
6. **H1 and H2:** authenticated reviewers, an audit trail and ticket write-back.
7. **R6, R7 and R8:** blob versioning, a schema version and ETag concurrency.
8. **A3 and I7:** an eval set and broader tests, so the changes above can be made safely.
9. **I3:** scale out and use a higher Redis tier.

## 6. What has and has not been verified

**Verified:**
- Locator unit tests.
- The dedup unit tests (6), the 20-process race against real Redis and the 20-POST endpoint test.
- The review flow end to end on Azurite, with one real OCR call and hand-written findings (15 checks).
- The deployed app answers `/docs` with 200 and passes the Slack URL handshake.
- The image rollback tags `v1`–`v3` exist in ACR.


