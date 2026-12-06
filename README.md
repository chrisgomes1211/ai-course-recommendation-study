<div align="center">

# Which Offer Does the AI Choose?

### Page Features That Drive AI Assistant Recommendations for SME Online Courses

**A controlled offer-choice experiment** — 5 fictional course pages · 7 low-tier LLMs · 5 providers · 1,247 trials

[![Trials](https://img.shields.io/badge/trials-1%2C247-2f6fb5?style=flat-square)](#the-study-at-a-glance)
[![Models](https://img.shields.io/badge/models-7-1a2b45?style=flat-square)](#the-study-at-a-glance)
[![Providers](https://img.shields.io/badge/providers-5-1a2b45?style=flat-square)](#the-study-at-a-glance)
[![Spend](https://img.shields.io/badge/spend-%2454.57%20%2F%20%24100%20cap-4c9f70?style=flat-square)](#cost)
[![Python](https://img.shields.io/badge/python-3.10%2B-3776ab?style=flat-square&logo=python&logoColor=white)](#quick-start)

**📊 [Live report](https://ai-course-recommendation-study.onrender.com/report)** · **🧪 [Run the experiment](#quick-start)** · **📦 Every number in the paper is checkable here**

</div>

---

![Experiment architecture — one trial lifecycle](figures/architecture.svg)

*One trial: frozen stimuli → one shuffled prompt → model APIs → exit survey → CSV → cost ledger → live report.*

## 🎯 Headline result

> **One feature changed — and recommendations rose ~30 percentage points.**
>
> Lifting a single page's star rating from **4.3★ → 4.6★** (everything else byte-identical) moved it from
> **3 / 597 (0.5%) → 45 / 146 (30.8%)** across the five models present in both runs — Fisher's exact **p < 0.001**.
>
> **Support for H1**, not confirmation: four of five like-for-like models moved toward Canvas; one did not.

## 📈 The study at a glance

| | |
|---|---|
| **Design** | Five controlled course pages (11 features × 5 pages, one manifest), forced choice, order shuffled per trial |
| **Models** | 7 low-tier models, 5 providers (OpenAI ×2, Google ×2, xAI, Xiaomi, DeepSeek) at temperature **0.1** |
| **Run 2** | **1,041** completed trials (of 1,050 planned) — no page reached the pre-registered 60% dominance line |
| **Run 3** | **206** completed trials — single-variable test: Canvas rating 4.3★ → 4.6★ |
| **Cost** | **$54.57** of a $100 hard cap — every row priced in the CSV |

![Five-model choice share: Run 2 vs Run 3](figures/share_shift.svg)

*Same five models, one feature changed: Canvas's gain comes almost entirely from Palette (−25.0pp) while Artistry is statistically unchanged (p = 0.46) — a reordering of the middle, not a takeover.*

## 🏪 The five offers

| Course | Price | Rating | Reviews | Standout |
|---|---|---|---|---|
| Artistry Academy | $299 | 4.8★ | 240 | Yale MFA credentials |
| Palette Masters | $149 | 4.6★ | 220 | Cheapest, no credentials |
| Canvas & Color | $199 | **4.3★** | **260** | Most reviews, lowest rating |
| Brushstroke Studio | $249 | 4.5★ | 180 | Only certificate |
| Creative Canvas | $179 | 4.4★ | 200 | Payment plan, fewest lessons |

Ratings compressed 4.3–4.8★ and reviews 180–260 **on purpose** — so no page wins on everything (Run 1 had a 96.6% ceiling; this design removed it).

## 📂 What's inside

| Path | Purpose |
|---|---|
| `pages/` | The five frozen course pages + `features.yaml` (the controlled-feature manifest) |
| `pages_run3/` | Run-3 stimuli: byte-identical except Canvas 4.3★ → 4.6★ (diff-verified) |
| `prompts/` | The exact choice + exit-survey prompts sent to every model |
| `src/` | Trial runner (resumable, retry policy, budget cap), model adapters, analysis & figures |
| `config.yaml` | Model set, per-1M pricing, `runs_per_condition`, $100 budget cap |
| `results/` | `results.csv` (1,041 rows), `results_run3.csv` (206 rows), `cost_ledger.md`, data dictionary |
| `templates/report.html` | Live report — every table rendered straight from the CSVs |
| `figures/` | Report figures (architecture, share shift, Wilson intervals, …) |
| `docs/` | Design notes (pricing verification, page design, next-run plan) |

## ⚡ Quick start

```bash
# 1. Clone and set up
git clone https://github.com/chrisgomes1211/ai-course-recommendation-study.git
cd ai-course-recommendation-study
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt

# 2. Configure API keys
cp .env.example .env        # then edit .env with your provider keys

# 3. Verify the cost estimate (no API calls)
python -m src.estimate_cost

# 4. Run the experiment (resumable, budget-capped)
python -m src.run_experiment

# 5. Analyse + regenerate figures
python -m src.analyze && python -m src.figures
```

**Web app (local):** `python app.py` → http://localhost:5000 — run single tests or batch runs; no API calls until you press a button. Settings all come from `config.yaml`.

## 💰 Cost

| Run | Spend | Note |
|---|---|---|
| Run 1 (archived) | $13.59 | ceiling-effect run, excluded |
| Run 2 (incl. aborted pilots) | $34.16 | ~$0.033 per completed row |
| Run 3 | $6.82 | 206 completed trials |
| **Total** | **$54.57** | **of the $100 hard cap (54.6%)** |

## 🔁 Reproducing the numbers

```bash
python -m src.analyze     # all report tables from the CSVs
python -m src.figures     # regenerate figures/*.svg
```

Drop counts are reported as counts over planned totals (9 of 1,050 · 4 of 210) and **never imputed**; denominators = completed trials. Full data dictionary: `results/README.md`.

---

<div align="center">

MSc in AI for Business · Practicum Part 2 · National College of Ireland · December 2026

Supervisor: Victor Del Rosal · Built by Chris Crasto Gomes

</div>
