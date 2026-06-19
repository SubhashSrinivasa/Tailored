# Autonomous Job-Application Agent — Technical Specification

**Audience:** a coding agent building this system phase by phase.
**Owner:** a CS undergraduate targeting ML / MLE internships (CV-leaning), open to ML-adjacent SWE.
**Build rule:** complete and validate each phase before starting the next. Every phase must leave the system in a working, runnable state.

---

## 0. Design principles (apply to every phase)

1. **Never mutate canonical inputs.** The user's real resume, work experiences, projects, and links are read-only source-of-truth. All tailoring happens in per-job *edit buffers* that are copies. The canonical files are never written to by the agent.
2. **Human-in-the-loop is the default; autonomy is a dial.** The system is always able to stop and hand control to the user without losing or corrupting state. Auto-submission is a capability that is *off* until explicitly enabled, and is *never* allowed for certain job classes (favorites, essays, LinkedIn — see §4).
3. **Tier models by stage, not by task.** Cheap models do token-heavy parsing; a frontier model does high-stakes judgment. Models are config, never hardcoded.
4. **Observable learning, not drift.** Behavior changes only through a versioned, human-approved rule store with provenance, plus a retrievable example bank. Metrics are logged so improvement is visible. Random per-observation behavior change is forbidden.
5. **Everything is resumable.** State is persisted after every meaningful step. A crash, a token-budget stop, or a user pause must be recoverable without redoing completed work or re-understanding a page from scratch.
6. **Extensible by construction.** New job sources, new ATS templates, new model providers, and new pipeline steps must be addable without touching unrelated code. Use clean interfaces (provider adapter, source adapter, ATS-template adapter).
7. **Truthful relevance, calibrated by confidence.** Tailoring maximizes accurate relevance. Exaggeration is bounded by the user's per-skill confidence and learnability scores (§5.4). The goal is to win the screen *and* survive the interview.

---

## 1. Phase map

| Phase | Name | What it does | Auto-submit? | Browser? | Token cost |
|---|---|---|---|---|---|
| **1** | Tailoring core | User runs it (or gives a link+name); it fetches the JD, analyzes it, produces tailored resume `.tex` buffer + tailored work/project descriptions, runs a truthfulness gate, shows everything in a local control UI, notifies on macOS. | No | No (only fetches JD text) | Low (~$4–13/mo) |
| **2** | Autonomous discovery + queue | Zero-token consolidation of public listing sources into a deduped, role-filtered, date-sorted queue. Daily batch of top X auto-tailored (still review-only). Scheduling. | No | No | Low (discovery is free) |
| **3** | Application-state modeling + assisted apply | Opens the real application pre-filled, builds field-state objects, lets the user review and submit with one click. Full pause/resume/takeover. | No (user clicks submit) | Yes | Medium |
| **4** | Scoped auto-submit (template + 1-call schema) | Deterministic templates for known ATS; one-call schema extraction for unknown forms; if neither works, reverts to Phase-1 behavior (prepare + notify). Honors all submit guards. | Yes (guarded) | Yes | Medium |
| **5** *(optional)* | Fully autonomous LLM-drives-every-click | AIHawk-style agent loop for forms the Phase-4 approach can't handle. Expensive and fragile; last resort, explicitly opt-in. | Yes (guarded) | Yes | High |

**Ordering rationale:** Phase 4 (the cheap, robust "drive every click via templates/schema, else fall back") is the intended terminal state. Phase 5 exists only because some forms defeat templates and single-call schema extraction; it is isolated so its cost and fragility never contaminate the rest of the system.

---

## 2. Repository / storage layout

```
job-agent/
  config/
    config.yaml              # model routing, budget, toggles, paths
    models.yaml              # provider/model registry + per-stage assignment
  profile/                   # CANONICAL, read-only to the agent
    resume.tex
    work_experiences.json
    projects.json
    links.json
    preferences.json
    skills.json
  buffers/<job_id>/          # per-job tailored copies (edit buffers)
    resume.tex
    resume.pdf               # compiled for review/submission
    descriptions.json
    analysis.json
    qa_report.json
    answers.json             # form answers (Phase 3+)
  state/
    agent.db                 # SQLite: applications, listings, sessions, favorites
    listings_cache/          # raw fetched JSON from sources (Phase 2+)
    sessions/<job_id>.json   # application-session + field-state (Phase 3+)
  learning/
    feedback.jsonl           # user grades + outcomes (OA/callback)
    rules.json               # versioned, human-approved preference rules
    examples/                # vector store of (JD -> tailoring -> outcome)
    metrics.json
  logs/
  app/                       # source code (see §11)
```

**`job_id`** = stable hash of normalized `company + role_title + canonical_url`. Used everywhere for dedup and buffer paths.

---

## 3. Canonical data model

### 3.1 `work_experiences.json` (and `projects.json`, same shape)
```json
[
  {
    "id": "exp_001",
    "title": "ML Research Assistant",
    "organization": "...",
    "dates": "2024-06/2024-12",
    "canonical_description": "Plain-English source of truth, never mutated.",
    "bullets": ["...", "..."],
    "domains": ["computer vision", "model training", "fine-tuning"],
    "skills_used": ["PyTorch", "CNNs", "distributed training"],
    "liking": 5,            // 1-5: how much the user enjoyed it / wants similar roles
    "confidence": 4,        // 1-5: how well the user can defend this in an interview
    "favorite_anchor": true // if true, used to define the "dream job" semantic anchor (§6)
  }
]
```
- `liking` drives **favorite detection** (§6) and effort allocation.
- `confidence` drives the **exaggeration ceiling** (§5.4).

### 3.2 `skills.json`
```json
[
  { "name": "PyTorch",        "confidence": 4, "learnability": "easy",   "notes": "" },
  { "name": "JAX",            "confidence": 1, "learnability": "easy",   "notes": "could ramp pre-interview" },
  { "name": "CUDA kernels",   "confidence": 1, "learnability": "hard",   "notes": "do not claim" }
]
```
- `confidence`: 1–5, how defensible in an interview.
- `learnability`: `easy | medium | hard` — how realistically the user could get interview-ready in a few days.

### 3.3 `preferences.json`
```json
{
  "target_roles_ranked": ["MLE intern", "ML intern (CV)", "ML intern (any)", "ML/AI SWE intern", "SWE intern"],
  "role_keywords": { "must_any": ["machine learning","ML","MLE","computer vision","deep learning","model"],
                     "boost": ["fine-tuning","training","CV","multimodal","agent"],
                     "exclude": ["unpaid","clearance required"] },
  "locations": ["Remote","US"],
  "work_authorization": { "needs_sponsorship": false, "us_citizen": true },
  "graduation": "2027-05",
  "education_level": "undergraduate",
  "budget_usd_per_month": 20,
  "daily_token_budget_usd": 1.00,
  "frontier_provider": "anthropic"
}
```
> **`role_keywords` and `target_roles_ranked` are editable at any time via the control UI; the agent re-reads them every run.** This satisfies "I should be able to edit what I'm targeting whenever."

---

## 4. Submit guards (enforced in Phases 4–5, declared now)

A job **must not** be auto-submitted if **any** are true:
- It is a **favorite** (detected or user-marked) → notify for manual review instead.
- It requires a **statement of purpose / essay / "why us" long-form** → fill everything else, leave the essay blank, notify the user to write it.
- It is sourced from / submitted through **LinkedIn** (ban risk) → never auto-submit; LinkedIn is discovery-signal only.
- It contains an **unknown free-text field** the agent has no saved answer for → notify, capture the user's answer, save it for reuse, do not guess.
- The **truthfulness gate failed** or flagged unresolved high-risk claims.
- The **daily token budget** would be exceeded mid-application.

Guards are evaluated by a single `can_autosubmit(job) -> (bool, reasons[])` function so they're testable and extensible.

### 4.1 Consent & checkbox policy (Phases 3–5, global fill rule)

When filling any form or signup, the agent classifies every checkbox/consent before touching it and obeys:
- **Never tick marketing / promotional / optional-contact consents** of any kind — newsletters, "send me job alerts", "I'd like to hear about other roles", partner/third-party sharing, SMS/email marketing opt-ins. These are left **unchecked**, always, with no exception and no config override.
- **Only tick a box if it is strictly required to proceed** *and* is non-marketing — e.g. "I certify the information is accurate", "I accept the Terms of Service / Privacy Policy" required to submit, "I am legally authorized to work" where truthfully applicable.
- If a required-to-proceed box also bundles marketing consent (dark-pattern combo), or if a box's purpose is ambiguous, **do not tick it — notify the user** and let them decide.
- Classification is done by a single `classify_consent(field) -> {marketing|required_legal|optional_other|ambiguous}` helper so it's testable; default for `optional_other` and `ambiguous` is **leave unchecked**.

---

## 5. The tailoring pipeline (Phase 1 core, reused everywhere)

Input: a job (URL + name, or a queue entry). Output: edit buffer with tailored artifacts + QA report.

### 5.1 Steps (each is a discrete node writing to a persisted state object)
1. **Fetch JD** — pull the job description text from the URL (simple HTTP fetch + readability extraction; no LLM). Cache raw text.
2. **JD analysis** *(cheap model)* — produce structured `analysis.json`:
   - ideal-candidate profile, required vs preferred skills, seniority, domain
   - ATS keyword set (exact tokens an ATS would scan for)
   - "what a human recruiter scans for" (the 6-second-read signals)
3. **Match + plan** *(cheap model)* — map the user's real experiences/skills/projects to the JD's needs; pick which experiences to foreground, which bullets to rewrite, which keywords can be honestly incorporated. Produce a tailoring plan referencing experience `id`s and confidence scores.
4. **Tailor** *(default cheap model; frontier if `favorite` or config says so)* — rewrite the `.tex` resume buffer and `descriptions.json` per the plan and the exaggeration policy (§5.4). Output is a diff against canonical plus the rendered buffer.
5. **Truthfulness / QA gate** *(frontier model — Sonnet 4.6 recommended)* — independently audit the tailored output against canonical + confidence/learnability scores. For each claim, classify `accurate | emphasized | exaggerated | unsupported`. Reject or downgrade anything above the allowed ceiling. Emit a **prep list**: skills the user would need to brush up on before an interview/OA if this application succeeds.
6. **Compile + present** — compile `resume.tex` → `resume.pdf` (tectonic), write the buffer, push a side-by-side (canonical vs tailored, with the QA report and prep list) to the control UI, and fire a macOS notification.

### 5.2 LaTeX handling
- Canonical `resume.tex` is copied into the buffer; the agent edits only the buffer copy.
- Edits are made as targeted string replacements on known content blocks, not a full rewrite, to avoid breaking LaTeX. The agent must compile after editing and, on compile failure, revert the last edit and retry / notify.
- Use **tectonic** (single binary, no full TeX install) for compilation.

### 5.3 Model routing (default; all overridable in `models.yaml`)

| Stage | Default model | Frontier upgrade trigger |
|---|---|---|
| JD fetch | none (code) | — |
| JD analysis | Gemini 2.5 Flash-Lite (or Haiku 4.5) | — |
| Match + plan | Gemini 2.5 Flash-Lite / Haiku 4.5 | — |
| Tailor (prose) | Claude Haiku 4.5 / GPT-5 mini | favorite job, or `tailor_with_frontier: true` |
| Truthfulness/QA gate | **Claude Sonnet 4.6** | — |
| Favorite jobs (all judgment steps) | **Claude Sonnet 4.6** | — |
| Form schema extraction (Phase 4) | Flash-Lite / Haiku 4.5 | — |
| LLM-drives-click loop (Phase 5) | cheap model + vision fallback | — |

*Pricing context (mid-2026, per 1M tok in/out): Flash-Lite $0.10/$0.40; Haiku 4.5 $0.25/$1.25; GPT-5 mini $0.25/$2.00; Gemini 2.5 Flash $0.30/$2.50; Sonnet 4.6 $3/$15. Treat as config; re-verify before launch.*

### 5.4 Exaggeration policy (the core judgment rule)

For any claim about a skill/experience, define `claim_strength ∈ {omit, mention, familiar, proficient, expert}`. The **ceiling** is:

| confidence | learnability | max claim_strength |
|---|---|---|
| 4–5 | any | proficient / expert (as warranted by evidence) |
| 3 | any | proficient (framed honestly) |
| 1–2 | easy | **familiar** — hedged phrasing only ("exposure to X via project Y", "currently strengthening X"), and added to the prep list |
| 1–2 | medium | mention only |
| 1–2 | hard | omit or factual mention; never claim ability |

Rules:
- The QA gate enforces the ceiling and rewrites violations down, never up.
- Hedged "familiar" claims for low-confidence/easy-learnability skills are allowed **cautiously** and **always** generate a prep-list entry so the user knows what to study if contacted.
- Never invent an experience, employer, degree, date, or metric. Reordering, re-emphasis, and honest keyword alignment are always allowed.

---

## 6. Favorite detection & handling

**Definition (user-provided):** the dream jobs are interesting ML roles centered on *building new models or fine-tuning models*, closely matching the user's highest-`liking` ML / ML-research experiences.

**Scoring:** `favorite_score(job) = w1·semantic_sim(JD, anchor_experiences) + w2·topic_match(JD, {model building, fine-tuning, training, research}) + w3·keyword_overlap(JD, high-liking experiences)`
- `anchor_experiences` = experiences with `favorite_anchor: true` or `liking >= 4`.
- Use embeddings (small embedding model) for `semantic_sim`; the corpus is tiny so a flat in-memory store is fine (no heavy vector DB needed).
- Above threshold → mark `favorite_candidate`, **notify the user to confirm**.
- The user can manually mark/unmark any job (including raw listings in Phase 2) as favorite at any time via the UI.

**Handling of favorites:**
- Always tailored with the frontier model and an extra-thorough QA pass.
- **Never auto-submitted** — always routed to manual review with a notification (this is a hard submit guard, §4).

---

## 7. Cross-cutting subsystems (built in Phase 1, extended later)

### 7.1 macOS notifications
- Use `osascript -e 'display notification "..." with title "..."'` (no dependency) or `terminal-notifier` / `pync` for richer actions.
- Triggers (all phases): tailoring ready for review; favorite detected; paused on an issue; unknown field/essay encountered; daily budget reached; compile/runtime error; (Phase 2+) new high-match jobs in queue.
- Each notification deep-links to the relevant view in the control UI.

### 7.2 Control UI (local web app)
**Stack:** FastAPI backend + a lightweight no-build frontend (htmx or a small SPA). The backend exposes a clean REST/WebSocket API so the UI can grow across phases without rewrites. (Streamlit is acceptable only as a throwaway Phase-1 prototype; prefer FastAPI for the real thing because Phases 3+ need mid-process takeover that Streamlit handles poorly.)

In Phase 1, launching the agent starts the local server and opens `http://localhost:PORT`. It auto-stops with the process or stays resident in background mode.

**Capabilities by phase (cumulative). The UI must be flexible enough to "hijack" the process at any point:**
- **Phase 1:** view canonical vs tailored side-by-side; inline-edit any buffer (resume sections, descriptions) and recompile; view QA report + prep list; approve / reject / re-run a job; **run a new job by pasting a link + name**; **log a manually-applied job** (paste a URL or free-text describe it) so it enters the applied record and is deduped against future runs; mark/unmark favorite; view spend vs daily budget; edit `preferences.json` (targets, keywords, locations) live.
- **Phase 2:** browse the discovery queue with match/favorite scores and the reason a job was shortlisted; reorder/skip/blacklist; mark listings favorite; trigger a batch run; see "why excluded".
- **Phase 3+:** see live application state per job; **pause/resume at any step**; open the in-progress form with everything filled so far already populated; **take over a form manually**, then hand back; edit any field value; fill an unknown text field (saved for reuse); view/repair field-state; **global kill switch**; per-job model override; adjust budget on the fly.

**Edge cases the UI must handle:** user edits a buffer the agent is about to use (lock + reconcile); user pauses mid-step (persist + safe stop); user finishes an application manually after the agent started it (reconcile + mark applied, §9); user logs a duplicate (detect and merge); user changes targeting mid-queue (re-filter remaining); compile failure (show error, offer revert); provider/API error (retry/fallback/pause).

### 7.3 Budget governor
- `daily_token_budget_usd` tracked per UTC day from logged usage.
- Before any LLM call, estimate cost; if it would exceed the cap, **finish the current job if already started, then pause and notify** — never start a job it can't finish, never silently downgrade the judgment stages mid-job.
- Optional config: route the *filtering/parsing* stage to a free tier (Google AI Studio Gemini free tier, ~1,500 req/day) when over budget. **Never** send PII (resume/personal data) to a free tier if `privacy_strict: true` — free tiers may train on data. This is a per-user toggle (`allow_free_tier_for_parsing`, default off for PII steps).

### 7.4 Applied record & dedup (`state/agent.db`)
- Every application (agent-submitted, user-submitted, or manually logged) is recorded with `job_id`, company, role, url, status, timestamps, source, and `submitted_by ∈ {agent, user, manual_log}`.
- Dedup key is the normalized `job_id`; near-duplicate detection (same company+role, different URL) prompts a merge confirmation.
- Discovery (Phase 2) and any apply step check this record first and skip already-applied jobs.

### 7.5 Learning loop (scaffolded Phase 1, active Phase 2+)
- **Signals:** (a) user grades on tailored outputs (dense, high quality, primary signal); (b) OA/callback outcomes (sparse, delayed, noisy — confirmatory only). Logged to `feedback.jsonl`.
- **Updates (no silent drift):**
  - *Example bank:* store `(JD analysis, tailoring, grade/outcome)`; retrieve top-k most similar past *successes* as few-shot context for new jobs.
  - *Rule store (`rules.json`):* candidate rules are *extracted* from feedback, deduped, and **presented to the user for approval** before they take effect. Each rule carries provenance (which feedback produced it), confidence, version, and created/approved timestamps.
  - *Per-job-type formulas:* maintain tailoring profiles keyed by role cluster (MLE / CV / SWE-ML / SWE).
- **Observability:** `metrics.json` logs grade trend over time, callback rate by job type, ATS keyword-match score, and exaggeration-flag rate. The UI charts these. Optionally A/B two strategy versions on alternating jobs to verify a change *improves* outcomes rather than regresses.
- **Honesty about limits:** at ~100–150 apps/month with low base callback rates, outcome data alone is statistically weak. The loop therefore weights the user's explicit grades and objective proxies (keyword match, ATS-parseability) as primary, treating OA/callbacks as slow confirmation. Avoid overfitting to a handful of outcomes.

### 7.6 First-run intake
On first launch, before anything else, the agent runs an **intake interview** in the UI and saves results to `profile/`:
- confirm `target_roles_ranked`, `role_keywords`, locations, work authorization / sponsorship needs, graduation date, education level;
- collect links (GitHub, LinkedIn, portfolio);
- ingest `resume.tex`; parse work experiences and projects and ask the user to set `liking`, `confidence`, and (for skills) `learnability`;
- ask for anything else the agent judges useful (preferred name/contact block, demographic/EEO answers the user is willing to pre-store, default availability dates, work-eligibility statements, links to deployed projects, etc.);
- set budget, frontier provider, and privacy toggle.
The intake is re-runnable and every field is later editable in the UI.

### 7.7 Resumability / checkpointing
- Each pipeline is a sequence of discrete nodes operating on a persisted state object (dict) keyed by `job_id`. After each node, state is written to disk/SQLite.
- On restart, the agent resumes from the last completed node. Completed work is never redone.
- Phase 1 can implement this with a plain persisted state dict + a `current_node` marker. **Phase 3+ should adopt LangGraph specifically for its built-in checkpointer**, which maps directly onto pause/resume/takeover; structure Phase-1 nodes so the later migration is mechanical.

### 7.8 Email-assisted account signup (Phase 3+)

Some ATS (notably Workday) gate the entire application behind creating an account with **email verification**. The agent may complete these signups using a user-provided email login, but **only under tight safeguards** because email access is a high-trust capability.

**Access:** the user provides read access to a dedicated job-search mailbox — strongly prefer a **scoped, app-specific credential** (Gmail API with read-only + minimal scope, or an app-password IMAP login on a mailbox used only for applications), never the user's primary-password main inbox. Store credentials in the OS keychain / env, never in the repo.

**The only thing the email subsystem is allowed to do:** find a verification message that corresponds to a signup **the agent itself just initiated**, extract the verification **link or code**, and use it to complete that signup. Nothing else.

**Safeguards (all must hold; otherwise abort and notify):**
- **Self-initiated only.** A pending-signup record must exist in `state` (created the moment the agent starts an account creation), keyed by company/ATS + expected sender domain + the email address used.
- **Tight time-box.** Only consider messages received within a short window (e.g. ≤ 10 min) after the agent initiated that signup. Older or unsolicited mail is ignored.
- **Sender/domain allowlist + match.** The message sender domain must match the ATS/company of the pending signup (and/or an allowlist of known ATS verification senders). No match → abort, notify.
- **Verification actions only.** Extract and use only a verification link or numeric/alpha code. The agent must **never** click other links, open attachments, reply, forward, change account settings, perform password resets, or act on any non-verification email. Marketing/confirmation emails are ignored (and never unsubscribed-from automatically — that's a tracked link click).
- **One link, scoped.** Before opening a verification link, confirm its domain is on the ATS/allowlist; open it in the same Playwright session and only to land on the "email confirmed / continue" state.
- **Single-use & logged.** Each verification is consumed once; every email read and every link/code used is written to `logs/` with timestamp, sender, and the job it served.
- **Ambiguity → human.** Multiple plausible verification emails, no match, expired window, an unexpected "confirm a change you didn't request" message, or any 2FA/login-alert mail → **do not act; notify the user** and let them complete it.
- **Never phone/SMS.** Phone/SMS verification remains out of scope (the agent has no SMS access). If a signup requires it → notify, hand to user.
- **Respects the consent policy (§4.1).** During signup, marketing opt-ins are left unchecked; only required-to-proceed legal boxes are accepted.

Interface: an `EmailVerifier` with `await_verification(pending_signup, timeout) -> {link|code}|None`, isolated so it can be disabled with one toggle (`allow_email_signup`, default **off**) and unit-tested with fixtures.

---

## 8. PHASE 1 — Tailoring core (build first)

**Goal:** the user runs the agent (or gives a link + name); it produces excellent, truthful, tailored resume + descriptions for that one job, shows them, and notifies — no submission, no browser beyond fetching JD text.

**Deliverables**
- Canonical data layer (§3) + loader/validator.
- Intake interview (§7.6).
- Tailoring pipeline (§5) with model routing and the exaggeration policy + QA gate.
- LaTeX buffer edit + tectonic compile (§5.2).
- Favorite detection scaffolding (§6) — score + notify (auto-submit guard is declared but moot here).
- Control UI Phase-1 capabilities (§7.2) incl. **log-manual-application** and **run-by-link**.
- macOS notifications (§7.1).
- Applied record + dedup (§7.4).
- Budget governor (§7.3).
- Learning loop scaffolding: log grades + store examples (§7.5); rule extraction can be stubbed.
- Background-run mode (process can detach; UI reachable on localhost).

**Acceptance criteria**
- Given a JD link + name, produces a compiled tailored `resume.pdf` + tailored descriptions + QA report + prep list, with canonical files unchanged.
- QA gate demonstrably downgrades a planted over-claim (test fixture).
- User can edit a buffer in the UI and recompile.
- Logging a manual application prevents a later duplicate run on the same job.
- Stays within the daily budget; pauses + notifies if exceeded.

---

## 9. PHASE 2 — Autonomous discovery + queue

**Goal:** build the zero-token shortlist engine and a daily batch, still review-only.

**Sources (free, structured — no LLM):**
- `SimplifyJobs/Summer2026-Internships` → `.github/scripts/listings.json` (flat array: `id`, `company_name`, `title`, `locations`, `date_posted` unix, `active`, `url`, `source`). Fetch via `raw.githubusercontent.com`.
- `vanshb03/Summer2026-Internships` (same JSON shape) and `SimplifyJobs/New-Grad-Positions`.
- Optional direct **Greenhouse** / **Lever** public job-board JSON APIs for specific companies the user names.
- LinkedIn: **discovery signal only if at all**; never the submission path.

**Consolidation engine (pure code, zero tokens):**
- Pull raw JSON from each source; normalize to a common schema; dedupe by `id` and by normalized `job_id`.
- Filter by `role_keywords` (`must_any`, `exclude`), location, work-authorization flags (`🛂`/`🇺🇸` equivalents), and `active`.
- Score relevance (keyword/embedding match to preferences) and favorite score (§6); sort by `date_posted` desc (early applications matter).
- Diff against `state/listings_cache/` seen-IDs and the applied record; emit only new, unapplied, matching jobs to the queue.
- Runs on whatever cadence you want at no token cost.

**Daily batch:** take top `X` (config, default 2–5) from the queue and run the Phase-1 tailoring pipeline on each (review-only). Notify with a summary.

**Scheduling (handles the "Mac isn't awake predictably" problem by splitting work):**
- **Cloud, free:** the consolidation engine touches *no PII*, so run it on a schedule via a **GitHub Action** (cron) that fetches/filters/sorts and commits the queue to a private repo or pushes it somewhere the local agent reads. This keeps "apply early" working even when the Mac is asleep.
- **Local, only when awake:** all token/PII work (tailoring) runs locally via **`launchd`** (a `LaunchAgent`), which — unlike cron — runs missed jobs when the Mac wakes. On wake, the local agent pulls the latest cloud queue and catches up on the daily batch.

**Acceptance criteria**
- Consolidation produces a correct deduped, filtered, date-sorted queue with zero LLM calls.
- Already-applied and already-seen jobs are excluded.
- launchd job runs on wake after a missed window; cloud Action keeps the queue fresh while asleep.

---

## 10. PHASE 3 — Application-state modeling + assisted apply

**Goal:** open the real application pre-filled, model its fields as durable objects, and let the user submit with one click. Full pause/resume/takeover. **No auto-submit yet.**

**Browser:** Playwright (Python), driving the user's **real, logged-in browser profile on the local machine** (safe session locality). The user logs into job/ATS accounts manually once; the agent reuses that profile.

**Application-session object (`state/sessions/<job_id>.json`):**
```json
{
  "job_id": "...",
  "ats": "greenhouse|lever|ashby|workday|unknown",
  "url": "...",
  "status": "understanding|signup|awaiting_email_verification|filling|awaiting_user|ready_to_submit|submitted|paused|error",
  "current_step": 3,
  "account": {
    "required": true,
    "email_used": "jobsearch@...",
    "verification": "none|pending|verified|handed_to_user",
    "pending_signup_id": "..."
  },
  "artifacts": { "resume_pdf": "buffers/<job_id>/resume.pdf", "answers_ref": "buffers/<job_id>/answers.json" },
  "fields": [
    {
      "key": "first_name",
      "label": "First name",
      "selector": "input#first_name",
      "type": "text|select|file|radio|checkbox|textarea|essay|unknown",
      "consent_class": "n/a|marketing|required_legal|optional_other|ambiguous",
      "intended_value": "Jane",
      "fill_status": "pending|filled|skipped|user_filled|error",
      "source": "profile|answer_bank|tailored|user|left_for_user",
      "needs_user": false
    }
  ],
  "guards": { "is_favorite": false, "has_essay": false, "has_unknown_field": false, "needs_phone_verification": false }
}
```

**Behavior:**
- Detect ATS; map fields to stored values (profile, tailored artifacts, answer bank).
- **Account creation:** if the ATS requires a new account, create one using the user's job-search email; complete email verification via the `EmailVerifier` subsystem under all §7.8 safeguards (self-initiated, time-boxed, sender-matched, verification-action-only). Phone/SMS verification → notify and hand to user. Persist credentials created to the keychain so re-applies reuse the account.
- Fill deterministically; persist `fields[]` after each fill so a crash/pause/token-out resumes without re-reading the page.
- **Consent boxes** are handled per the §4.1 policy: never tick marketing/optional consents; tick only required-to-proceed legal boxes; ambiguous/bundled → notify.
- **Essays / SoP / long "why us"** → set `type: essay`, `fill_status: left_for_user`, leave blank, set guard, notify.
- **Unknown free-text field** with no saved answer → set `needs_user: true`, notify, capture the user's answer in the UI, save to the answer bank for reuse, then continue.
- The user can pause anytime; on resume, **reconcile**: re-read the live page, compare against `fields[]`, and detect any fields the user filled manually (mark `user_filled`) so nothing is overwritten and nothing is double-entered.
- End state `ready_to_submit` → user reviews the filled form (already populated) and clicks submit. The agent records the application.

**Acceptance criteria**
- For a Greenhouse and a Lever form: opens fully pre-filled; user submits in one click.
- For a Workday-style flow requiring account creation: the agent creates the account and completes **email** verification automatically under the §7.8 safeguards; an unmatched/expired/ambiguous verification email is *not* acted on and instead notifies the user.
- No marketing checkbox is ever ticked (test with a form containing both a required-legal box and a marketing box: only the former is checked).
- Pause mid-fill, then resume → no lost or duplicated fields.
- User manually fills two fields during a pause → reconciliation detects and preserves them.
- Essay and unknown-field handling fire the correct notifications and save reusable answers.

---

## 11. PHASE 4 — Scoped auto-submit (templates + one-call schema)

**Goal:** the system drives every click and submits, **without an LLM in the click loop**, honoring all guards (§4).

**Strategy (in priority order, per job):**
1. **Known ATS template** → deterministic Playwright flow for Greenhouse / Lever / Ashby / common Workday paths. **$0 tokens.** Templates live behind an `ATSTemplate` interface so new ones are drop-in.
2. **One-call schema extraction** (unknown form) → a single LLM call turns the page (DOM/accessibility tree, or one screenshot) into a structured field list; map stored answers; **fill deterministically** (no per-click LLM). ~1 cheap call per novel form.
3. **Neither works** → **revert to Phase-1 behavior**: prepare the tailored resources, leave the application for the user, notify. (No expensive loop.)

**Auto-submit gating:** run `can_autosubmit(job)` (§4) before submitting. Favorites, essays, LinkedIn, unknown text fields, QA failures, and budget limits all force manual review instead. A global `autosubmit_enabled` master toggle (default **off**) plus per-source/per-ATS toggles.

**Manual override toggles (required, even in the final version):**
- "Apply to this specific job now" (point the agent at one queue entry or one pasted link+name and have it go end-to-end).
- "Go find and do this job" given a link or a job name (resolve → tailor → apply).
- Per-job "review before submit" force-on.

**Acceptance criteria**
- A known-ATS job auto-submits with zero click-loop LLM calls and is recorded.
- An unknown form is filled from a single schema-extraction call, then submitted (or left for review per guards).
- A form that defeats both paths cleanly falls back to Phase-1 prepare-and-notify.
- Every guard in §4 is unit-tested to block auto-submit.

---

## 12. PHASE 5 *(optional)* — Fully autonomous LLM-drives-every-click

**Goal:** handle forms that defeat Phase-4 by giving an LLM full control of the browser in an observe→act loop (browser-use or Stagehand).

**Cost warning (documented for the user):** the click-loop resends a large page-state representation *plus growing action history* on every step; a 20–80-step form can cost $0.13–$8 per application depending on model and form. This is 5–50× the tailoring cost and the most fragile component. Therefore:
- Off by default; explicit opt-in per job.
- Use the cheapest viable model; vision only as last resort; prompt-cache the static scaffold; hard per-application step/token cap that aborts to Phase-1 fallback if exceeded.
- All §4 guards still apply.

**Acceptance criteria**
- Completes a form that Phase 4 could not, under a configured per-application token ceiling, or aborts gracefully to fallback.

---

## 13. Tech stack summary

- **Language:** Python 3.12+.
- **Orchestration:** discrete persisted-state nodes in Phase 1; **LangGraph** (for its checkpointer) from Phase 3.
- **Control UI:** FastAPI + htmx/lightweight SPA; WebSocket for live state.
- **Storage:** SQLite (`agent.db`) for applications/listings/sessions; JSON files for profile/buffers; a tiny in-memory/flat embedding store for the example bank and favorite scoring (no heavy vector DB needed — corpus is small).
- **Browser (Phase 3+):** Playwright (Python) against the user's real local browser profile; **browser-use**/Stagehand only in Phase 5.
- **LaTeX:** tectonic.
- **LLM providers:** adapter interface over `anthropic`, `google-genai`, `openai`; per-stage assignment in `models.yaml`. Recommended frontier model for judgment: **Claude Sonnet 4.6**.
- **Embeddings:** a small embedding model (Gemini or OpenAI small) for favorite scoring + example retrieval.
- **Scheduling (Phase 2+):** GitHub Actions cron (free, no-PII discovery) + macOS `launchd` LaunchAgent (local, PII/token work, runs missed jobs on wake).
- **Notifications:** `osascript` or `terminal-notifier`/`pync`.
- **Extension interfaces:** `SourceAdapter`, `ProviderAdapter`, `ATSTemplate`, pipeline `Node` — all pluggable.

---

## 14. Build order per phase (milestones)

**Phase 1:** data layer → intake → JD fetch+analysis → match/plan → tailor → QA gate → tex compile → control UI (review/edit/run-by-link/log-manual/favorite) → notifications → applied record → budget governor → learning scaffolding → background mode.
**Phase 2:** source adapters → consolidation engine → relevance+favorite scoring → queue + dedup vs applied record → daily batch → GitHub Action discovery → launchd local runner.
**Phase 3:** Playwright + real-profile session → ATS detection → application-session/field-state model → account creation + `EmailVerifier` (email-verified signup) → consent-policy fill → deterministic fill → essay/unknown-field handling → pause/resume/reconcile → one-click submit → migrate orchestration to LangGraph checkpointer.
**Phase 4:** ATS templates (Greenhouse/Lever/Ashby/Workday) → one-call schema extraction + deterministic fill → fallback-to-Phase-1 → `can_autosubmit` guards → master/per-source toggles → manual-override actions.
**Phase 5 (optional):** browser-use/Stagehand loop → step/token ceiling → abort-to-fallback → guard integration.

---

## 15. Appendix — things only the human can provide (see chat for the full checklist)

API keys (Anthropic; Google AI Studio; optional OpenAI); profile materials (`resume.tex`, work experiences + `liking`/`confidence`, skills + `learnability`, projects, links); LaTeX engine install (tectonic); macOS notification permission; (Phase 2+) a GitHub account + repo + token for the discovery Action; (Phase 3+) manual logins to job/ATS accounts in the Playwright browser profile, plus a **scoped, app-specific login to a dedicated job-search email mailbox** (read access via Gmail API read-only scope or an IMAP app-password — never the primary inbox password) to enable email-verified signups under §7.8 safeguards; budget cap + frontier-provider + privacy-toggle decisions. The agent fundamentally cannot: solve CAPTCHAs, complete **phone/SMS-verified** account creation, write the user's essays/SoPs, judge the user's true ability (the user must set confidence honestly), or sit interviews. (Email-verified signups *are* supported as of Phase 3, but strictly limited to verifying signups the agent itself initiated.)
