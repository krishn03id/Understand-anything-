# Δ-KEYSTONE, Run End-to-End on Calculus From Scratch

*Block start: Saturday 2026-07-11, ~09:00. Learner profile assumed: comfortable with algebra (can expand `(a+b)²`, manipulate fractions), knows slope = rise/run, has never taken calculus. This is the profile the protocol must actually route on — so Phase 1 will matter.*

Everything below is the *actual* artifact you would produce, not a description of what you'd produce. Where the learner speaks, it's a committed guess with a logged confidence. Where the AI speaks, it obeys the universal guardrail (**scaffold, never solve**).

---

## Phase 0 — Scope the arch → prune to the keystone *(25 min)*

**Prompt fired at the AI:** *"What single threshold concept in first-year calculus, once grasped, reorganizes most of the rest? Then decompose it into a backward dependency graph down to what a general adult already knows, and hand me the shortest load-bearing chain."*

### The keystone

> **THE LIMIT** — the idea that an *unending refinement process lands on one exact number.* Concretely: a ratio `Δoutput / Δinput` (or a sum of many shrinking pieces) approaches a definite value as the increment `Δinput → 0`, and that approached value is **exact**, not approximate.

Why this and not "the derivative" or "the Fundamental Theorem"? Because both the derivative *and* the definite integral are **the same move applied twice**: a limit of a ratio, and a limit of a sum. And the Fundamental Theorem of Calculus (FTC) — the actual apex of the arch — only becomes *inevitable* once you see that accumulation and rate are limits of inverse operations. Grasp the limit and the whole downstream structure snaps into a lattice. Miss it, and you memorize three unrelated-looking machines.

The **arch → keystone** picture:

```
                    FUNDAMENTAL THEOREM OF CALCULUS
                    (differentiation & integration
                       are inverse operations)
                    /                            \
           DERIVATIVE                          DEFINITE INTEGRAL
        limit of a RATIO                       limit of a SUM
       Δy/Δx  as Δx→0                     Σ f(xᵢ)Δx  as Δx→0
                    \                            /
                     \                          /
                      ============================
                            THE LIMIT   ◄── KEYSTONE
                   "infinite refinement → one exact number"
```

### The backward dependency graph (real, recursed to adult-known nodes)

```
THE LIMIT ──────────────────────────────────────────────┐
  │                                                      │
  ├─ requires: AVERAGE RATE OF CHANGE  Δy/Δx over [a,b]  │
  │     ├─ requires: SLOPE of a line = rise/run   ✅ known
  │     ├─ requires: INCREMENT Δ = subtraction    ✅ known
  │     └─ requires: FUNCTION evaluated at 2 points
  │            └─ requires: FUNCTION (input → output)  ~✅ shaky
  │                   └─ requires: variable, x-y plane  ✅ known
  │
  └─ requires: "GETS ARBITRARILY CLOSE" (informal convergence)
        ├─ requires: distance on a number line          ✅ known
        └─ requires:  ◄── GATEWAY FRICTION ──►
             the process NEVER REACHES the target,
             yet the target is an EXACT value.
             (0/0 is not nonsense if you watch the trend.)   ❌ NOT known
```

Every node marked ✅ is pruned out of the *learning* path (it's a prerequisite you already own, kept only as an anchor). The one node marked ❌ — **"an unreached limit can still be an exact number"** — is the **gateway**: the single counterintuitive step where every beginner stalls. It is load-bearing; everything routes through it.

### The pruned, ordered chain (external artifact — kept visible all block)

```
[known: slope]
   → average rate of change over a shrinking interval
      → GATEWAY: the shrinking never finishes, but it lands on one exact number   ← the fight is here
         → derivative (that number, for a ratio)
            → integral (that number, for a sum)
               → FTC (the two are inverse)
```

**Understanding check (keystone sanity-gate).** *Does grasping "unreached-but-exact limit" actually reorganize the downstream material?* Test: can I state the derivative, the integral, **and** the FTC each as *"a limit of ___"*? Yes — ratio, sum, and "rate-of-accumulation equals the accumulated thing." The keystone is load-bearing for all three → **gate passed.** (Had I picked "derivative" as keystone, the integral would still free-float — that keystone fails the gate.)

---

## Phase 1 — Calibrate baseline → route the track *(15 min)*

**AI diagnostics (5 probes) and the learner's unaided answers:**

| # | Probe | Learner's from-memory answer | Verdict |
|---|---|---|---|
| 1 | "Explain *slope* with no notes." | "Rise over run — how much y goes up per step of x. For a line it's constant." | ✅ owned |
| 2 | "What's the average speed if I go 100 km in 2 h?" | "50 km/h. Distance over time." | ✅ owned (this *is* Δy/Δx) |
| 3 | "What is a *function*, in your words?" | "A rule... f(x)=x² takes a number and squares it? A machine, input to output." | ~✅ shaky but real |
| 4 | "What does 0.999… equal?" | "Almost 1. Not quite 1?" | ❌ **gateway not owned** |
| 5 | "How fast is a car going at *one instant*, not averaged?" | "Uh... you'd need two times to get a speed. At one instant it's... zero distance over zero time? Undefined?" | ❌ **gateway not owned** |

**Routing decision.** Probes 1–3: the learner *owns the algebraic/slope primitives*. Probes 4–5: the learner does **not** own the gateway (thinks 0.999… ≠ 1; thinks instantaneous speed is 0/0 = undefined). This is the ideal case for **struggle-first**: real schemas exist to slot the new structure into, and the exact stall-point is now located.

> **Not a true novice** (owns slope, ratios, functions) → **run the full struggle-first protocol.** Had probes 1–3 also failed, we'd branch: front-load 2–3 worked examples of `Δy/Δx` and a 4-term glossary *before* any prediction, because productive failure backfires with no schema to fail *against*.

**Curse-of-knowledge correction:** the AI's Phase-0 chain implicitly wanted to open with the formal `ε–δ` limit definition ("for all ε>0 there exists δ…"). The learner's stall-points (probes 4–5) say the on-ramp is *instantaneous speed*, a concrete physical scene — **not** the symbolic definition, which is the *hardest* step, not the first. The sequence is set by where the learner stammered, and it overrides the AI's ordering.

**Understanding check.** The must-learn chain is rebuilt around the two ❌ nodes; the ✅ nodes are demoted to anchors. Sequence driven by learner stalls, not AI defaults. ✔

---

## Phase 2 — Predict: open the gap, commit a guess *(15 min)*

**AI (gap-setter) poses one surprising, concrete probe at the first unlearned node — instantaneous speed:**

> A ball's position is `s(t) = t²` metres at time `t` seconds. Between `t = 2` and `t = 3` its average speed is `(9−4)/(3−2) = 5` m/s. **Question: exactly how fast is it moving at the single instant `t = 2`?** Give a number *and* your confidence 0–10. Look nothing up.

**Learner commits (logged, do not edit later):**

> "At exactly one instant there's no elapsed time, so it's 0 distance over 0 time. That's undefined — or maybe just 0, since it hasn't moved yet at that instant.
> **Answer: undefined (or 0). Confidence: 6/10.**"

**Why this exact probe:** it sits just beyond the learner's edge (they can compute the *average* 5 m/s, so the machinery is familiar) but the *instant* version detonates their 0/0 misconception. That's the inverted-U sweet spot — a felt gap, not noise.

**Mechanism live here:** the learner now *wants* to know (information-gap open); because they committed "undefined," the eventual reveal ("it's exactly 4") will land as a **prediction-error surprise** → dopaminergic teaching signal fires. And the confidence **6** is high enough to prime **hypercorrection** (confident errors correct hardest).

**Understanding check.** Guess + confidence logged: `undefined/0 @ 6`. This is the Phase-5 delta baseline. ✔

---

## Phase 3 — Contrast: extract the invariant from varied cases *(30 min)*

**AI (case generator) supplies 3 surface-different, deep-same cases + a non-example. Each case is pre-marked with where its analogy *lies*.**

| | **Case A: Speed** | **Case B: Steepness** | **Case C: Marginal cost** |
|---|---|---|---|
| Cover story | Ball, `s(t)=t²` | Hill, `y=x²` height at position x | Factory, cost `C(q)=q²` |
| The "input" | time `t` | horizontal position `x` | quantity `q` |
| The "output" | position `s` | height `y` | dollars `C` |
| Question | speed at `t=2`? | slope at `x=2`? | cost of the *next* item at `q=2`? |
| The move | `[s(2+h)−s(2)]/h`, shrink `h` | `[y(2+h)−y(2)]/h`, shrink `h` | `[C(2+h)−C(2)]/h`, shrink `h` |

**Non-example (varies exactly ONE critical feature — the interval does *not* shrink):**
> Average speed of the ball over the *whole* interval `[2,3]` = 5 m/s. Same ratio `Δs/Δt`, but `Δt` is held at 1, never sent to 0. **This is a rate, but not an *instantaneous* rate.** The one feature that flips it from "average" to "instantaneous" is: *does the increment shrink toward 0 or not?* (Marton's contrast — the critical feature made discernible by varying only it.)

**Learner writes the invariant (required before any canonical statement):**

> "Same underneath all three: take output-change over input-change, `Δout/Δin`, over a window that you shrink toward zero width, and read off the number it heads for.
> **A:B :: X:Y** — *speed : elapsed time* :: *slope : horizontal step* :: *marginal cost : one more unit*. All three are **(change in output) : (change in input) as the input-step → 0**.
> Irrelevant surface features: what the quantities *mean* (metres, dollars, height), the letters used. Relevant: it's a *ratio*, and the window is *shrinking*."

**AI pre-marks where each mapping LIES (non-isomorphisms) + adds a complementary case:**

- ⚠️ **Case C lies:** "cost of the next item" is a *discrete* jump (`q` goes 2→3, whole units), but the derivative shrinks `h` below 1. Marginal cost is the derivative's *approximation* at `h=1`, not the derivative itself. **Where it breaks:** for `C(q)=q²`, the true derivative at `q=2` is `4`, but the *actual* cost of item #3 is `C(3)−C(2)=5`. The analogy imports a 25% error if you forget it.
- ⚠️ **Cases A & B lie by omission:** both `x²`-shaped, so they *look* like calculus is "always about parabolas." **Complementary case added:** a *straight-line* case `s(t)=3t` — here the shrinking ratio is `3` for *every* `h`, so the limit is trivially 3. This covers what the parabola cases distort (that the ratio can already be constant before shrinking).
- ⚠️ **The word "heads for" lies:** it suggests motion/time, but the limit is a *static* number the ratio is *near*, not something that "arrives."

**Understanding check.** Invariant produced *in writing* before any canonical statement ✔. Cases verified against a source (Stewart/Khan): the derivative of `t²` is `2t`, so at `t=2` it's `4` — cases are isomorphic, non-example correctly isolates the shrinking feature. ✔ (A hallucinated case saying "derivative of `t²` is `t`" would have installed a durable error — checked and clean.)

---

## Phase 4 — Consolidate at the curiosity peak *(30 min)*

**Now** the AI (protégé + contraster) delivers the canonical account — but *against the learner's logged attempts*, concrete → diagram → symbol.

**Contrast against Phase-2 guess (`undefined/0 @6`):**

> You wrote "0 distance over 0 time = undefined." **Here is exactly where that broke:** you tried to plug `h=0` *directly*. The fix is: never plug in `h=0`. Instead form the ratio for `h≠0`, *simplify*, and only then ask what number it approaches. Watch:
>
> `[s(2+h) − s(2)] / h = [(2+h)² − 4]/h = [4 + 4h + h² − 4]/h = (4h + h²)/h = 4 + h` &nbsp;(legal, since `h ≠ 0`)
>
> Now — with the division already *done* — let `h` shrink: `4 + h` heads to **4**. Never divided by zero. The answer `4 m/s` is **exact.** Your instinct that "you need two times" was right *inside* the ratio; your error was reaching for `h=0` before simplifying.

**Contrast against Phase-3 invariant:** "Your 'shrink the window and read the number it heads for' is exactly right — the only repair is *heads for* means an **exact target the ratio can be made arbitrarily close to**, not a place it travels to."

**The one clean diagram (labels placed *on* the parts):**

```
   s
   |                                   ● s(2+h)=(2+h)²
   |                              . ′ /|
   |                          . ′    / |  ← SECANT slope = (4h+h²)/h = 4+h
   |                      . ′       /  |
   |                  . ′          /   | Δs
   |        TANGENT ─┘●───────────/────┘        as h→0 the secant PIVOTS
   |     slope = 4   /│s(2)=4    └─Δt=h→0        onto the tangent; its
   |               ′  │                          slope 4+h lands on 4
   +──────────────────┴────────────────── t
                      2  2+h
```

**Concrete → diagram → bare symbol (ends on the symbol):**

$$
\underbrace{\text{speed at an instant}}_{\text{concrete}}
\;\longrightarrow\;
\underbrace{\text{secant pivoting to tangent}}_{\text{diagram}}
\;\longrightarrow\;
f'(a)=\lim_{h\to 0}\frac{f(a+h)-f(a)}{h}
$$

**Park the unavoidable rote/notation HERE** (inside the open curiosity window — this is where dry facts get a free ride):

- Notation: `f'(x)`, `dy/dx`, `d/dx` all mean the same derivative. `∫` is a stretched "S" for *Sum* (the integral).
- **Power rule** (the workhorse to memorize now): `d/dx[xⁿ] = n·xⁿ⁻¹`. Check against what we *derived*: `x²` → `2x¹ = 2x` → at `x=2`, `4`. ✔ It matches the limit we just did by hand.
- The integral sign: `∫ₐᵇ f(x) dx` = limit of `Σ f(xᵢ)Δx` = signed area.

**Understanding check.** The explanation felt *satisfying* — flagged explicitly as the **fluency trap**. Smoothness here is evidence of nothing. Proceed *straight* to Phase 5. ✔

---

## Phase 5 — Deflate: explain-until-it-breaks *(20–25 min)*

Everything closed. **Re-rate first:** learner now feels understanding = **8/10** (up from 6). The protocol treats a *rise* here with suspicion — the real test is whether it survives the gap-hunter.

**AI in GAP-HUNTER mode (never fills a gap; points to the exact hand-waving sentence; +1 harder probe class each round).**

> **--- Round 1: point at the hand-wave ---**
>
> **Learner:** "Instantaneous speed of `s(t)=t²` at `t=2`: I take `[(2+h)²−4]/h`, expand to `(4h+h²)/h`, cancel the `h` to get `4+h`, then `h` goes to zero so it's 4."
>
> **Gap-hunter:** *Stop at "cancel the `h`."* One breath later you say "`h` goes to zero." To cancel `h` you divided by `h` — which is only legal if `h ≠ 0`. To finish you set `h = 0`. **Point to the exact step where `h` is allowed to be both nonzero and zero.**
>
> **Learner:** "...I cancel while `h` is nonzero, *then* set it to zero after."
>
> **Gap-hunter:** Why are you allowed to change your mind about whether `h` is zero between one line and the next? That's the whole mystery you have to answer, not skip.
>
> **Learner:** "Because... after cancelling, the expression `4+h` is a *different* expression — it doesn't have a division in it anymore. So plugging `h=0` into `4+h` is legal even though plugging it into the original wasn't."
>
> **Gap-hunter:** Closer, but you just smuggled in a claim: that `4+h` and the original ratio are *the same function*. They agree everywhere **except** at `h=0`, where one is `4` and the other is `0/0`. So plugging `h=0` into `4+h` gives `4` — but why is *that* the instantaneous speed, rather than a number about a *different* function?
>
> **Learner:** "Because the limit only cares about values *near* `h=0`, not *at* it. Both functions are identical near 0, so they have the same limit. The limit is 4, and 4 is what the ratio gets arbitrarily close to. We never actually evaluate at `h=0` at all — the limit sidesteps the 0/0."
>
> **Gap-hunter:** *That* sentence is the load-bearing one. Hold it.
>
> **--- Round 2 (+ counterfactual: change X) ---**
>
> **Gap-hunter:** What if `s(t) = t³`? Predict the instantaneous speed at `t=2` *before* computing.
>
> **Learner:** "Power rule says `3t²` → `12`. Let me verify by hand: `[(2+h)³−8]/h = [8+12h+6h²+h³−8]/h = 12h+6h²+h³ over h = 12+6h+h²`, limit as `h→0` is 12. ✔ Matches."
>
> **--- Round 3 (+ edge case) ---**
>
> **Gap-hunter:** `s(t) = |t−2|`. Instantaneous speed at `t=2`?
>
> **Learner:** "`[|2+h−2| − 0]/h = |h|/h`. For `h>0` that's `+1`; for `h<0` that's `−1`. The ratio doesn't head for *one* number — it disagrees from the two sides. So... no limit. No derivative there." **Runnable-model probe passed** — the learner sees a *corner* has no single tangent, which no rote rule would tell them.
>
> **--- Round 4 (+ why-not-the-plausible-alternative) ---**
>
> **Gap-hunter:** Why not just compute `h = 0.0000001`, get `4.0000001`, and call *that* the exact answer? It's surely close enough.
>
> **Learner:** "Because 'close enough' isn't exact, and the choice of tiny `h` is arbitrary — a different tiny `h` gives a different answer. The limit is the *unique* number every shrinking `h` agrees on in the trend. Picking one small `h` is the *average* over a tiny window (the Phase-3 non-example); the limit is the thing those all converge to. Exactness comes from the convergence, not from any single small number."
>
> **--- Round 5 (+ which-other-problems-share-this-principle) ---**
>
> **Gap-hunter:** Where else does this exact "limit of many shrinking pieces" move appear?
>
> **Learner:** "Area under a curve. Chop `[a,b]` into `n` rectangles of width `Δx`, sum `Σ f(xᵢ)Δx` — that's an *estimate*, like the average was. Send `n→∞`, `Δx→0`: the sum lands on an exact number, the integral. Same keystone — a limit — but of a *sum* instead of a *ratio*. And the FTC says these two limits are inverse: the rate-of-change of accumulated area at `x` is `f(x)` itself."
>
> **Gap-hunter:** *Full round, no new stall.* Loop terminates.

**Confidence delta:** `6 (Phase 2) → 8 (start of Phase 5, illusion) → survived to a genuine 8 by the loop's end.` The *productive* signal wasn't the number — it was that Rounds 1 and 4 **temporarily dropped** the learner into "I can't say why the cancel is legal," and re-explaining plugged it. Surviving stalls: none mechanistic; one *notational* (learner still shaky on why `dy/dx` isn't a fraction) → parked for spaced retrieval, not IOED (it's rote).

**Separate VERIFIER pass, fresh context, source pasted:**
> *"List only factual errors and confident claims the source contradicts. Do not teach."*
> **Verifier output:** "No factual errors. One imprecision: learner said 'the ratio and `4+h` are identical near 0' — rigorous statement is 'identical for all `h≠0`.' Minor; does not change the limit. Claim `d/dx|x−2|` is undefined at `x=2` is correct."

**Understanding check.** Two roles kept strictly separate: the gap-hunter (which could hallucinate a gap) never validated itself; the blind verifier caught one imprecision. That imprecision is now on the work-list. ✔

---

## Phase 6 — Transfer test: the sole success criterion *(25 min)*

**AI (novel-item author) — genuinely different surface, same deep structure. Learner fully closed-book, unaided.**

> **Novel problem.** A water tank holds `V(t) = 50t − t²` litres at minute `t` (it fills, then a leak overtakes inflow).
> (a) At what *instantaneous rate* (L/min) is the volume changing at `t = 10`?
> (b) At what instant does the volume stop rising?
> (c) The *total* water that flowed in over `[0,20]` — set it up as a limit of a sum, then say what the FTC lets you do instead.

**Learner's unaided work:**

> **(a)** Rate = derivative. Power rule: `V'(t) = 50 − 2t`. At `t=10`: `50 − 20 = 30` L/min (still rising). *Sanity by hand:* `[V(10+h)−V(10)]/h = [50(10+h)−(10+h)² − 400]/h`; expanding gives `30 − h` → limit `30`. ✔
> **(b)** "Stops rising" = instantaneous rate `= 0`: `50 − 2t = 0` → `t = 25` min. (Note: outside `[0,20]`, so within the tank's watched window it's still rising the whole time — consistent with (a).)
> **(c)** Inflow *rate* is `V'(t)=50−2t`... but the question wants total *volume change*, which is `Σ` of `(rate)·Δt` over shrinking `Δt` = `∫₀²⁰ (50−2t) dt`, the limit of a Riemann sum. **FTC shortcut:** instead of the limit-of-sum, find an antiderivative `F` with `F'=50−2t` — that's `F(t)=50t−t²` (which is just `V`!) — and compute `F(20)−F(0) = (1000−400) − 0 = 600` L. *The accumulation of the rate rebuilds the original `V`* — that's the FTC in the flesh.

**AI step-grader (fine granularity):** (a) ✔ derivative + hand-check. (b) ✔ rate-zero condition, correctly noted it's outside the window. (c) ✔✔ — set up the integral *as a limit of a sum*, invoked FTC correctly, and spotted that the antiderivative is the original position function (the deepest point). **Different surface (water, not motion), same keystone, unaided → transfer confirmed.**

**Understanding check.** Judged **only** on this unaided performance — Phase 4's satisfying smoothness is disqualified as evidence. Result: runnable model demonstrated on a novel surface. ✔ *(Honest scope reminder: this is near/structural transfer. Far transfer — e.g., using this to intuit a physics Lagrangian — is not yet earned and would need direct practice there.)*

---

## Phase 7 — Bank it overnight + space it in *(10 min now + 2×~12 min later)*

**Tonight, pre-sleep (2026-07-11, ~22:00):** one closed-book pass of the whole chain — *slope → shrinking average rate → gateway (unreached-but-exact) → derivative (ratio) → integral (sum) → FTC (inverse)*. Then a **protected, uninterrupted night** (the effortful Phase-5/6 retrievals have "tagged" these traces for preferential overnight replay; reviewing right before sleep biases *which* traces get replayed).

**Spacing schedule.** Target retention horizon: **~2 months** (through a September course start). Gaps at **~10–20% of horizon**, expanding, each review = **retrieval-then-check, never rereading**:

| Date | Δ from now | Review action | Special focus |
|---|---|---|---|
| **2026-07-11** (tonight) | 0 | Closed-book chain pass before sleep | seed overnight replay |
| **2026-07-12** (Sun) | +1 day (within 24h) | **Blank-page free recall** of full chain | derive `d/dx[t²]=2t` from the limit, no notes |
| **2026-07-15** (Wed) | +4 days | Free recall + one new transfer item | **re-test the Phase-2 confident error**: "instantaneous speed = 0/0?" — must now answer "no: limit of `4+h`, exactly 4" |
| **2026-07-22** (Wed) | +11 days (~18% of horizon) | Recall chain + integral-as-limit-of-sum | the shaky notational bit: *why `dy/dx` isn't literally a fraction* |
| **2026-08-05** (Wed) | +25 days | Recall + FTC statement + one novel problem | FTC "rate of accumulation = integrand" |
| **2026-09-02** (Wed) | +53 days (horizon) | Full unaided post-test | everything; confirm the confident error stayed corrected |

**Why re-test the Phase-2 error specifically:** hypercorrection of a confident error **fades over ~a week** — so the `0/0 → undefined` misconception is *not assumed fixed*; it's explicitly re-probed on 2026-07-15 and again at horizon. If it reappears, it goes back onto the active work-list.

**Understanding check.** Every row is retrieval-*then*-check. No row is "reread the notes" — rereading manufactures the exact fluency illusion the whole protocol is built to defeat. ✔

---

## Scorecard — what this block actually bought

| Claim | Status |
|---|---|
| Runnable model (run the mechanism forward) | ✔ derived `t²→2t`, `t³→12`, handled the `|t−2|` corner unaided |
| Counterfactuals | ✔ Phase-5 Rounds 2–4 |
| Unaided novel-surface transfer | ✔ Phase-6 water tank, incl. FTC |
| Gap map produced | ✔ one notational stall (`dy/dx`-as-fraction), scheduled |
| Confidence honestly calibrated | ✔ `6 → 8`, with the *real* dips located at Rounds 1 & 4 |
| Durable retention | ⏳ pending Phase-7 sleep + 5 spaced reviews |
| Far transfer (e.g., to physics/econ modelling) | ✖ not earned — needs direct practice in that context |

**The gateway, in one line, that the whole arch rests on:** *you never divide by zero — you simplify the ratio while the increment is nonzero, then read the exact number that ratio is arbitrarily close to.* Everything else in first-year calculus is that move, applied to a ratio (derivative), to a sum (integral), and then noticed to be inverse (FTC).

---

*Where the method itself could bite here:* Phase 3's "marginal cost" case is the most dangerous — it's non-isomorphic (discrete vs. continuous) and, if the AI had *not* pre-marked the breakdown, the learner would likely have cemented "derivative = cost of the next whole item," a misconception that survives for years. The pre-marking guardrail is doing real work, not decoration. That's the honest proof the protocol isn't hand-wavy: the failure modes it names are exactly the ones that showed up.