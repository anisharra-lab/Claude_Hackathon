# Brief — Execution Map

> **Purpose:** Phased order-of-execution and priority map for building Brief from zero to scaled product.
> **Use:** Reference for product construct, feature consolidation, and phase-gate decisions.
> **Format:** Every item is structured as **What / Why / How** with explicit dependencies, exit criteria, and kill-switches.
> **Companion docs:** [IDEA.md](../IDEA.md), [Business_Plan.md](Business_Plan.md)
> **Date:** 2026-04-29

---

## Legend

| Symbol | Meaning |
|---|---|
| 🔴 P0 | Blocking — cannot proceed without this |
| 🟠 P1 | High priority — ship within phase |
| 🟡 P2 | Should-have — ship if time permits |
| 🟢 P3 | Nice-to-have — defer to next phase if needed |
| ⚓ | Dependency anchor (other items rely on this) |
| 🚪 | Exit criterion (gates the next phase) |
| ⛔ | Kill-switch (signal to abort or pivot) |

---

## Phase Overview

| Phase | Duration | Goal | Key Output |
|---|---|---|---|
| **Phase 0** | Pre-build (4–8h) | Lock the moat (system prompt + curation) | Validated prompt, schema, fallback kits |
| **Phase 1** | 2 hours | Hackathon MVP | Working demo, deployed |
| **Phase 2** | Week 1 | Public launch + validation | 1K kit generations, instrumented funnel |
| **Phase 3** | Weeks 2–4 | Harden core UX | Edit/regen, sharing, error handling |
| **Phase 4** | Months 2–3 | Distribution + moat | Anthropic marketplace, content brand |
| **Phase 5** | Months 3–6 | Retention loop | Kit versioning, accounts, dashboard |
| **Phase 6** | Months 6+ | Expansion | Multi-tool variants, team tier |

---

# PHASE 0 — Foundation (Pre-Build)

**Phase goal:** Lock the elements that define product quality before writing any UI code. The system prompt is the product; everything else is a wrapper.

**Phase exit 🚪:** Prompt produces 3 high-quality kits across 3 different idea categories with zero manual edits.

---

### 0.1 — Finalize System Prompt v2 🔴 P0 ⚓

- **What:** Write the ~7,500-token system prompt that drives all generation. Includes pushback behavior, hardcoded skill list, house-style SKILL.md template, two few-shot examples, house stack defaults, anti-patterns list.
- **Why:** This IS the product. UI is cloneable in a weekend; the prompt's curation took hours of explicit decision-making. Per [Business_Plan.md](Business_Plan.md), the system prompt is the only durable moat.
- **How:**
  1. Draft prompt in `prompts/system-prompt-v2.md`.
  2. Include forced pushback / sharpening behavior on user input.
  3. Bake in 25–30 curated marketplace skills with install commands.
  4. Add 2 fully-worked few-shot examples (B2B SaaS + consumer mobile).
  5. Define forbidden recommendations explicitly (e.g., "never recommend MongoDB," "never list alternatives").
  6. Test against 5 sample ideas; iterate until output quality is consistent.

---

### 0.2 — Curated Skills Registry 🔴 P0 ⚓

- **What:** Hardcoded list of 25–30 Claude Code marketplace skills with install commands and use-case tags.
- **Why:** Live skill registry crawling is slow, fragile, and dilutes curation quality. Hardcoded curation IS the value per the moat thesis.
- **How:**
  1. Audit Anthropic marketplace + GitHub `awesome-claude-code-skills` lists.
  2. Pick 25–30 skills covering: auth, payments, email, db migrations, testing, deployment, monitoring, AI/ML, scraping, content gen.
  3. Store in `lib/curated-skills.ts` with structure: `{ name, source, install_command, tags[], best_for[], avoid_when[] }`.
  4. Tag each with category mapping (B2B SaaS / consumer mobile / dev tool / content).

---

### 0.3 — Output JSON Schema 🔴 P0 ⚓

- **What:** Zod schema defining the 11-block output structure (sharpened problem → build plan).
- **Why:** Streaming JSON parsing requires a known schema. Schema also serves as the contract between system prompt and UI components.
- **How:**
  1. Define schema in `lib/schema.ts` matching the spec in [IDEA.md](../IDEA.md) §"Output JSON Schema."
  2. Validate every API response against schema before rendering.
  3. Generate TypeScript types from schema for component props.

---

### 0.4 — Pre-Generated Fallback Kits 🟠 P1

- **What:** 3 fully-formed cached kits stored in `/public/examples/`: B2B SaaS (sdr-coach), consumer mobile (couples-tracker), dev tool (dev-tool).
- **Why:** Demo insurance. If API fails or exceeds 60s during the hackathon demo, classifier serves matching cached kit with faked streaming animation. Per [IDEA.md](../IDEA.md), F6 is "never cut."
- **How:**
  1. Run system prompt manually against 3 reference ideas.
  2. Validate outputs are demo-quality.
  3. Save as `sdr-coach.json`, `couples-tracker.json`, `dev-tool.json` in `/public/examples/`.
  4. Build classifier in API route: keyword-based mapping from input to category.

---

# PHASE 1 — Hackathon MVP (2 Hours)

**Phase goal:** Ship a working public demo. Per [IDEA.md](../IDEA.md), the build order is fixed.

**Phase exit 🚪:** Live URL where someone can paste an idea, complete the interview, watch generation stream, and download a zip.

**Kill-switch ⛔:** If 1:30 hits and Phase 1.4 (Lego streaming) isn't working, fall back to "show all expanded" mode immediately.

---

### 1.1 — Scaffold + Deploy 🔴 P0 — `0:00–0:15`

- **What:** Next.js 15 + TypeScript + Tailwind + shadcn/ui scaffold, hello-world `/api/generate`, deployed to Vercel.
- **Why:** Confirms deploy pipeline works before any feature work. De-risks the "ship at 1:55" panic.
- **How:**
  1. `npx create-next-app@latest` with TS strict + App Router + Tailwind.
  2. Add shadcn/ui, Framer Motion, `@anthropic-ai/sdk`, `partial-json`, `jszip`.
  3. Create stub `app/api/generate/route.ts` returning `{ ok: true }`.
  4. Push to GitHub, link to Vercel, verify live URL.

---

### 1.2 — Hero + 5-Question Interview 🔴 P0 — `0:15–0:35`

- **What:** Single-page landing with idea textarea + 5-step guided interview (target user, price, must-have, must-NOT-have, constraints).
- **Why:** F1 + F2 in [IDEA.md](../IDEA.md). Without interview answers, the system prompt can't sharpen. The 5 questions ARE the data quality.
- **How:**
  1. Hero: full-bleed textarea, opinionated copy ("Your idea, sharpened in 30 seconds").
  2. After submit, render 5 questions one at a time with progress indicator.
  3. Persist answers in `localStorage` so refresh doesn't lose state.
  4. Concatenate inputs into labeled format per [IDEA.md](../IDEA.md) §"API Call."

---

### 1.3 — Wire `/api/generate` to Anthropic 🔴 P0 — `0:35–1:05`

- **What:** Server-side route calls Anthropic Messages API with system prompt v2, streams response back as SSE.
- **Why:** F3 — the generation itself. Without this, no product. API key never on client.
- **How:**
  1. Read `ANTHROPIC_API_KEY` from server env.
  2. Call `anthropic.messages.create` with `claude-sonnet-4-7`, `max_tokens: 16000`, `stream: true`, system prompt with `cache_control: { type: "ephemeral" }`.
  3. Pipe streamed chunks to client via SSE.
  4. Add 60s timeout → fallback classifier → serve cached kit.

---

### 1.4 — Lego Block Streaming UI 🔴 P0 — `1:05–1:30`

- **What:** 11 Lego-block components animate onto the page as JSON fields stream in. Default: only block 1 expanded; "Got it ✓" advances.
- **Why:** F4 — the wow moment. Per [IDEA.md](../IDEA.md), this is the demo's emotional peak. Without it, product feels generic.
- **How:**
  1. Use `partial-json` to parse incomplete JSON as it streams.
  2. Each top-level field triggers render of its corresponding component.
  3. Framer Motion: `layout` animations + spring transitions for block entry.
  4. One file per block in `components/blocks/*.tsx`.
  5. **Cut path if behind:** show all expanded, skip walkthrough animation (saves 20 min).

---

### 1.5 — Zip Download 🟠 P1 — `1:30–1:45`

- **What:** Client-side `jszip` assembles the kit structure (CLAUDE.md, docs/*, skills/*, BUILD_PLAN.md, START_HERE.md, install.sh) and triggers browser download.
- **Why:** F5 — the takeaway. Without zip, output is read-only and useless in Claude Code.
- **How:**
  1. Build `lib/zip-generator.ts` that maps JSON response → file tree.
  2. Use `jszip` to create zip in browser (no server round-trip).
  3. Trigger download via `<a href={blobUrl} download>`.
  4. **Cut path if behind:** replace with "Copy as Markdown" button (saves 15 min).

---

### 1.6 — Cached Fallback Wiring 🔴 P0 — `1:45–1:55`

- **What:** Activate the Phase 0.4 fallback kits in the API route.
- **Why:** Demo insurance. If wifi or API fails on stage, the demo still works. Per [IDEA.md](../IDEA.md), "never cut."
- **How:**
  1. In `/api/generate`, wrap Anthropic call in try/catch + 60s timeout.
  2. On failure: classify input → match to one of 3 cached kits → stream cached JSON with artificial 30ms delays per chunk to mimic real streaming.
  3. Visually identical to user.

---

### 1.7 — Smoke Test + Deploy 🔴 P0 — `1:55–2:00`

- **What:** End-to-end test on production URL with 2 sample ideas, then breathe.
- **Why:** Catches deploy regressions before demo.
- **How:** Run two flows. If broken, revert to last known good commit on Vercel.

---

# PHASE 2 — Public Launch + Validation (Week 1)

**Phase goal:** Get 1,000 kit generations and validate the engagement funnel. Decide based on data whether to continue investing.

**Phase exit 🚪:** Funnel data shows ≥40% interview-completion, ≥70% download rate, ≥30% reported usage in Claude Code within 7 days.

**Kill-switch ⛔ (per [Business_Plan.md](Business_Plan.md)):**
- <15% interview-completion → hook is wrong, pivot positioning
- <50% download rate → output quality not trusted, return to Phase 0
- <10% kit-usage rate → curation is wrong or kit doesn't fit real workflow

---

### 2.1 — Funnel Instrumentation 🔴 P0 ⚓

- **What:** PostHog (or Plausible) events for: `landed`, `idea_submitted`, `q1–q5_answered`, `generation_started`, `generation_completed`, `block_X_seen`, `download_clicked`.
- **Why:** Without instrumentation, kill-switches above are uncheckable. Decisions become vibes-based.
- **How:**
  1. Install PostHog client SDK (free tier covers 1M events/mo).
  2. Fire events at each funnel step with anonymous user ID (UUID in localStorage).
  3. Build a single dashboard with conversion rates between steps.
  4. Track time-to-output and time-spent-per-block.

---

### 2.2 — Email Capture (Soft Retention) 🟠 P1

- **What:** Optional "Email me my kit" checkbox on the download screen. Single-field, no signup flow.
- **Why:** Brief has no retention loop today (per [Business_Plan.md](Business_Plan.md) Weakness #3). Email is the cheapest re-engagement channel and lets us announce v2 features later.
- **How:**
  1. Add Resend (free tier 100/day → upgrade as needed).
  2. On download, if checkbox checked, send email with zip link + "What to do next" body.
  3. Store emails in a simple Supabase table (no auth needed).
  4. CAN-SPAM/GDPR copy at signup.

---

### 2.3 — Affiliate Link Infrastructure 🟠 P1

- **What:** Replace stack-pick links (Supabase, Vercel, Clerk, Stripe, Inngest) with affiliate URLs in the generated kit.
- **Why:** Highest-RICE monetization (96 per [Business_Plan.md](Business_Plan.md) §5.4). Users get value identically; we get revenue without charging.
- **How:**
  1. Sign up for affiliate programs (most have B2B partner programs).
  2. Maintain mapping `lib/affiliate-links.ts` of canonical URL → affiliate URL.
  3. Post-process generated kit: replace any matching plain URL with affiliate version.
  4. Disclose in CLAUDE.md footer ("This kit contains partner links").

---

### 2.4 — Launch on Product Hunt + HN + Twitter 🔴 P0

- **What:** Coordinated public launch across 3 channels with rehearsed messaging.
- **Why:** Distribution is the constraint, not product. Per [Business_Plan.md](Business_Plan.md), one viral launch is worth more than 10 features.
- **How:**
  1. Pre-make 60-second demo video showing idea → kit in real time.
  2. Product Hunt: launch Tuesday/Wednesday 12:01 AM PT.
  3. HN: "Show HN" post with link + 2-paragraph backstory.
  4. Twitter: thread with screenshots and a "before/after" comparison vs. blank Claude Code start.
  5. Engage every comment in first 4 hours; nothing matters more.

---

### 2.5 — Bug Triage Channel 🟠 P1

- **What:** Public Discord or GitHub Issues for users to report broken kits or bad outputs.
- **Why:** First-week launches surface prompt-quality bugs nothing else catches. Direct line to early users = highest-quality feedback.
- **How:** Discord with #bugs and #idea-share channels. Pin link in app footer.

---

# PHASE 3 — Harden Core UX (Weeks 2–4)

**Phase goal:** Address top complaints from Phase 2 telemetry. Ship the features that highest-RICE-after-MVP per [Business_Plan.md](Business_Plan.md) §5.4.

**Phase exit 🚪:** Repeat-visit rate >15%, NPS-style "would recommend" >50%.

---

### 3.1 — Edit / Regenerate Sections 🔴 P0

- **What:** Per-block "Regenerate this" button that re-prompts only that section without redoing the whole kit.
- **Why:** RICE 74. Single-shot UX is brittle (per [Business_Plan.md](Business_Plan.md) Weakness #1) — when one block is wrong, users today must restart. This is the #1 likely Phase 2 complaint.
- **How:**
  1. New endpoint `/api/regenerate-block` accepting `{ block_name, current_kit, user_feedback }`.
  2. System prompt variant that holds other blocks constant and only re-runs the named section.
  3. UI: "Regenerate" button on each block; small textarea for "what was wrong."
  4. Diff highlighting on the new version.

---

### 3.2 — Saved / Shareable Kit URLs 🟠 P1

- **What:** Each generated kit gets a unique URL (`brief.app/k/abc123`) viewable without re-generation.
- **Why:** RICE 67. Enables social sharing and "look what I made" virality. Currently kits live only as zips, which don't share well.
- **How:**
  1. Supabase table: `kits { id, kit_json, created_at, view_count }`.
  2. On generation completion, save and return short ID.
  3. `/k/[id]` route renders the same Lego-block view in read-only mode.
  4. OG image generation for Twitter/LinkedIn previews.

---

### 3.3 — Better Error Handling + Retry 🟠 P1

- **What:** Graceful retries on Anthropic 5xx, user-friendly error states, partial-output recovery.
- **Why:** Phase 2 telemetry will show abandonment spikes on errors. Users blame the product when the API fails.
- **How:**
  1. Exponential backoff on 5xx (3 attempts, 1/2/4s).
  2. If schema validation fails, show "Output was incomplete — regenerate?" instead of crashing.
  3. Log all failures to Sentry for pattern detection.

---

### 3.4 — Mobile-Responsive (Read-Only Mode) 🟢 P3

- **What:** Saved kits at `/k/[id]` work on mobile (read-only). Authoring stays desktop-only.
- **Why:** Most kit shares get clicked on phones. Mobile authoring is explicitly out-of-scope per [IDEA.md](../IDEA.md), but readers are different.
- **How:** Tailwind responsive classes on `/k/[id]` route only; ignore `/` page.

---

# PHASE 4 — Distribution + Moat (Months 2–3)

**Phase goal:** Win distribution before Anthropic absorbs the category. Per [Business_Plan.md](Business_Plan.md), the defensibility window is 3–6 months.

**Phase exit 🚪:** Listed in Anthropic's marketplace OR ranking page-1 Google for "Claude Code starter kit" / "CLAUDE.md generator."

**Kill-switch ⛔:** If Anthropic ships `/init --from-idea` natively, pivot to multi-tool (Phase 6.1) immediately.

---

### 4.1 — Anthropic Marketplace Submission 🔴 P0 ⚓

- **What:** Submit Brief as a featured tool/skill in Anthropic's plugin or marketplace registry.
- **Why:** Native distribution channel = highest-leverage acquisition. Anthropic has incentive to feature founder tools that drive Claude Code adoption.
- **How:**
  1. Identify the right submission process (forum, docs, partner email).
  2. Write submission with traction data from Phase 2.
  3. Offer co-marketing — case studies of founders shipping with Brief.

---

### 4.2 — Content Brand: "Why We Picked X" Essays 🟠 P1

- **What:** 8–12 essays explaining each curated stack pick (Supabase vs. Firebase, Clerk vs. Auth.js, etc.) and skill curation rationale.
- **Why:** Trades on the moat (curation depth). Builds SEO and credibility flywheel. Becomes the citation source for "what stack should I pick" debates.
- **How:**
  1. One essay per major decision point.
  2. Linked from inside the generated kit ("Why Supabase? → essay link").
  3. Cross-post on Hashnode, Dev.to, indie hacker forums.
  4. Owned domain (`brief.app/why/supabase`).

---

### 4.3 — Founder Testimonials + Case Studies 🟠 P1

- **What:** 5+ written case studies of real founders who shipped with kits from Brief.
- **Why:** Social proof unblocks "is this legit" hesitation. Case studies are also the best Anthropic-marketplace submission material.
- **How:**
  1. Email Phase 2 users who opted in; offer free month of any premium tool in exchange for interview.
  2. Format: idea → kit → first commit → MVP shipped (with timestamps).
  3. Publish on `/case-studies/[slug]`.

---

### 4.4 — Partnership Outreach 🟢 P3

- **What:** Pitch one or two stack partners (Supabase, Vercel, Clerk) for co-marketing or featured placement.
- **Why:** Their developer relations teams are always looking for funnel content. Brief is natural top-of-funnel for them.
- **How:** Cold email DevRel leads with traction numbers + proposed integration.

---

# PHASE 5 — Retention Loop (Months 3–6)

**Phase goal:** Solve the single-session engagement problem. Per [Business_Plan.md](Business_Plan.md) Weakness #3, this is the structural risk to LTV.

**Phase exit 🚪:** Returning user rate >25%, weekly active users curve trending up.

---

### 5.1 — Lightweight Accounts 🔴 P0 ⚓

- **What:** Email-link or GitHub OAuth login. Saves history of generated kits per user.
- **Why:** Prerequisite for everything in Phase 5. Users can't "return to their kits" without identity.
- **How:**
  1. Supabase Auth (matches existing infra).
  2. GitHub OAuth as primary; email magic link as fallback.
  3. Migrate Phase 3.2 anonymous kits to user accounts on first login.

---

### 5.2 — Kit Versioning + Diff Updates 🟠 P1

- **What:** When a curated skill is deprecated, a new version of Claude Code drops, or stack defaults change, send users a "your kit has updates" notification with diff view.
- **Why:** RICE 50. Single highest-impact retention feature. Turns Brief from one-shot tool into ongoing relationship.
- **How:**
  1. Version every system-prompt run with the prompt hash.
  2. When prompt changes meaningfully, run delta-prompt against existing kits to identify changed blocks.
  3. Email + in-app: "Your kit has 3 updates available. Review changes."
  4. User accepts/rejects per block.

---

### 5.3 — Personal Kit Dashboard 🟠 P1

- **What:** `/dashboard` showing all kits, their generation date, status (current/outdated), and quick actions.
- **Why:** Account holders need a home base. Drives repeat sessions.
- **How:** Standard list/detail view. No fancy analytics yet.

---

### 5.4 — Public Profile Pages 🟢 P3

- **What:** `/u/[handle]` showing a user's public kits.
- **Why:** Optional vanity. Some founders will share Brief profiles like GitHub.
- **How:** Default private; opt-in to public.

---

# PHASE 6 — Expansion (Months 6+)

**Phase goal:** Grow beyond Claude Code without diluting the moat.

---

### 6.1 — Multi-Tool Variants (Cursor, Aider, Roo Cline) 🟠 P1

- **What:** Same idea→kit engine, but output format adapts to target tool: `.cursorrules`, Aider conventions, etc.
- **Why:** RICE 30 alone, but strategic insurance against Claude Code disruption. Hedges the platform-risk identified in [Business_Plan.md](Business_Plan.md).
- **How:**
  1. New "target tool" picker in interview.
  2. Prompt branching: shared idea-sharpening logic, divergent output structure.
  3. Maintain one curated skill list per target tool.

---

### 6.2 — Team Tier (Paid) 🟠 P1

- **What:** $20–50/mo team plan: shared kit library, private custom skills, branded kits.
- **Why:** RICE 16, but only paid tier with clear willingness-to-pay signal. Solves enterprise/agency requests that will surface in Phase 4–5.
- **How:**
  1. Stripe + per-seat billing.
  2. Workspaces with shared kit library.
  3. Optional self-hosted prompt overrides (for teams with house style).

---

### 6.3 — Custom Stack Mode 🟢 P3

- **What:** Allow users to override house defaults with their own preferred stack (Python/Django, Rails, Go, etc.).
- **Why:** Currently Brief alienates non-Next.js users (per [Business_Plan.md](Business_Plan.md) Weakness #4). But adding this dilutes the moat — opinion is the value.
- **How:** Behind a "I know what I'm doing" toggle. Generates without house stack defaults but with a quality warning.

---

### 6.4 — API for Programmatic Access 🟢 P3

- **What:** Public API for agencies/tools to embed Brief.
- **Why:** Long-tail B2B revenue. Likely small but high-margin.
- **How:** Rate-limited paid API. Standard REST + webhook for async kits.

---

## Cross-Phase Concerns (Always-On)

These threads run continuously across all phases.

### A — System Prompt Maintenance ⚓

- **What:** Bi-weekly review and update of the system prompt as Claude Code, skills, MCPs, and stack components evolve.
- **Why:** Curation rot is the #1 maintenance risk per [Business_Plan.md](Business_Plan.md) Weakness #2. A stale prompt actively misleads users.
- **How:** Calendar reminder every 2 weeks. Review changelog of: Claude Code releases, top 30 marketplace skills, hosting providers' major changes. Update + version-bump the prompt.

### B — Cost Monitoring ⚓

- **What:** Track Anthropic API spend per kit and per acquired user.
- **Why:** Brief is free in v1; cost discipline determines runway.
- **How:** Daily Anthropic usage check; alert at 50% of monthly budget. Use prompt caching aggressively (system prompt is `ephemeral`-cached).

### C — Output Quality Audits 🟠

- **What:** Random sample 10 generated kits per week; manually score on the same rubric.
- **Why:** Telemetry catches funnel drops; only human review catches subtle prompt regressions.
- **How:** Spreadsheet rubric: prompt-adherence, factual accuracy, opinion clarity, build-plan executability. Track week-over-week.

### D — Competitive Intelligence ⚠️

- **What:** Weekly check on TinyPRD, ChatPRD, Anthropic's Skill Creator, and starter-kit GitHub repos.
- **Why:** The defensibility window is 3–6 months. Knowing when a competitor adds a "skills" tab is the early warning that triggers Phase 4 acceleration or Phase 6.1 pivot.
- **How:** Browser bookmarks + monthly scan. Document changes in `competitor-log.md`.

---

## Decision Gates Summary

| Gate | Trigger | Action |
|---|---|---|
| End of Phase 1 | Demo doesn't work at 2:00 | Use cached fallback only; ship anyway |
| End of Phase 2 | <40% interview completion | Pivot positioning, return to Phase 0 |
| End of Phase 2 | <50% download rate | Output quality issue, fix system prompt |
| End of Phase 2 | <10% kit-usage rate | Curation/format wrong, deep audit |
| Mid Phase 3 | Anthropic announces idea-to-init | Skip Phase 4, jump to Phase 6.1 |
| End of Phase 4 | Not in Anthropic marketplace | Double down on content brand (Phase 4.2) |
| End of Phase 5 | Returning user rate <15% | Retention features failed, reconsider business model (subscription vs. one-time) |

---

## Priority-Ordered Backlog (Cross-Phase, Top 15)

| # | Item | Phase | Priority | RICE |
|---|---|---|---|---|
| 1 | System prompt v2 finalization | 0.1 | 🔴 P0 | n/a (foundation) |
| 2 | Curated skills registry | 0.2 | 🔴 P0 | n/a (foundation) |
| 3 | Anthropic API streaming wiring | 1.3 | 🔴 P0 | 168 |
| 4 | Lego block streaming UI | 1.4 | 🔴 P0 | 168 |
| 5 | Cached fallback kits | 0.4, 1.6 | 🔴 P0 | n/a (insurance) |
| 6 | Funnel instrumentation | 2.1 | 🔴 P0 | n/a (validation) |
| 7 | Public launch (PH/HN/Twitter) | 2.4 | 🔴 P0 | n/a (distribution) |
| 8 | Affiliate link infrastructure | 2.3 | 🟠 P1 | 96 |
| 9 | Edit / regenerate sections | 3.1 | 🔴 P0 | 74 |
| 10 | Saved / shareable kit URLs | 3.2 | 🟠 P1 | 67 |
| 11 | Anthropic marketplace listing | 4.1 | 🔴 P0 | n/a (moat) |
| 12 | Lightweight accounts | 5.1 | 🔴 P0 | n/a (prereq) |
| 13 | Kit versioning + diff updates | 5.2 | 🟠 P1 | 50 |
| 14 | Multi-tool variants | 6.1 | 🟠 P1 | 30 |
| 15 | Team tier (paid) | 6.2 | 🟠 P1 | 16 |

---

## How To Use This Document

1. **Before each phase:** Read the phase goal and exit criteria. Confirm the prior phase's exit was met.
2. **During a phase:** Work top-down in the phase. P0 items block ship; P1/P2 are flexible.
3. **At kill-switches:** Stop and re-evaluate. Don't sunk-cost into the next phase.
4. **For feature consolidation:** Use the Priority-Ordered Backlog as the master ranking. RICE scores carry from [Business_Plan.md](Business_Plan.md).
5. **For PRD writing later:** Each item's What/Why/How here is the seed of its PRD. Expand the How into acceptance criteria; the Why becomes user story justification.
