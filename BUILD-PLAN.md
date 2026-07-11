# Δ-KEYSTONE — Extensive Build Plan
### Turning the protocol into a real product

*The standalone, deep version of the build plan — the piece the research workflow was assembling when it was interrupted. Written from the validated method spec + 3 worked examples.*

---

## 1. Vision & positioning

**Product in one line:** an *understand-this-in-one-block* companion that is engineered to **withhold answers and measure whether you actually understood** — the opposite of an answer-dump chatbot.

**Who it's for (in priority order):**
1. **Self-directed adult learners** hitting one hard concept they need soon (a dev learning transformers, a founder learning unit economics, a nurse learning acid-base balance). High intent, one topic, needs it to *stick*.
2. **University STEM students** stuck at a threshold concept (limits, eigenvectors, recursion) where the textbook and lectures haven't clicked.
3. **Professionals cross-training** into an adjacent domain (a PM learning ML, an engineer learning finance).

**The wedge — why now (2026):** three capabilities crossed the usefulness threshold only recently, and all three are things no textbook and no solo learner can improvise:
- On-demand generation of **surface-varied, structure-shared cases** (Phase 3).
- A running **adversarial gap-hunt** that points at *your* specific hand-waving (Phase 5).
- **Fine-grained grading of unaided transfer** on a novel item (Phase 6).

**Why not just use a chatbot?** A vanilla LLM is optimized to be *helpful now* — it dumps the answer, which raises performance-while-using and *lowers* retention (the crutch effect), and the user can't detect this. The entire product thesis is that **answer-withholding + calibration measurement** beats answer-giving on 1-week retention. That's a defensible, testable wedge, not a UI skin.

**What it is NOT:** not a content library, not a course marketplace, not a flashcard app (spacing is one phase of seven), not a homework-answer tool.

---

## 2. System architecture

Seven components behind one hard guardrail. Data flows top-to-bottom; the learner's **committed artifacts** (guesses, confidence ratings, stalls) are the state that threads through.

```
 TOPIC + learner-declared baseline
        │
        ▼
┌───────────────────────────────────────────────────────────────┐
│ [1] DECOMPOSER / PREREQUISITE-GRAPHER                          │
│  → keystone (threshold concept) + backward dependency graph    │
│  → pruned shortest chain, emitted as a persistent artifact     │
└───────────────┬───────────────────────────────────────────────┘
                ▼
┌───────────────────────────────────────────────────────────────┐
│ [2] DIAGNOSTICIAN                                             │
│  → 4–5 explain-from-memory probes on assumed-known nodes       │
│  → ROUTES: novice(worked-examples-first) vs expert(struggle)   │
│  → rewrites the must-learn chain around real stalls            │
└───────────────┬───────────────────────────────────────────────┘
                ▼
┌───────────────────────────────────────────────────────────────┐
│ [3] GAP-SETTER                                               │
│  → one inverted-U probe at first unknown node                  │
│  → LOGS: committed guess + confidence(0–10)   ← state          │
└───────────────┬───────────────────────────────────────────────┘
                ▼
┌───────────────────────────────────────────────────────────────┐
│ [4] CASE-GENERATOR  ‖  ANALOGY-SAFETY CHECKER                  │
│  → 2–3 surface-varied/structure-shared cases + non-example     │
│  → each case emitted WITH its breakpoints (where it lies)      │
│  → safety checker flags non-isomorphisms; verify vs source     │
└───────────────┬───────────────────────────────────────────────┘
                ▼
┌───────────────────────────────────────────────────────────────┐
│ [5] PROTÉGÉ / CONTRASTER                                     │
│  → canonical explanation AGAINST the logged guess + invariant  │
│  → concreteness fading: concrete → diagram → symbol            │
│  → parks rote facts/notation in the open curiosity window      │
└───────────────┬───────────────────────────────────────────────┘
                ▼
┌───────────────────────────────────────────────────────────────┐
│ [6a] GAP-HUNTER        ‖   [6b] VERIFIER (fresh context)       │
│  never fills a gap;         runs blind vs pasted source;       │
│  +1 harder probe/round      "list only factual errors"         │
│  → loop until a full round surfaces no new stall               │
│  (STRICT role separation — 6a cannot validate its own gaps)    │
└───────────────┬───────────────────────────────────────────────┘
                ▼
┌───────────────────────────────────────────────────────────────┐
│ [7] TRANSFER-AUTHOR + STEP-GRADER + SPACED-SCHEDULER          │
│  → novel-surface item; unaided grade; expanding review plan    │
└───────────────┬───────────────────────────────────────────────┘
                ▼
        [CALIBRATION METER]  confidence-delta + unaided-score over time
```

---

## 3. Prompt / model strategy per component

The governing principle: **every AI output is provisional until it survives the learner's closed-book retrieval.** Keeping it honest is the engineering, not an afterthought.

| # | Component | What the model does | How it's kept honest |
|---|---|---|---|
| 1 | Decomposer | Names the keystone; builds + prunes the dependency graph | Must run the **keystone sanity-gate**: "does grasping this reorganize the downstream?" Reject keystones that only reorganize *formalism* (the curse-of-knowledge trap). |
| 2 | Diagnostician | Generates probes, scores explain-from-memory answers, picks the track | Cannot infer baseline — must *ask*. Calibrates to prior knowledge, **never "learning style"** (a myth; hard-blocked from the prompt vocabulary). |
| 3 | Gap-setter | One probe pitched just past the edge (inverted-U) | **Answer-withholding is product logic**, not a polite request — the UI physically gates the reveal behind a submitted guess. |
| 4 | Case-gen + safety | Surface-varied cases + a non-example varying one feature | Must emit breakpoints *with* each case. A **separate** safety pass flags non-isomorphisms (the "marginal cost = derivative" trap). Cite-or-abstain; cross-check vs a retrieved source. |
| 5 | Protégé/Contraster | Correction *against the learner's logged attempt*; concreteness fading | Reveal ≤4 interacting elements; strip seductive detail (coherence principle); end on the bare symbol. |
| 6a | Gap-hunter | Points at the exact hand-wave, asks one harder why, escalates probe class | **Never fills a gap** (would re-introduce the crutch). Cannot mark its own hallucinated gap as resolved. |
| 6b | Verifier | Blind factual check in a **fresh context**, source pasted | Isolated context = can't be primed by the tutoring dialogue; "list errors, do not teach." This is the cleanest anti-hallucination guard in the system. |
| 7 | Transfer/scheduler | Novel-surface item, fine-grained unaided grade, expanding schedule | Grades **unaided work only**; schedule spaces at ~10–20% of the target retention horizon; every review is retrieval-then-check, never reread. |

**Model tiering (cost control):** cheap/fast model for scheduling, probe formatting, and the verifier's mechanical error-listing; strongest model for the decomposer (keystone choice is high-leverage), the case-generator + safety checker (misconception risk), and the gap-hunter (needs to genuinely find the load-bearing hand-wave).

---

## 4. MVP scope — ruthlessly minimal

Ship the **thinnest thing that tests the core hypothesis**: does answer-withholding + a transfer test beat a normal chatbot on next-day retention?

**In the MVP:** text-only, single topic, four phases — **0 (keystone) → 2 (predict) → 5 (gap-hunt) → 6 (transfer)** — with confidence logging and one hard-gated "submit your guess before you see anything."

**Explicitly deferred:** adaptive novice/expert routing, generated diagrams, the case-generator, the spaced scheduler, the calibration dashboard, the authored graph library.

**The one metric the MVP must move:** *% of users who pass an unaided novel-surface item they demonstrably failed at the start of the session.* If that doesn't beat a control, nothing else matters.

**The one UX risk the MVP must de-risk:** does answer-withholding **infuriate** people, or do they feel the payoff? Instrument rage-quits at the "submit a guess first" gate.

---

## 5. Phased roadmap

| Phase | Milestone | Ships | Success gate |
|---|---|---|---|
| **0 — Prototype** | 4-phase MVP on 3 hand-curated topics | withhold-gate, guess+confidence log, transfer test | Users pass a novel item they'd have failed; rage-quit at the gate < threshold |
| **1 — Honest core** | Full loop, single session | Diagnostician routing, case-gen + analogy-safety, fresh-context verifier | Measured misconception rate from cases below a ceiling; routing picks the right track |
| **2 — Retention engine** | Multi-day | spaced scheduler, calibration meter dashboard, diagrams | 1-week retention beats vanilla-chatbot baseline in a controlled test |
| **3 — Scale content** | Breadth | authored prerequisite-graph library for high-demand domains + human review pipeline | Coverage of top-N requested topics with vetted keystones |
| **N — Depth** | Mastery | multi-session tracking, teacher/curriculum mode, far-transfer practice packs | Sustained retention + demonstrated near-transfer across sessions |

---

## 6. Content & knowledge pipeline

Prerequisite graphs and case quality are the moat and the risk.

- **Generation:** the decomposer proposes the graph + keystone live; for high-traffic topics these are **cached and human-reviewed** into a vetted library so every learner on "eigenvectors" gets a quality-checked keystone rather than a fresh gamble.
- **Case vetting:** generated Phase-3 cases run through the analogy-safety checker *and* a retrieval-augmented source check before they're shown; flagged non-isomorphisms are surfaced to the learner as breakpoints, never hidden.
- **Golden misconception set:** curate, per topic, the known confident-wrong answers (calculus: "instant speed = 0/0"; central banking: "higher rates = less money circulating"; entanglement: "measurement sends a signal"). The gap-setter targets these; the contraster is pre-loaded to hypercorrect them.
- **Feedback loop:** log which keystones/cases actually produced transfer passes; demote the ones that don't.

---

## 7. Evaluation — proving people understand *faster*

This is the section most learning apps skip, so it's the differentiator.

**Primary outcome:** unaided **pre/post transfer test** on novel-surface items. Pre-test at session start (establishes they couldn't do it), post-test at end + at 1 week (establishes durable understanding, not momentary fluency).

**Secondary metrics:**
- **Calibration error** = |confidence − correctness|, tracked across Phases 2→5→6. A *healthy* signal is the Phase-5 confidence **drop** as the illusion deflates. Improving calibration is itself an outcome.
- **Time-to-unaided-recall** of the causal chain — *not* minutes-in-app, lessons-completed, or streaks (vanity metrics that reward the fluency illusion).
- **Retention curve** at 24h / 1 week / 1 month via blank-page recall.

**Controlled study design:**
- 3 arms: (A) Δ-KEYSTONE, (B) vanilla answer-giving LLM tutor, (C) textbook/passive reading. Same topics, matched time-on-task.
- Randomize learners; blind the graders of the transfer tests.
- **Primary hypothesis:** Arm A beats Arm B on **1-week** unaided transfer (the crutch effect predicts B wins *during* use and loses *after*).
- Powered for a ~0.3–0.5 SD effect (the honest expected size), not an inflated 2-sigma.

**Anti-gaming:** detect users who paste the AI's own words back into the explain phase; the fresh-surface transfer test is the backstop that can't be gamed by memorizing the session's phrasing.

---

## 8. Risks & mitigations

| Risk | Why it bites | Mitigation |
|---|---|---|
| **Hallucinated facts** in cases/explanations | Installs confident-wrong knowledge; user can't detect | Cite-or-abstain; fresh-context verifier pass; vetted library for popular topics |
| **Misleading (non-isomorphic) analogies** | A vivid wrong analogy sticks for years (the "marginal cost" trap) | Analogy-safety checker emits breakpoints *with* every case; non-examples that vary one feature |
| **Over-reliance / metacognitive laziness** | The crutch effect — performance-while-using collapses on removal, undetectably | Hard answer-withholding gate; unaided transfer as the *only* pass criterion |
| **Motivation drop-off** | Struggle-first feels worse than being told; users quit at the gate | Engineer the information-gap (curiosity pull); make the confidence-drop legible as *progress*; keep blocks to one topic |
| **Cheating the checks** | Pasting AI words back fakes understanding | Fresh-surface transfer test; detect verbatim echo |
| **Overclaimed speed** | Hours ≠ mastery; far transfer won't happen | Product states scope honestly: runnable model + gap map, not expertise; far transfer needs in-context practice |
| **Wrong keystone** | Optimizes the whole session toward the wrong target | Mandatory keystone sanity-gate; human review for library topics |

---

## 9. Open research questions worth a real study

1. Does enforced **answer-withholding** beat a vanilla LLM tutor on 1-week retention — by how much, and for whom (novices vs. those with schemas)?
2. Can an LLM **reliably detect its own non-isomorphic analogies**, or is a separate verifier structurally required?
3. What is the real effect size of the **"correction inside the curiosity window"** spillover when the window is *engineered* by an AI rather than occurring naturally?
4. For **fuzzy, no-DAG domains**, does "5–9 chunks + connecting mechanism" scaffold as well as a true prerequisite chain?
5. How much does the **Phase-2 confidence rating itself** (vs. merely guessing) contribute to hypercorrection?
6. What's the **optimal probe difficulty** (the inverted-U peak) and can it be tuned per-learner from their diagnostic answers?
