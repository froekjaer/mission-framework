# Mission Framework — HANDOVER LOCK / OVERDRAGELSESLOG

> **MANDATORY SHARED STATE / OBLIGATORISK FÆLLES TILSTAND**
>
> Read `00_START_HERE.md` first. Then read this file completely before doing project work.
>
> Læs `00_START_HERE.md` først. Læs derefter denne fil helt, før der udføres projektarbejde.
>
> This file was missing until 11 December 2026. That was a mistake: the framework described mission lifecycle and handover in principle, but had no shared continuity record of its own. An independent review (reviews/z-ai/INDEPENDENT-EXAMINATION-v1.md, point 15) had already flagged the gap: "Real missions end, hand over, or are abandoned. How is continuity maintained across mission boundaries?"
>
> Denne fil manglede indtil 11. december 2026. Det var en fejl: frameworket beskrev missionens livscyklus og overdragelse i princippet, men havde ingen fælles kontinuitetslog. Et uafhængigt review havde allerede påpeget hullet.

---

## 1. Purpose / Formål

**EN:** This file is the shared continuity, coordination, and handover record for all humans and AI systems working on Mission Framework. It exists so that no important project state depends on one person's memory, one AI conversation, or one model's private context. It is the single place where current state, active work, decisions, open questions, risks, and next actions are recorded — in both directions, across repositories, under the cross-repository governance propagation rules (OP-001 Step 7, PR #13).

**DA:** Denne fil er den fælles kontinuitets-, koordinerings- og overdragelseslog for alle mennesker og AI-systemer, der arbejder på Mission Framework. Formålet er, at vigtig projekttilstand aldrig må afhænge af én persons hukommelse, én AI-samtale eller én models private kontekst. Det er det ene sted, hvor aktuel tilstand, aktivt arbejde, beslutninger, åbne spørgsmål, risici og næste handlinger registreres — på tværs af repositories, under reglerne for cross-repository governance propagation (OP-001 Step 7, PR #13).

---

## 2. Non-negotiable workflow / Obligatorisk arbejdsgang

### Before work / Før arbejdet

1. Read / Læs `00_START_HERE.md`.
2. Read this entire file / Læs hele denne fil.
3. Inspect current repository state and relevant documents / Kontrollér repository'ets aktuelle tilstand og relevante dokumenter.
4. Check active work, decisions, assumptions, open questions, risks, and conflicts below / Kontrollér aktivt arbejde, beslutninger, antagelser, åbne spørgsmål, risici og konflikter nedenfor.
5. If the work affects another repository (for example `mission-resilience`, `mission-pa`, `mission-platform`, TimeLapse Pro), read that repository's handover file too, and assess propagation impact in both directions. A bare "N/A" is not allowed in a visible preamble record.

### During work / Under arbejdet

- Do not overwrite another contributor's active work without reconciling it first. / Overskriv ikke en anden bidragyders aktive arbejde uden først at afstemme det.
- Record material uncertainty and contradictions rather than silently resolving them by assumption. / Registrér væsentlig usikkerhed og modstrid frem for stiltiende at løse dem gennem antagelser.
- Reality outranks agreement; verified current state outranks memory. / Virkeligheden vejer tungere end enighed; verificeret aktuel tilstand vejer tungere end hukommelse.
- **AI MAY support research, drafting, analysis, testing, and review. AI SHALL NOT be treated as the accountable approver.** Material AI-generated or AI-assisted content SHALL be checked by a human for accuracy, provenance, confidentiality, bias, omissions, and fabricated evidence. Human accountability is preserved. / AI må understøtte research, udkast, analyse, test og review. AI må IKKE behandles som ansvarlig godkender.
- One logical change per commit. Explain *why*, not only *what*. / Én logisk ændring pr. commit. Forklar *hvorfor*, ikke kun *hvad*.
- **SHALL / Must** = mandatory. **SHOULD** = recommended default; deviation requires explicit justification. **MAY** = optional. Normative definitions belong in `GLOSSARY.md`; do not silently redefine them elsewhere.

### After material work / Efter væsentligt arbejde

Update this file with the changed project state, including relevant decisions, assumptions, unresolved questions, risks, dependencies, and next actions. Include enough information for a new human or AI contributor to continue without access to your private context. Add new entries at the top of section 9. Do not erase history merely because a decision changes; record the superseding decision and why.

Opdatér denne fil med den ændrede projekttilstand, herunder relevante beslutninger, antagelser, uafklarede spørgsmål, risici, afhængigheder og næste handlinger. Medtag nok information til, at en ny menneskelig eller AI-bidragyder kan fortsætte uden adgang til din private kontekst. Tilføj nye poster øverst i afsnit 9. Slet ikke historik alene fordi en beslutning ændres; registrér den nye beslutning og hvorfor den erstatter den tidligere.

Material changes also require: a documented proposal or PR, review proportionate to impact and risk, resolution or explicit acceptance of blocking findings, a recorded decision and rationale, and an identifiable accountable person. Critical and Major findings block approval unless an authorised decision-maker explicitly accepts the residual risk and records the rationale. Decision authority: Peter Froekjaer. No authority is assigned to an AI participant.

---

## 3. Project state / Projektstatus

**Last updated / Senest opdateret:** 2026-12-11

**Repository:** `froekjaer/mission-framework`

**Current phase / Aktuel fase:** Alpha (v0.9 Alpha), preparing for independent AI review. Foundation established; governance propagation (OP-001 Step 7) in progress.

**Main HEAD at time of writing:** `9a1a4543` (16 September 2026, PR #13: "Extend OP-001 Step 7 and Framework Findings for cross-repository governance propagation")

### Confirmed decisions / Bekræftede beslutninger

- Mission Framework is a Living Body of Knowledge: it connects fragmented knowledge rather than replacing it. Core idea: **Trust by Design**.
- The canonical Mission Loop is: Reality → Need/Opportunity/Obligation/Condition → Mission → Objective → Capability and Action → Observation → Evidence → Claim and Knowledge → Decision → Action → Outcome → Learning → Reality.
- Three tracks: Standards (approved normative content), Research (evidence, hypotheses, material under evaluation), Build (repository structure, templates, tools, examples, release assets).
- Governance principles: Openness, Traceability, Evidence-based decision making, Engineering discipline, Proportionality, Human accountability, Continuous improvement.
- Evidence must have provenance and integrity information. Original Evidence is preserved as immutable or append-only; corrections and interpretations are recorded as new, linked records.
- Unknown values must remain unknown rather than being fabricated or silently converted to certainty.
- Trust is justified confidence, not binary: states Unknown, Observed, Verified, Corroborated, Trusted, Highly Trusted — always with context, criteria, evidence, and date. Architectural test: "Does this increase or decrease justified trust?"
- Mission Intelligence separates intelligence from decision authority. It does not remove human accountability for consequential choices.
- The framework must never depend completely on one founder, steward, organisation, sponsor, technology, or one AI system.
- Licence: Apache License 2.0.
- Cross-repository governance propagation (OP-001 Step 7): a consequential governance, architecture, capability, or operations decision SHALL be assessed for impact on relevant authoritative and derived artefacts across participating repositories and publications, in both directions. Derived artefacts must not become competing sources of truth. Propagation is not blind copying — only the generic principle travels, not implementation-specific mechanics. Completion requires verified impact, a substantiated negative conclusion, or an explicitly registered gap with owner and disposition. "Status: Accepted" is not the same as closed — propagation status is stated separately.
- This handover file is mandatory shared state for Mission Framework, created 11 December 2026 on branch `docs/handover-lock-v0.1` (see section 9). It mirrors the handover protocol already in use in `froekjaer/mission-resilience` (`HANDOVER_LOCK.md`).

---

## 4. Active work / Aktivt arbejde

| Owner / Ejer | Work / Arbejde | Status | Started / Startet | Notes / Noter |
|---|---|---|---|---|
| Muse + Peter | Create `HANDOVER_LOCK.md` for Mission Framework and reference it in `00_START_HERE.md` | In review (PR, not merged) | 2026-12-11 | Branch `docs/handover-lock-v0.1`, from main `9a1a4543`. Human review/merge required; AI is not the approver. |
| Muse | Read `mission-pa` (all branches) and `mission-framework` (all branches, remaining unread parts) | Active / Aktiv | 2026-12-11 | Framework reading was interrupted by GitHub HTTP 429 rate limit on 10 Dec 2026; 13 of 15 branches and `docs/` not yet read in full. Re-read sequentially after the limit resets. Mission-pa report still pending at time of writing. |
| Peter + ChatGPT | SSH access to the new VPS for Mission Resilience, made for Muse | Pending / Afventer | 2026-12-10 | VPS created 10 Dec 2026. Mission Resilience is to live on the VPS in parallel with `mission-pa`. No VPS changes until SSH access is ready and the handover files have been read. |
| Muse + Peter | Mission Resilience VPS plan: baseline, keep-alive scripts, API AI (Model B), possible local AI | Proposed, not started | 2026-12-10 | Deploy from `feature/resilient-core-v0.2` / `research/recovery-prioritization-pass-01`, not from `main` (26 Sep 2026). Needs VPS provider/OS/size, SSH access, and AI-API preference before building. |

---

## 5. Open questions / Åbne spørgsmål

- Which of the 15 framework branches (beyond `main`) contain material that should propagate to `mission-resilience` and `mission-pa`, and vice versa? The branch contents were not fully read on 10 Dec 2026 (rate limit).
- Where exactly do `mission-resilience` and `mission-pa` sit in the framework's programme structure? Search for those repositories in the framework failed with HTTP 429 and is not yet verified.
- How is handover maintained across mission boundaries in general — the gap flagged in the independent examination (point 15)? This file answers it for Mission Framework itself; the cross-mission mechanism still needs a decision.
- What is the concrete parallel-running arrangement on the VPS for Mission Resilience and `mission-pa` (ports, services, databases, resources)? Awaiting the `mission-pa` reading.
- Which AI API (Model B) and which local model, if any, will run the Mission Resilience system on the VPS? Awaiting Peter's choice and VPS specifications.

---

## 6. Known assumptions / Kendte antagelser

These are assumptions, not verified requirements. Challenge them when evidence or project goals warrant it.

- The handover protocol from `mission-resilience` transfers to Mission Framework without changing its meaning; only the repository-specific state differs.
- The 15 branches listed on 10 Dec 2026 are still the current branch set; branch contents may have changed since.
- `mission-pa` is a sister repository in the same `froekjaer/mission-*` family and shares the framework's governance; the precise relation is not yet verified in the framework's own documents.

---

## 7. Risks and contradictions / Risici og modstrid

- **Stale shared state:** This file only works if contributors read and maintain it. It was missing until 11 Dec 2026, which is itself evidence of that risk.
- **Competing sources of truth:** Derived artefacts in `mission-resilience`, `mission-pa`, and publications must not drift into competing truths. Propagation status must be tracked separately from acceptance status.
- **AI accountability gap:** AI systems (Muse, ChatGPT, and others) collaborate on these repositories. None of them is the accountable approver. Human review and merge are required for material changes.
- **Rate-limit / access gaps:** GitHub HTTP 429 interrupted the full branch reading on 10 Dec 2026. Unread branches must not be treated as read.
- **Language drift:** Danish and English documentation can diverge; material changes must propagate to both.

---

## 8. Next actions / Næste handlinger

1. Human review and merge of this handover file (PR from `docs/handover-lock-v0.1` to `main`).
2. Finish reading all 15 framework branches and `docs/` sequentially after the rate limit resets; record the results in this file.
3. Finish reading `mission-pa` (all branches); record what parallel running on the VPS concretely requires.
4. Assess propagation impact of this handover file on `mission-resilience` and `mission-pa` (OP-001 Step 7) and record the outcome here — verified impact, substantiated negative conclusion, or registered gap with owner.
5. Once SSH access to the VPS is ready, read both handover files again before any VPS or repository change, and update them afterwards.

---

## 9. Handover entries / Overdragelsesposter

Add new entries at the top. Do not erase history merely because a decision changes; record the superseding decision and why. / Tilføj nye poster øverst. Slet ikke historik alene fordi en beslutning ændres; registrér den nye beslutning og hvorfor den erstatter den tidligere.

### 2026-12-19 — Proposed behavioural profile: curiosity, wonder, initiative and persistence

**Contributor / Bidragyder:** ChatGPT (draft); Peter Froekjaer (accountable reviewer).

**Changed / Ændret:** Proposed version 1.2 of the existing behavioural preamble, retaining all prior principles and adding observable behaviours for consequential unasked questions, surprising/missing evidence, authorised next steps and bounded alternative investigation. High defaults for active missions are proposed, not model sampling settings or authority grants. The compact loader is updated in the same proposal.

**Evidence / Evidens:** Mission PA task `911bec7b-5344-4368-9a89-8dbd42c47223` records task revisions missed by polling, claimed status without execution proof, and synthetic versus real provider wake tests. These are examples motivating the proposal; no assertion that the production implementation is complete.

**State / Tilstand:** Draft branch `docs/curiosity-and-wonder-v1.2`, pending accountable review; no main merge or production change.

**OP-001 Step 7:** Relevant downstream scope includes Mission PA, Mission Resilience, agent custom-instruction loaders and framework publications. Assessment and propagation remain an unresolved work-track under the same Mission PA task (Muse coordination, Peter accountable); identify authoritative dependent copies, review operational acceptance examples and update only after framework approval. No claim that all branches or copies have been reconciled.

**Next / Næste:** Review proposed defaults and boundaries, independently assess against existing governance and real agent behaviour, then propagate approved revision. Hold all existing security, budget and production gates.

### 2026-12-11 — HANDOVER_LOCK.md created for Mission Framework

**Contributor / Bidragyder:** Muse + Peter Froekjaer (decision authority)

**Changed / Ændret:**
- Created `HANDOVER_LOCK.md` in `froekjaer/mission-framework` on branch `docs/handover-lock-v0.1` (from main `9a1a4543`). The file was missing since the repository's founding — a mistake acknowledged by Peter on 11 Dec 2026.
- Added the handover file to the reading order in `00_START_HERE.md` (read first, then this file completely, before project work).
- Modelled on the handover protocol already in use in `froekjaer/mission-resilience`, adapted to Mission Framework: governance rules (SHALL/SHOULD/MAY, human accountability, one logical change per commit, evidence and provenance), cross-repository propagation (OP-001 Step 7), and the framework's own confirmed decisions.
- Recorded current state as known on 11 Dec 2026, including the incomplete branch reading (GitHub HTTP 429, 10 Dec 2026), the pending `mission-pa` reading, the pending VPS SSH access, and the proposed Mission Resilience VPS plan.

**State / Tilstand:** Branch only; PR open for human review. Nothing merged to main. This entry is part of the branch proposal, not authoritative project state until merged.

**Next / Næste:** Human review and merge; finish the branch readings; assess propagation to `mission-resilience` and `mission-pa`.
