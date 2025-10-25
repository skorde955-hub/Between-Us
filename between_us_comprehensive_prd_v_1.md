# 📝 Product Requirements Document (PRD)

## Product: **Between Us – Couples Joint Diary App**  
**Version:** 1.1 (Comprehensive MVP)  
**Owner:** Founder / Product Manager  
**Date:** Oct 24, 2025  

---

## 0) Context & Goals
**Vision**: A private, trusted space for couples to reflect daily and share intentionally via monthly reveals or gifted views—building intimacy without pressure.  
**Mission**: Encourage sincere, low‑effort emotional expression while maximizing psychological safety and consent.

**Primary Objectives**
- Encourage consistent reflection → ≥50% weekly active writers per couple.  
- Make reveal moments delightful, not stressful → ≥80% reveal completion rate.  
- Preserve safety & agency → <3% “stressful title” reports; 0 critical privacy incidents.  
- Build sustainable habit loops → ≥30% D30 retention.

---

## 1) Principles & Non‑Goals
**Principles**
1. **Consent-first**: Visibility is granted, not assumed.  
2. **Safety by design**: Features reduce anxiety and coercion.  
3. **Low effort**: 30–90 seconds to write a note.  
4. **Romantic tone**: Language feels warm and gentle.  
5. **Zero-knowledge**: Servers never see note bodies.

**Non‑Goals (MVP)**
- No real-time chat; app complements, not replaces, messengers.  
- No partner mood comparison or leaderboards.  
- No media-heavy galleries; keep payloads small; text-first (voice later).

---

## 2) Glossary
- **Note**: A private entry containing a title, mood, tier, and body.  
- **Tier**: Privacy level of a note: *Normal*, *Personal*, *Very Personal*.  
- **Gift**: A one-time decryption capability granted to partner for a specific note.  
- **Reveal Session**: A mutually initiated ceremony that unlocks a month’s eligible notes for reading with guidance.  
- **Title Mask**: A neutral placeholder (emoji/category) shown instead of the literal title to reduce anxiety.  
- **Safe Mode**: Temporary state disabling gifting and requests to avoid coercion during conflicts.  
- **SVK**: Shared Vault Key per relationship used to wrap per-note content keys (CKs).

---

## 3) Personas
1. **Long‑Distance Couple**: Craves asynchronous depth.  
2. **Reflective Partner**: Journals already; wants structured sharing.  
3. **Busy Couple**: Needs lightweight emotional sync.  
4. **Growth‑Seeker Couple**: Therapy/coaching users; values guided reveals.

---

## 4) End‑to‑End Scenarios
### S1: Daily Writing & Safe Visibility
- User opens app → sees prompt, mood selector → writes body, chooses title → selects tier → saves.  
- Partner sees only **title (or mask)** + mood emoji on timeline; cannot open body unless gifted or during reveal.

### S2: Gifting an Early View
- Author selects an existing note → taps **Gift** → chooses *Silent Gift* or *Notify Now* → token created with expiry.  
- Recipient opens notification, reads once; token consumed; reactions enabled.

### S3: Monthly Reveal Ceremony
- On scheduled date, both partners confirm (double‑opt‑in).  
- Guided reader shows one note at a time with reactions and reflection prompts.  
- Session ends with a summary and optional joint reflection card.

### S4: Conflict Cool‑Down
- User enables **Safe Mode (48h)** from settings → gifting & requests disabled; notifications softened.  
- After 48h, Safe Mode auto‑lifts or can be extended.

### S5: Breakup
- Relationship set to **Ended** → all unviewed gifts revoked; reveal disabled.  
- User can export **own** notes; deletion timer (30 days) begins.

---

## 5) Feature Specs & Workflows (MVP)

### 5.1 Daily Notes (Write Flow)
**Inputs**: Mood (emoji + word), Prompt (optional), Title (≤60 chars), Tier, Body (text; voice post‑MVP).  
**Behaviors**:
- Autosave locally every 3 seconds; offline-first.  
- **Title Guardrails**: On‑device linting detects highly charged or sensitive strings (pregnancy, finances, ultimatums). Suggest neutral variants or **Title Mask**.  
- **Positive Ratio Nudge**: If last 5 notes skew negative, suggest a gratitude prompt.

**Workflow**
1. Tap *New Note*.  
2. Select Mood → optional Prompt → write Body.  
3. Enter Title → Linter runs → choose Tier.  
4. Save → Encrypt and sync metadata + ciphertext.

**Acceptance Criteria**
- AC1: Save succeeds offline and syncs on reconnect.  
- AC2: Title linting fires for risky patterns and offers 2+ alternatives.  
- AC3: Tier defaults to *Personal* (configurable in settings).

---

### 5.2 Partner Title Timeline
**What’s visible**: Partner’s note **title or mask**, date, mood emoji, tier badge (without revealing tier semantics).  
**Filters**: Month, emoji mood, masked/visible.  
**Actions**: Request Gift (soft), React with emoji to **title** only (non‑intrusive).

**Acceptance Criteria**
- AC1: Titles render <1s from cached metadata.  
- AC2: Masked titles show emoji/category only.  
- AC3: Request Gift button rate‑limited (max 1 per day).

---

### 5.3 Gift a View (Capability Tokens)
**Rules**
- Giftable tiers: *Normal* (anytime), *Personal* (only during Reveal Session or with “Notify Now + confirmation”).  
- *Very Personal* is never giftable.  
- Quotas: Default 1 active gift/week (config flag).  
- **Silent Gift**: No push; appears in recipient’s Inbox.

**Security**
- Note body encrypted with CK. CK is wrapped by SVK. Gifting wraps CK to recipient’s **device public key** (one‑time).  
- Token expires after read or after *N* days (7 default).

**Workflow**
1. Author → Note → *Gift View*.  
2. Choose **Silent** or **Notify Now**; set optional message.  
3. System creates token; stores audit trail (time, device).  
4. Recipient opens → device unwraps CK → displays note → token consumed.

**Edge Cases**
- Recipient on new device: requires key restore before viewing.  
- Author revokes before read: token invalidates; recipient sees “Gift withdrawn.”

**Acceptance Criteria**
- AC1: Gifting respects quota; over‑quota returns friendly error and suggests next window.  
- AC2: Revocation works with <10s propagation.  
- AC3: Gift read is one‑time; attempting re‑open shows “Already opened.”

---

### 5.4 Reveal Session (Monthly)
**Scheduling**
- Set a monthly date during onboarding; editable with both partners’ consent.  
- Reminders 24h and 2h prior (respect DND).

**Eligibility**
- Includes notes from last cycle: *Normal* and *Personal* tiers.  
- Author can **exclude** specific notes before session lock.

**Flow**
1. Both tap **Start Reveal** (double‑opt‑in).  
2. Pre‑flight screen shows count of notes and estimated time.  
3. Reader displays **one note at a time** → reactions (💌/🤔/❤️) → optional short response.  
4. After each note: guided prompts *(What I heard; What I appreciate; One next step)*.  
5. Session summary: mood trend, top themes (on‑device), and **We Card** for the month.

**Safety**
- Pause button; Safe Mode suggestion if sentiment becomes intense.  
- No infinite scroll; pacing by design.

**Acceptance Criteria**
- AC1: Session cannot start unless both confirm within 24h window.  
- AC2: All included notes decrypt locally with no server access to bodies.  
- AC3: Completion recorded; skipped notes persist to next cycle unless excluded.

---

### 5.5 Privacy Tiers
| Tier | Visibility | Giftable | Default | Notes |
|------|------------|----------|---------|-------|
| Normal | Titles now; body at Reveal | ✅ Anytime | No | Light everyday thoughts |
| Personal | Titles now; body at Reveal | ✅ During Reveal (or Notify Now + extra confirmation) | **Yes** | Emotional reflections |
| Very Personal | Titles optional masked; body never shared | 🚫 | No | Private journal |

**Acceptance Criteria**
- AC1: “Very Personal” notes never show gift option.  
- AC2: Changing tier retroactively prompts confirmation and audit entry.

---

### 5.6 Safe Mode
**Trigger**: User‑initiated; optional 48h timer (extendable).  
**Effects**: Disable gifting and gift requests; soften notifications; block reveal start.  
**Exit**: Manual or timer expiry.

**Acceptance Criteria**
- AC1: Safe Mode banner visible to initiating user only.  
- AC2: Partner sees neutral state (e.g., “Your partner is taking quiet time”).

---

### 5.7 Relationship States & Breakup
States: **Active → Paused → Ended**.  
**Ended** behavior: revoke all unviewed tokens; disable reveal; offer export of own notes; 30‑day deletion countdown with undo for 7 days.

**Acceptance Criteria**
- AC1: Export contains only author’s notes and metadata.  
- AC2: Revocation effective immediately on state change.

---

### 5.8 Notifications
- **Tone**: Gentle; no urgency. Examples: “A new title awaits you 🌙”, “A gift has been opened 💌.”  
- **Controls**: DND window; batch digest; device‑level opt‑in.  
- **Silent Gifts**: never push; show in *Gifts Inbox*.

**Acceptance Criteria**
- AC1: Respect OS DND and in‑app quiet hours.  
- AC2: No content leakage in push payloads.

---

### 5.9 Mood Dashboard (Self Only)
- Weekly/monthly mood trend, top prompt categories.  
- Optional journaling streaks (non‑shaming).  
- No partner comparisons in MVP.

**Acceptance Criteria**
- AC1: All analytics computed on‑device from decrypted data.  
- AC2: No server storage of mood/body content.

---

## 6) Trust, Safety, & Abuse Controls
- **Coercion controls**: quotas on gifting; request‑gift rate limits; Safe Mode.  
- **Title Masks**: default on for flagged titles; user can opt‑in to see masks only.  
- **Report/Block**: Immediate relationship pause; preserve encrypted evidence (timestamps, device IDs, token events) without content.  
- **Crisis surfacing**: If prolonged distress detected locally, show resources (country‑aware links) client‑side only.  
- **Age gate 18+**.

---

## 7) Security & Encryption Model (Pragmatic E2EE)
- **Keys**: Each note has random **CK** (content key). CK encrypts body (AES‑GCM). CK is wrapped by **SVK** (per relationship). SVK is stored as `svk_enc_a` / `svk_enc_b`, each wrapped by user’s device keypair.  
- **Gifts**: Wrap CK to recipient’s current device public key; mark one‑time.  
- **Reveal**: During session, app unwraps CKs via SVK locally; server never sees plaintext.  
- **Backups**: User recovery phrase or platform KMS sealed under PIN.  
- **Rotation**: Device key rotation supported; rewrap SVK as needed.  
- **Metadata**: Only minimal metadata server‑visible (timestamps, tier label, masked/visible flag). Titles can be optionally stored as masked tokens to preserve on‑device analysis capability.

---

## 8) Data Model (Simplified)
```
users(id, email, name, device_pub, recovery_hint, created_at)
relationships(id, user_a, user_b, state, svk_enc_a, svk_enc_b, reveal_day)
notes(id, author_id, relationship_id, tier, title_hint_enc, ck_enc_svk, ciphertext, created_at)
gifts(id, note_id, to_user_id, ck_wrapped_for_device, status, expires_at, created_at)
reveal_sessions(id, relationship_id, started_by, started_at, ended_at, included_note_ids)
audits(id, subject_type, subject_id, action, actor_id, ts)
reports(id, reporter_id, relationship_id, reason_code, ts)
```

---

## 9) API Sketch (MVP)
- `POST /auth/signup`, `POST /auth/login`  
- `POST /relationships` (invite) / `POST /relationships/accept`  
- `POST /notes` (ciphertext + ck_enc_svk + title_hint_enc + tier)  
- `GET /partners/titles?month=`  
- `POST /gifts` (note_id) / `DELETE /gifts/{id}` / `POST /gifts/{id}/consume`  
- `POST /reveal-sessions` (start) / `POST /reveal-sessions/{id}/confirm` / `GET /reveal-sessions/{id}` / `POST /reveal-sessions/{id}/complete`  
- `POST /safe-mode` (start/extend/stop)  
- `POST /relationships/{id}/state` (pause/end)  
- `POST /export` / `DELETE /account`

**Headers**: Device public key hash, app version, consent tokens.

---

## 10) Edge Cases & Rules
- Title contains PII → linter suggests mask.  
- Partner requests many gifts → throttle + suggest Safe Mode tip card.  
- Reveal started but partner drops → auto‑pause and resume within 24h.  
- Device lost → recovery flow rewraps SVK after user verifies recovery phrase.  
- Timezone mismatches → reveal uses each user’s local midnight boundaries; session window = 24h.

---

## 11) Analytics (Privacy‑Preserving)
- Server counts only: notes created, gifts issued/consumed, reveals started/completed, Safe Mode toggles.  
- Client-only: mood trends, sentiment buckets, title‑lint triggers.  
- KPIs: D1/D7/D30 retention; notes/user/week; reveal completion; gift utilization; % masked titles; NPS after reveal.

---

## 12) Experiments & Growth
- **Copy tests**: landing page headlines (“Write love letters that time delivers”).  
- **Onboarding A/B**: set default tier to Personal vs Normal.  
- **Gift quota**: 1/week vs 2/week.  
- **Title mask default**: on vs off.  
- **Target segments**: long‑distance vs busy couples cohorts.

---

## 13) Content & Copy Guidelines
- No judgmental or clinical language.  
- Push examples: “A new note title awaits you 🌙”, “Your partner opened a heart‑gift 💌”.  
- Within reveal: prompts like “What did you hear?”, “What do you appreciate?”, “What’s one small next step?”

---

## 14) Performance & Reliability (NFRs)
- Titles/timeline load <1s from cache; background sync under 500ms per note.  
- Offline writes with exponential backoff sync.  
- E2EE enforced; plaintext never leaves device.  
- 99.9% uptime target for metadata endpoints.

---

## 15) Legal & Compliance
- 18+ age gate.  
- GDPR / India DPDP / CCPA hooks: data export, right to be forgotten.  
- Clear ToS around consent, gifts, and breakups.  
- Incident response playbook for abuse reports.

---

## 16) Release Plan (MVP)
**Phase 1 – Prototype (3 weeks)**: Write/Save, local crypto, timeline.  
**Phase 2 – Alpha (4 weeks)**: Gifts (silent/notify), quotas, Safe Mode, reveal skeleton.  
**Phase 3 – Beta (3 weeks)**: Guided reveal, reactions, exports, report/block.  
**Phase 4 – Launch (2 weeks)**: Polish, notifications, analytics, store assets.

---

## 17) Acceptance Test Matrix (Sampling)
| Feature | Test | Expected |
|---|---|---|
| Note Save Offline | Airplane mode; create note | Local save OK; sync on reconnect |
| Title Lint | Enter “We need to talk” | Mask suggestion appears with 2 alternatives |
| Gift Quota | Send 2 gifts in a week | Second attempt blocked; next window shown |
| Silent Gift | Send silent gift | Recipient sees in Gifts Inbox; no push |
| Reveal Start | Only one partner confirms | Session pending; expires in 24h |
| Safe Mode | Enable | Gift buttons disabled; reveal blocked |
| Breakup | End relationship | Tokens revoked; export own notes available |

---

## 18) Open Questions (Track in backlog)
- Should *Personal* be giftable outside reveal with an extra confirmation or not at all in MVP?  
- Minimum viable on‑device sentiment for guardrails (word lists vs lightweight model)?  
- Recovery UX: user‑held phrase vs OS KMS + PIN?

---

## 19) Appendices
- **Illustrative Screen List**: Onboarding → Timeline → New Note → Gift Modal → Gifts Inbox → Reveal Preflight → Reader → Summary → Settings → Safe Mode → Breakup & Export.  
- **Scalability Notes**: Partition by relationship ID; CQRS for read‑heavy timelines; object storage for ciphertext blobs.

---

**This PRD consolidates all nuances discussed: gifting (silent/notify, quotas, revocation), monthly reveals (double‑opt‑in, guided pacing, summaries), title masking & linting, Safe Mode, breakup state machine, E2EE model, consent mechanics, acceptance criteria, analytics, and copy tone.**

