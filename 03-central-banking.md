# Running Δ-KEYSTONE on: *How Central Banks Set Interest Rates & Why It Moves Inflation/Employment*

**Content type:** causal/mechanistic system with feedback loops → **full loop, Phase 5 at full power.** This is not a rote-fact domain, so the gap-hunter engine is the centerpiece, not spaced flashcards.

**Learner profile assumed for this walkthrough (from Phase 1 below):** a numerate general adult who knows what inflation *is* and what a loan *is*, has heard "the Fed raised rates," but has never traced *what physically changes* or *why it works*. Holds relevant everyday schemas → **struggle-first track**, not novice worked-examples track.

I'll mark every phase with the **wall-clock**, the **AI role**, the **understanding-check that gates exit**, and — because the request is to prove it isn't hand-wavy — I'll show the *actual artifacts* the protocol produces, not descriptions of them.

---

## Phase 0 — Scope the arch → prune to the keystone *(25 min)*

**AI role:** Graph-builder. **Prompt fired:** *"What single threshold concept in central-bank interest-rate policy, once grasped, reorganizes most of the rest? Then give me the backward dependency graph down to what a general adult already knows, and the shortest load-bearing chain."*

### The keystone it returns (and I sanity-gate)

> **KEYSTONE:** *Monetary policy is the central bank moving **one intertemporal price** — the short-term **real** interest rate — to steer **aggregate demand** toward the economy's **supply ceiling**. Inflation and employment are simply what happens when demand meets (or falls short of) that ceiling. Everything else — the yield curve, credit, the exchange rate, asset prices, expectations — is just **how that single nudge propagates**, and it propagates **with long and variable lags.***

**Gateway concept inside it:** *interest rate = the price of spending **now** vs. **later**.* This is the threshold: it re-files "interest rate" from *"a fee a bank charges"* to *"the economy-wide dial on the timing of spending."* Until that flips, none of the transmission story lands.

### The actual backward dependency graph

```
                         ┌─────────────────────────────────────────┐
                         │  KEYSTONE: real policy rate → AD vs.     │
                         │  supply ceiling → inflation & employment │
                         └───────────────────┬─────────────────────┘
                 ┌───────────────────┬────────┴────────┬──────────────────┐
                 ▼                   ▼                 ▼                  ▼
        [E] Output gap:      [C] Transmission:  [D] Aggregate      [G] Expectations
        actual vs. potential  overnight rate →   demand = C+I+NX    & credibility
        output; Phillips      whole yield curve   moves w/ rates    feed into actual
        intuition             → borrowing costs                     inflation
                 │                   │                                   │
                 ▼                   ▼                                   ▼
        [E1] "supply ceiling"  [C1] yield curve = [F] REAL vs NOMINAL   [H] LAGS:
        = max non-inflationary  expected path of   rate (Fisher):        ~12–24 months,
        output (tight labor →   short rates + term  what drives spending  "long & variable"
        wage/price pressure)    premium             is nominal − Eπ
                                     │
                                     ▼
                              [B] Policy rate = the OVERNIGHT
                              INTERBANK rate the CB *targets*
                              (NOT the mortgage rate it "sets")
                                     │
                        ┌────────────┴────────────┐
                        ▼                          ▼
                 [B2] banks hold reserves    [B3] CB steers the rate by
                 at the CB & lend them        controlling price/supply of
                 overnight to each other      reserves (IORB & ON RRP today;
                                              open-market ops in the old regime)
                        │                          │
                        ▼                          ▼
             ┌──────────────────────────────────────────────┐
             │  GENERAL-ADULT BEDROCK (recursion stops here) │
             │  • interest = price of borrowing/saving  [B1] │
             │  • inflation = sustained rise in prices  [A]  │
             │  • a bank takes deposits & makes loans        │
             └──────────────────────────────────────────────┘
```

### The pruned shortest chain (the external artifact I keep visible all session)

> **1.** interest rate = intertemporal price (I own this) →
> **2.** **real vs. nominal** rate — Fisher: what drives spending is `nominal − expected inflation` →
> **3.** the "policy rate" is the **overnight interbank rate** the CB steers by controlling reserves →
> **4.** **transmission**: overnight rate → *expected path of short rates* → whole yield curve & all borrowing costs / FX / asset prices →
> **5.** those costs move **aggregate demand** →
> **6.** demand vs. **supply ceiling** = the **output gap** → inflation & employment (Phillips) →
> **7.** wrap the loop in **expectations/credibility** and **lags** (the feedback that makes it a *system*, not a lever).

**What got pruned as decoration (not load-bearing for the keystone):** the alphabet soup of specific tools (discount window, standing repo facility, TGA), the institutional history of the FOMC, money-supply aggregates M1/M2, the money multiplier (actively *misleading* in the modern regime), Bretton Woods. All parked or dropped.

**Understanding-check (gate):** *Does grasping the keystone actually reorganize the downstream material?* ✅ Test: pick a random downstream fact — "quantitative easing." Does it slot onto the arch? Yes: QE is *node 4 (transmission) run through a different channel when node 3's overnight lever hits its floor.* The keystone reorganizes it. Gate passed. (A **wrong** keystone — e.g., "the money supply" — would have optimized the whole path toward the money-multiplier story, which is broken in an ample-reserves regime. Rejected deliberately.)

---

## Phase 1 — Calibrate baseline → route the track *(15 min)*

**AI role:** Diagnostician. It fires 5 explain-from-memory diagnostics against nodes the graph *assumes* I own. My unaided answers — **not the AI's ordering** — set the sequence.

| Diagnostic probe (explain aloud, no notes) | My unaided answer | Verdict |
|---|---|---|
| "What is inflation?" | "Prices rising across the board, money buys less." | ✅ own — node A bedrock |
| "When the Fed 'raises rates,' *which* rate does it literally change?" | "…the interest rate? On loans? I actually don't know *which* one." | ❌ **stall** → node B into must-learn |
| "Nominal vs. real interest rate — difference?" | "Real is… adjusted for inflation somehow. Can't say why it'd matter for the *decision* to spend." | ⚠️ **partial stall** → node F into must-learn (this is the *hidden hard step*) |
| "What's a yield curve?" | "Long rates vs. short rates on a graph. No idea what links them." | ❌ stall → node C1 into must-learn |
| "Why can't high demand just be met with more production?" | "…the economy has some max? Not sure what sets it." | ⚠️ partial → node E (supply ceiling) into must-learn |

**Routing decision:** I hold everyday schemas (spending, borrowing, saving-vs-consuming) → **struggle-first track confirmed.** I am *not* a schema-less novice, so productive failure will help, not overload. **But** node F (real vs. nominal) is flagged: the AI, sharing the *curse of knowledge*, initially wanted to open with the Taylor-rule formula — the formal/symbolic on-ramp. My stall-map overrides it: **the intertemporal-price intuition goes first; the symbol comes last** (concreteness fading, Phase 4).

**Understanding-check (gate):** the sequence is now driven by *my* stall-points (B, F, C1, E), not the AI's expert-blind ordering. ✅

---

## Phase 2 — Predict: open the gap, commit a guess *(15 min)*

**AI role:** Gap-setter. It poses **one** surprising, concrete probe pitched just past node B (my first stall), designed to trip the exact misconception novices carry:

> **THE PROBE.** *"In mid-2022 US inflation was ~9% and the Fed's target rate was near 0%. The Fed then raised its target to ~5%. Two things to answer, fully, before you look anything up:*
> *(a) The Fed does **not** set the rate on your mortgage, your car loan, or any company's bond. So **what, literally, did it change**?*
> *(b) Trace the full chain by which that change is supposed to pull 9% inflation down. Rate your confidence 0–10."*

**My committed answer (logged verbatim — this is the teaching-signal generator):**

> *(a) "It changed… the base rate that all other rates are built on top of? Not sure of the mechanism."*
> *(b) "Higher rates make borrowing more expensive, so there's **less money circulating** in the economy, and less money chasing goods means prices stop rising."*
> **Confidence: 7/10.**

**Two errors are now on record, and I don't yet know they're errors** — which is the point:
1. "**Less money circulating**" — the quantity-of-money folk model. (Wrong lever.)
2. No mention of **real** rate, **expectations**, **demand vs. capacity**, or **lags** — the four things that actually run the machine.

**Mechanism note:** the 7/10 is high → this primes the **hypercorrection effect** (confident errors, once corrected, are the *stickiest* fixes). The gap is now open (Loewenstein); the reveal is being withheld precisely so it lands as a *surprise* (prediction-error/Schultz), not a smooth confirmation.

**Understanding-check:** confidence `7/10` logged for the Phase-5 delta. ✅ Nothing explained yet.

---

## Phase 3 — Contrast: extract the invariant from varied cases *(30 min)*

**AI role:** Case generator + breakdown pre-marker. **Prompt:** *"Give me 2–3 cases that share the deep structure but differ completely on the surface. Pre-mark where each lies. Add one minimally-different non-example varying exactly one critical feature."* Then I answer, **in writing, before any canonical statement:** *"What is the same underneath all of these?"*

### The cases (surface-varied, structure-shared)

| | Surface story | What visibly happened | Deep structure (hidden) |
|---|---|---|---|
| **Case 1** | **Volcker, US, 1979–82.** Fed funds pushed to ~19%. | Inflation fell ~13% → ~3–4%; **unemployment hit ~10.8%.** | Real rate driven *far above* neutral → demand collapses → inflation falls → **employment is the bill.** |
| **Case 2** | **Small open economy hikes** (e.g. an inflation-targeting central bank raising to defend the currency). | Currency **appreciates**; imports cheaper, exports fall. | *Same* real-rate rise, but it bites through the **exchange-rate channel** instead of domestic credit. |
| **Case 3** | **Pure forward guidance / credibility.** CB **announces** a credible path; the actual rate barely moves. | Long rates and behavior shift on the *announcement*. | The lever is the **expected future path of the real rate**, not today's rate — expectations do the work. |

### The one critical-feature non-example (Marton contrast)

> **NON-EXAMPLE:** A country in a **currency union / dollarized regime** (no monetary sovereignty) facing the same inflation. It **cannot independently set its intertemporal price** — the one critical feature (control of the domestic real rate) is removed. Result: the whole mechanism *fails to fire*. This makes "control of the real rate" **discernible** by its absence — you now *see* the load-bearing variable because a case varies exactly it.

### Pre-marked breakpoints (where each analogy/case LIES) — forced before I internalize anything

- **Case 1 lie:** the tidy "19% → inflation down" hides that most of the effect ran through *expectations* re-anchoring once the Fed proved it would tolerate a recession — not through the rate number alone. **Complementary case added** (Case 3) to cover exactly this distortion.
- **Case 2 lie:** presents the FX channel as if it's *the* mechanism; for a large closed-ish economy (US) it's minor. Surface feature "channel" is **irrelevant** to the invariant.
- **Case 3 lie:** makes it look like talk is free. It isn't — guidance only works with *accumulated credibility*; a CB that has cried wolf gets no traction.

### My written invariant (produced BEFORE the canonical statement)

> **A:B :: X:Y —** `Volcker's real rate : US aggregate demand :: the open economy's real rate : its aggregate demand :: the announced future real rate : expected demand.`
>
> **The invariant:** *raising the **real** policy rate **relative to the neutral rate** lowers desired **current** spending relative to the economy's **supply capacity**, which cools inflation — at a temporary **employment cost** (the "sacrifice").*
>
> **Surface features that are IRRELEVANT:** the numeric rate level (19% vs. 5% vs. an announcement), the country, and *which channel* (credit / FX / asset-price / expectations) dominates.

**Understanding-check (gate):** invariant written *before* any reveal ✅. **Cases verified against a trusted source** (Volcker-era Fed funds & unemployment figures, Turkey figures used later — cross-checked, not taken on the AI's word) ✅. Note this already **contradicts my Phase-2 guess**: the invariant is about *real rate vs. neutral → demand vs. capacity*, not "less money circulating." I don't correct yet — that's Phase 4's job.

---

## Phase 4 — Consolidate at the curiosity peak *(30 min)*

**AI role:** Protégé + contraster. Only *now* the canonical explanation — and it is **required to contrast my logged Phase-2 guess and my Phase-3 invariant against the correct structure**, not deliver a generic lecture. Presented **concrete → diagram → symbol.**

### The correction, aimed at *my specific attempt*

> *"Here is exactly where your attempt broke. You said higher rates mean **'less money circulating.'** That's the wrong lever — banks create credit endogenously; the Fed isn't vacuuming up cash. What actually changed (your part (a)): the Fed raised the **administered rates on bank reserves** (IORB, and the ON RRP floor). No bank will lend reserves overnight for less than it can earn risk-free at the Fed, so the whole **overnight interbank rate** is dragged up to ~5%. That's the *only* thing it literally sets.*
>
> *Your invariant in Phase 3 was **right** and your Phase-2 guess was **wrong** for one reason: the mechanism isn't quantity of money, it's **the real price of spending now.** Raising the nominal rate above expected inflation makes the **real** rate positive and above neutral → saving beats spending, credit-financed purchases (homes, cars, capex) get pricier → **aggregate demand falls** → with supply capacity roughly fixed in the short run, the **output gap** goes negative → wage and price pressure eases → inflation falls. Employment falls too — that's not a side effect, it's the *same* channel."*

### The one clean diagram (labels *on* the parts — spatial contiguity)

```
        CENTRAL BANK
        sets administered rates (IORB / ON RRP)
             │
             ▼  drags up the
        OVERNIGHT INTERBANK RATE  ◄── the ONLY rate it literally sets
             │
             ▼  via expected FUTURE path (yield curve)
   ┌─────────┴───────── TRANSMISSION (parallel channels) ──────────┐
   ▼            ▼                ▼                 ▼                 ▼
 loan/       bond            exchange          asset            EXPECTATIONS
 mortgage    yields          rate              prices           (credibility)
 rates                                         (wealth)              │
   └────────────┬───────────────┴──────────────┘                    │
                ▼                                                    │
        AGGREGATE DEMAND (spend-now vs. later)  ◄────────────────────┘
                │
                ▼   compared against
        SUPPLY CEILING (potential output)
                │
                ▼   the gap between them =
        OUTPUT GAP ──► INFLATION  &  EMPLOYMENT
                ▲                                    │
                └──────── LAGS: 12–24 months ────────┘
             (you act on a FORECAST, not today's reading)
```

### Concrete → diagram → **bare symbol** (ending on the symbol)

- **Neutral rate** `r*` — the real rate at which demand = capacity and inflation is stable. Policy is **contractionary if `r > r*`**, expansionary if `r < r*`.
- **Fisher:** `r = i − Eπ` (real = nominal − expected inflation).
- **Taylor principle:** to actually *tighten*, raise the nominal rate **more than one-for-one** with inflation, so `r` rises. *(This retroactively explains why "0% while inflation is 9%" was wildly loose: `r = 0 − 9 = −9%`, deeply below `r*`.)*
- **Expectations-augmented Phillips:** `π = Eπ − β·(unemployment gap) + supply shocks.`

### Park the dry/rote facts HERE (curiosity-peak spillover)

The reveal has opened the window; the boring notation gets encoded *now* while it's open (Gruber/Kang spillover):

- Tools: **IORB, ON RRP** (floor system, today) vs. **open-market operations** (old scarce-reserves corridor). **QE** = balance-sheet channel when the overnight lever hits the **ELB/ZLB**.
- **Dual mandate** (Fed: max employment + ~2% inflation); some CBs single-mandate.
- **"Long and variable lags"** — Friedman. **Sacrifice ratio** = output/employment cost per point of disinflation.

**Understanding-check (gate):** ⚠️ **This explanation felt *great*. That is worth exactly nothing.** A smooth reveal is the fluency trap by definition. **Do not** rate understanding here. Proceed *straight* to Phase 5.

---

## Phase 5 — Deflate: explain-until-it-breaks *(20–25 min)*

**AI role:** Adversarial GAP-HUNTER (never fills a gap; points at the exact hand-wave, asks one sharper *why*, adds one harder probe class per round) **+** a separate VERIFIER in a fresh context. Everything closed.

**Re-rate first:** my understanding now *feels* like a **9/10** (up from the Phase-2 7). Watch it fall.

### The actual explain-and-fail dialogue (real snippet)

> **ME (round 1, from memory):** "The Fed raises the overnight rate, that ripples out to all borrowing costs, borrowing falls, so demand falls, so inflation comes down."
>
> **GAP-HUNTER:** *"Stop at 'that ripples out to all borrowing costs.' The Fed set an **overnight** rate. A 30-year mortgage is priced off **30-year** money. **Why would touching the overnight rate move the 30-year rate at all?** One sentence."*
>
> **ME:** "Because… longer rates are kind of built up from short rates?"
>
> **GAP-HUNTER:** *"'Kind of' is the gap. Built up **how** — from today's overnight rate, or from something else? Be precise."*
>
> **ME:** "…From the **expected path** of overnight rates over the next 30 years, plus a premium. So the 30-year rate moves only if the hike changes what people **expect** the Fed to do — not from today's rate itself."
>
> **GAP-HUNTER:** *"Now you have it — and notice that means **expectations, not today's rate, are the transmission.** New probe, harder class — **counterfactual:** the Fed hikes overnight to 5% but simultaneously convinces markets it'll cut back to 0% in three months. What happens to the 30-year rate and to demand?"*
>
> **ME:** "Long rates barely move, because the *expected path* is still low. Demand barely responds. So the hike is… almost inert."
>
> **GAP-HUNTER:** *"Correct, and that just killed your Phase-2 model — 'less money circulating' can't explain that, only the expected-real-rate-path can. Next round, **edge case:** inflation is 9%, you hike the **nominal** rate from 0% to 5%. Is that tight or loose?"*
>
> **ME:** "Tight — 5% is a big number."
>
> **GAP-HUNTER:** *"Point to the exact word that's wrong."*
>
> **ME:** "…'big.' It's **nominal**. Real rate = 5% − 9% expected = **−4%.** Still *below* neutral. It's **loose.** I keep sliding back to nominal."
>
> **GAP-HUNTER:** *"That's your durable error resurfacing — flag it for Phase 7. Last round, **why-not-the-alternative:** someone says 'inflation is high because there's too much money, so just shrink the money supply.' Why is that not how modern policy works?"*
>
> **ME:** "Because banks create credit endogenously; the CB doesn't set a quantity of money, it sets a **price** (the rate), and demand responds to the **real** price of spending now vs. later. The money-quantity story is the lever I wrongly grabbed in Phase 2."

### The confidence delta (the healthy signal)

- Phase 2: **7/10** (on a wrong model)
- Just before Phase 5: felt **9/10**
- **After the gap-hunter:** honest **5.5/10.**

**That drop from 9 → 5.5 is the illusion of explanatory depth (Rozenblit & Keil) deflating — it is the point, not a failure.** The surviving stall points *are* my work-list:

1. **Nominal↔real slide** (I regressed to it twice — *durable*).
2. Why long rates = *expected path* (shaky until round 2).
3. Endogenous credit vs. money-quantity (fixed, but recent).

### The independent VERIFIER pass (fresh context, source pasted, "list only factual errors")

> **VERIFIER output:** *"One overstatement in your self-explanation: you implied the exchange-rate channel is always minor. It is minor for the **US**; for small open economies it can be the **dominant** channel — do not generalize the US case. Everything else is consistent with the source."*

Role separation caught what the hunter (which could hallucinate its own gaps) structurally could not. Correction banked.

**Understanding-check:** the two surviving-stall items + the verifier's fix = my real gap map. **"It felt like a 9" is disqualified.** ✅

---

## Phase 6 — Transfer test: the sole success criterion *(25 min)*

**AI role:** Novel-item author + step-grader. A problem with the **same deep structure, totally different surface**, solved fully closed-book:

> **THE NOVEL PROBLEM.** *"In 2021, with inflation high and climbing, Turkey's president ordered the central bank to **cut** rates — believing that high interest rates **cause** inflation. Using only your model: (1) predict what happened to inflation and the currency and why; (2) identify the single assumption under which 'cutting rates lowers inflation' could conceivably be true."*

**My unaided answer:**

> **(1)** Cutting the nominal rate while inflation is high drives the **real** rate deeply negative (`r = i − Eπ` ≪ 0, far below `r*`) → spending-now becomes extremely attractive → demand overheats, **and** the exchange-rate channel dominates for an open economy: the lira **collapses** → imports (energy, goods) get far more expensive → that feeds straight into **inflation**, which **spikes**. Expectations de-anchor (credibility gone), making it self-reinforcing. *[Actual outcome: lira lost ~40%+; inflation ran to ~85% by late 2022 — matches.]*
>
> **(2)** It could hold **only** under a long-run **neo-Fisherian** regime where the nominal rate credibly *pins expected inflation* (`Eπ` follows `i` one-for-one), so a lower `i` eventually drags `Eπ` down. That requires enormous, intact credibility and a long horizon — the *opposite* of Turkey's situation, where it fails.

**Step-grader verdict:** real-rate logic ✅, correct channel identification (FX-dominant for open economy — the exact thing the verifier flagged in Phase 5) ✅, expectations/credibility ✅, and the sophisticated part-(2) — naming the *one regime* where the naïve view isn't crazy — ✅. **Graded on unaided work only.**

**Understanding-check:** transfer to a genuinely novel surface, closed-book → **this is the only measure that counts, and it passed.** Phase 4's smoothness is explicitly *not* the evidence — this is. ✅

---

## Phase 7 — Bank it overnight + space it in *(10 min now + 2×~12 min later)*

**AI role:** Scheduler + quiz source. Concrete dates anchored to **today, 2026-07-11.**

**Tonight (Jul 11):** final **closed-book** pass of the 7-link chain right before sleep (biases overnight replay toward it), then **protect a full uninterrupted night** — systems consolidation is sleep-dependent and multi-night; "sleep-learning from scratch" is a myth, sleep only consolidates what I encoded awake.

| When | Action | Format | Special target |
|---|---|---|---|
| **~Jul 12** (within 24h) | Blank-page **free recall** of the whole arch | retrieval-then-check, never reread | **Re-test the confident Phase-2 error** + the nominal↔real slide |
| **~Jul 16** (a few days, gap expanded) | Free recall again + redo one transfer probe | retrieval-then-check | Re-check the error — **hypercorrection fades over ~a week**, so verify it's actually fixed, don't assume |
| **then space at ~10–20% of horizon** | Target = retain ~6 months → reviews every **~3–4 weeks** | retrieval-then-check | drop items that survive two clean rounds |

**Understanding-check:** every review is **retrieval-then-check, never rereading** (rereading manufactures the competence illusion). ✅

---

## Scorecard: the four checks that defeated the fluency illusion

| Check | Where it fired here | What it caught |
|---|---|---|
| **1. Commit-before-reveal** | Phase 2 guess ("less money circulating," 7/10) logged before any teaching; Phase 5 explanation before any gap-fill | Exposed the money-quantity folk model *and* made the Phase-4 correction a prediction-error surprise |
| **2. Closed-book explain-until-it-breaks** | Phase 5 dialogue | Surfaced that I couldn't justify short→long-rate transmission, and the recurring **nominal↔real** slide |
| **3. Confidence-delta calibration** | 7 → felt-9 → **honest 5.5** | The 9→5.5 *drop* was the IOED deflating — the health signal, not failure |
| **4. Unaided novel-surface transfer** | Phase 6 Turkey problem, closed-book | The **only** pass/fail; disqualified Phase 4's satisfying smoothness |

---

## How the method handled this *fuzzy, systems-level, non-mathematical* domain specifically

The request was to prove Δ-KEYSTONE isn't just for clean-DAG math/CS. Four adaptations were forced by the domain and are visible above:

1. **Graph-shape caveat, applied.** Central banking has **no single clean prerequisite DAG** — it's a feedback system. So Phase 0 did *not* pretend to a strict chain; it named the **central chunks** (rate-setting mechanics, transmission, output gap, expectations, lags) **and the one mechanism that connects them** (the real-rate-vs-neutral → demand-vs-capacity dial). That's the protocol's explicit fallback for law/history/management-shaped domains, and it was the right move here.

2. **The keystone is a *reframe*, not a formula.** In a non-mathematical domain the threshold concept is the *intertemporal-price gaze*, and everything downstream is "how the nudge propagates." The symbols (`r*`, Fisher, Taylor, Phillips) arrived **last** (concreteness fading), as *compression* of an intuition already built — never as the on-ramp. Phase 1's stall-map specifically **overrode the AI's curse-of-knowledge instinct** to lead with the Taylor rule.

3. **Feedback loops handled by contrast, not derivation.** You can't derive a socio-economic system from axioms. The **expectations** and **lag** loops — the parts that make it a *system* — were made discernible by the Phase-3 **non-example** (a country that *can't* set its own real rate) and the Phase-5 **counterfactual** ("hike now, promise to cut in 3 months"). Varying exactly one critical feature is how you get a runnable model of a loop without a closed-form solution.

4. **Verification was non-optional because the domain is contested.** Economics has live disagreement (neo-Fisherians, MMT, the flat-Phillips-curve debate). The **independent verifier** in a fresh context earned its keep — it caught the US-centric over-generalization of the exchange-rate channel, exactly the kind of confident-but-parochial claim a fuzzy domain breeds.

**Honest scope, restated for this run:** what the ~3.5h block + one protected night + two spaced reviews buys is a **correct, runnable scaffold** (I can now run the mechanism forward, answer counterfactuals, and passed one novel-surface transfer) **plus a precise gap map** (nominal↔real slide; channel-weighting by economy type). It is **not** expertise — I have not internalized the empirical magnitudes, the institutional detail, or the live theoretical debates, and **far transfer** (e.g., to fiscal policy or bank regulation) is near-zero without direct practice there. The method delivered *a calibrated model and knowledge of my own boundary*, on schedule — which is exactly, and only, what it claims.