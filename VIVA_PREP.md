# Viva Prep Sheet — reading companion for the report

**How to use:** read the report section → find it here → cover the right column and answer out loud. The viva is **Thu 3 Dec, 09:30** (~10 min talk + 5–10 min demo).

---

## 🎤 30-second elevator summary (open with this)

> "I ran a controlled offer-choice experiment: seven low-tier models from five providers each picked one of five fictional course pages — raw HTML, order shuffled, temperature 0.1 — then explained themselves in the same conversation. Across 1,041 trials no page dominated; models split into stable heuristic signatures — three credentials-first, three price-first, one generalist. Then a single-variable follow-up: I lifted the weakest page's rating from 4.3 to 4.6 stars, everything else byte-identical. For the five models in both runs, Canvas went from 3 of 597 (0.5%) to 45 of 146 (30.8%) — support for H1: rating was the binding constraint for the middle of the field. Stated reasons tracked choices — reported as consistency, never cause."

---

## 🔢 Numbers to memorise (the cheat sheet)

- [ ] **Runs:** Run 1 archived (ceiling 96.6%) · Run 2 = **1,041** completed of 1,050 planned (9 dropped) · Run 3 = **206** of 210 (4 dropped)
- [ ] **Versions:** v1 = 444 rows (16 Oct) · v2 = 597 (17 Oct, frozen) · v3 = Run 3 only · visual-layer-only change (commit `f38306a`)
- [ ] **Run-2 aggregate:** Artistry 584 (56.1%) · Palette 416 (40.0%) · Brushstroke 24 · Creative 14 · Canvas 3 (0.3%) — **no page ≥ 60%**
- [ ] **Headline (five models in both runs):** **3/597 (0.5%) → 45/146 (30.8%), +30.3pp, Fisher p < 0.001**
- [ ] **Palette fall:** 264/597 (44.2%) → 28/146 (19.2%), p < 0.001 · **Artistry:** 311 → 71 (52.1% → 48.6%), **p = 0.46 = not significant**
- [ ] **Model × page:** χ²(12) = 384.8, p < 0.001
- [ ] **Per-model movement:** luna 0/118 → 17/30 · deepseek 0/72 → 11/26 · grok 0/150 → 11/30 · gpt-4.1-mini 3/150 (2%) → 6/30 (20%) · **gemini-3.8 stayed 0/30 (Artistry 30/30)**
- [ ] **Two v1-only models** (mimo, gemini-lite): Run-3 Canvas **10 of 60 (16.7%)** — reported separately, never in the headline
- [ ] **Pooled Run 3:** Artistry 90/206 (43.7%) · Palette 55 (26.7%) · Canvas 55 (26.7%) — first + tie for second, **not a takeover**
- [ ] **Signatures:** credentials-first = gemini-3.8, mimo, deepseek · price-first = grok, gemini-lite, luna · heterogeneous = gpt-4.1-mini
- [ ] **Version effect:** deepseek v1 n=71: Artistry 94% → v2 n=72: 71% (**−23pp**), values byte-identical → presentation-layer sensitivity
- [ ] **Drops:** 9 of 1,050 (7 deepseek, 2 gemini-3.8) · 4 of 210 (all deepseek flakes) — never imputed
- [ ] **Sensitivity bounds:** all 7 drops → Palette = 17.5% → 21.3% (no change) · all 9 drops → Artistry = 593/1,050 = **56.5% < 60%** (dominance conclusion holds)
- [ ] **Cost:** **$54.57** of $100 cap (Run 1 $13.59 + Run 2 $34.16 + Run 3 $6.82)
- [ ] **Survey ordering:** Description 4.61 ≈ Reviews 4.56 > Clarity 4.41 > Price 4.03 ≈ Comparison 3.99 ≈ Credentials 3.96 > Social 3.10 > Badge 2.61 > Payment 2.24 > Anchoring 2.00
- [ ] **Sampling:** temperature **0.1** every provider · ≤3 choice attempts, ≤10 survey attempts · 87 choice phases + 24 surveys recovered by retries (Run 2)

---

## 📑 Section-by-section: key point + likely questions

### §1 Abstract — *the teaser; read last first*
- [ ] Key point: question → method → no dominance → headline + hedges, all in ~240 words
- [ ] Q: *What are the three parts of your answer?* → No single lever dominated · stated ≈ revealed (consistency) · rating was the binding constraint (support for H1)

### §2 Introduction — *why this matters*
- [ ] Key point: LLMs now choose on people's behalf; SME approved question (1 Oct) = which page features move the recommendation; choice > explanation because post-hoc reasons rationalise (Turpin et al., 2023)
- [ ] Q: *Why study choices instead of asking models why?* → models don't reliably report drivers; we treat the explanation as a post-decision document, analysed for consistency only
- [ ] Q: *What's the SME angle?* → a seller's rating at the category floor costs them listings regardless of review volume — the audit/commercialisation implication in §9

### §3 Background — *one sentence per cluster*
- [ ] Key point: human heuristics (price/social proof/contrast) → LLM choice behaviour (Wu, Sfeir) → order & position bias (Lu, Liu, Wang, Sclar) → GEO (Aggarwal, Kumar) → gap = feature-controlled offer-choice at low tier
- [ ] Q: *What's genuinely new here?* → every competitive variable declared in a machine-readable manifest + cheap models at scale + a pre-stated single-variable follow-up

### §4 Design — *the artefact (Figure 1)*
- [ ] Key point: five pages from one manifest → runner (resumable, budget-capped) → CSVs → live report
- [ ] Q: **Why raw HTML and not screenshots?** → screenshots force reading exact values (4.3★, $149, 260 reviews) from pixels — perception noise; every model must see byte-identical data
- [ ] Q: **Why not a browsing agent?** → which elements it inspects, in what order, becomes uncontrolled variance entangled with navigation — several times the cost per trial
- [ ] Q: *Why does shuffling matter?* → order/position bias is documented (Lu 2022; Liu 2024; Wang 2024; Sclar 2024) — order shuffled and logged (`page_order`) so it's auditable

### §5 Method — *reproducibility (Victor's favourite section)*
- [ ] Key point: everything traces to code, manifest, config, CSVs, ledger
- [ ] Q: *What changed between v1 and v2?* → **visual layer only** (layouts/imagery, commit `f38306a`); proven two ways: winner attributes byte-identical across the boundary, and v1 reasoning quotes the final values ("260 reviews" in 52 of 444, "4.3" in 113) while pre-rebalance values appear in **zero**
- [ ] Q: *Why is the mid-run change not fatal?* → declared in full, proven values-identical, sensitivity-checked via DeepSeek's before/after, pages frozen after 17 Oct, all between-run comparisons use only v2/v3 pages
- [ ] Q: *What happens to failed trials?* → retried in-flight (≤3/≤10), then **dropped, not imputed**; attempt counts logged per row — that's why the drop accounting is auditable
- [ ] Q: *How do you know cost didn't distort the design?* → $100 hard cap enforced by the runner; spend $54.57; per-row costs in the CSV; ledger reconciles with provider receipts

### §6 Results — *the heart; know §6.5 cold*
- [ ] §6.1: dominance removed but two-strong (96.1% Artistry+Palette) · Canvas won **0 of 444 v1** trials
- [ ] §6.2: three signatures recur; the two weak pages fail differently (Brushstroke overlooked by gemini-lite; Creative taken by grok)
- [ ] §6.3: DeepSeek's −23pp is a **declared version effect** → part of between-model variance is version; that's the honest qualification on "all variance is between models"
- [ ] §6.4: survey = post-choice self-report → **consistency only**; ordering matches the choices
- [ ] §6.5 (know cold): headline → two models excluded (no same-pages baseline) → aggregate table (Canvas gains from Palette) → significance paragraph → "four of five moved, gemini-3.8 didn't"
- [ ] Q: **What does p = 0.46 mean?** → Artistry's small shift is indistinguishable from chance → the leader was not dethroned → "reordering of the middle, not a takeover"
- [ ] Q: **Why Fisher's exact?** → we're comparing proportions with tiny cells (3 wins) — the exact test doesn't rely on large-sample approximations
- [ ] Q: **Why Wilson intervals?** → ~30 trials per model means wide uncertainty; luna's 56.7% is really [39.2, 72.6] — we report tendencies, not point estimates
- [ ] Q: **Why doesn't gemini-3.8 moving matter?** → it was already at ceiling on Artistry (30/30); the effect is real but not universal — which is exactly why we say *support for H1*, four of five
- [ ] Q: **Why exclude mimo and gemini-lite from the headline?** → they only saw v1 pages in Run 2 → no same-pages baseline; their confound = visual redesign + rating change → reported separately (10 of 60)
- [ ] Q: **Can you claim review volume matters?** → **No** — volume never varied independently; Run 3 moved one strand (rating); the *bundle* competes when its rating isn't lowest; volume's own effect is unseparated

### §7 Discussion — *interpretation*
- [ ] Key point: models = a small population of heuristic shoppers, not one "LLM buyer"; badges/anchoring/installments ≈ invisible to this tier; stated ≈ revealed **as consistency only**
- [ ] Q: *What would you do differently?* → see §9 future work: human baseline, frontier models, more trials, separating test for the Creative bundle, second category

### §8 Threats — *each threat + its mitigation, cold*
- [ ] Version change → declared, proven visual-only, sensitivity-checked, frozen
- [ ] Run-3 baseline confound → excluded from headline, reported separately
- [ ] Post-choice survey → consistency language only, no causal claims
- [ ] Run-3 power → counts beside every percentage, tendencies wording
- [ ] Dropped trials → counts over planned totals + two sensitivity bounds
- [ ] Model tier → characterises this tier only; between-model inference is the unit
- [ ] Bundle confounding → Run 3 separates rating alone; "why Canvas trails Artistry" stays associational

### §9 Conclusion — *the three answers + SME implications*
- [ ] Three parts: no dominance · stated ≈ revealed · rating was the binding constraint (support for H1, not confirmation)
- [ ] Q: *What should an SME actually do?* → rating at the category floor costs sales regardless of reviews · credentials high on the page · one concrete legible price · badges/anchoring/installments barely register → basis of a GEO page-audit offer

---

## ⚡ Rapid-fire: top 10 questions (answer in one breath each)

- [ ] 1. *Why raw HTML?* → byte-identical values, one turn, replayable from the CSV row
- [ ] 2. *Why shuffle?* → documented position/order bias; logged so it's auditable
- [ ] 3. *Why temperature 0.1?* → near-determinism makes within-model repeats stable — all our claims lean on it
- [ ] 4. *What's the headline?* → 3/597 (0.5%) → 45/146 (30.8%), five models both runs, Fisher p < 0.001
- [ ] 5. *Is it a Canvas takeover?* → no — Artistry still leads pooled (43.7%), Artistry shift p = 0.46
- [ ] 6. *Why "support" not "proof"?* → one feature change, ~30 trials per model — tendencies, worded as support for H1
- [ ] 7. *What about the 9 dropped trials?* → never imputed; worst case still 56.5% < 60%
- [ ] 8. *Why does the survey not prove causation?* → it's post-choice; answers can rationalise — consistency only (Turpin et al., 2023)
- [ ] 9. *What generalises?* → this tier, this sampling regime, this category — between-model is the unit
- [ ] 10. *What did it cost?* → $54.57 of a $100 cap, every row priced in the CSV

---

## 🧪 Mock-viva routine (Tue/Wed)

- [ ] Say the elevator summary out loud, twice, without looking
- [ ] Cover the cheat sheet → recite: headline, Palette, Artistry p-value, the four movers, drops, cost
- [ ] Have someone (or the mirror) fire 5 random questions from the rapid-fire list
- [ ] Rehearse the demo: run a trial live / show the live report + CSV row (5–10 min)
- [ ] Sleep before 3 Dec — you know this work; the evidence base is yours
