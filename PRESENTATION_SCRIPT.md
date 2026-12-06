# Presentation + Artefact Demo — full spoken script

**Use:** Presenter View beside this file. `[STAGE DIRECTIONS]` in brackets — don't read those aloud.
**Timings:** talk ≈ 10–11 min · demo ≈ 7–8 min · total ≈ 18 min (spec: 10 + 5–10) ✅
**Opening:** the office story → pivot → orientation (replaces the old definition-first opener)
**Words to never say:** proves · confirms · causally. **Always:** *support for H1 · consistency · tendencies*.

---

# PART 1 — SLIDES (~10 minutes)

> ⏱️ Time codes from S4 onward include the ~15 s the story opening adds — fine-tune on your timed dry run; the order and content don't change.

## S1 · Title — story opening [0:00–0:50]

Good morning. I'm Chris Crasto Gomes, and my project is **"Which Offer Does the AI Choose?"**

But let me start with something that happened in my office. We spent years learning what makes Google recommend a product page — every metric, every lever, every tweak. Then one day someone asked ChatGPT for a product recommendation — and **nobody in the room knew what it would read on the page.** All that optimisation knowledge, suddenly aimed at the wrong machine.

*That* question — what does the AI actually read? — is what this project set out to answer.

## S2 · What is this project? [0:50–1:15]

The answer, in one line: I tested **which course-page features make an AI assistant recommend a course** — five fictional pages, seven AI models, one thousand two hundred and forty-seven trials. Four things: the problem, the experiment, the results, and what it means.

## S3 · Why this matters [1:15–1:55]

That was one office — but the problem is much bigger. LLMs increasingly choose on people's behalf — which course, which product. For an SME selling a course online, these AI recommendations are becoming the shop window — but the seller has no idea what the AI actually reads on their page. And we can't simply ask the model *why*, because explanations given after a decision can rationalise it — that's well documented (Turpin et al., 2023). So the trustworthy data is the choice itself. That gives the research question — the one approved on 1 October: **when a prospective learner asks an AI assistant to choose between competing SME online-course offers, which page features most influence which offer the assistant recommends?**

## S4 · The selling point [1:45–2:30] ⚡ CLICK at the hook

Before the method — why anyone should care. Three things. **For SME sellers:** three concrete page edits move AI recommendations — rating, credentials, price. **For the field:** the first feature-controlled, single-variable read of low-tier recommender behaviour — every variable declared, reproducible for fifty-four dollars fifty-seven. **The product:** a live report and full replication package — any page can become an AI-visibility audit.

[PAUSE — then CLICK to reveal the navy hook line]

And here's the hook: **one feature changed — +30 points of recommendations** — from point-five percent to thirty-point-eight.

## S5 · Design at a glance [2:30–3:30]

Here's the design. Five fictional oil-painting course pages, all generated from **one machine-readable manifest** — eleven features each — and every page gets exactly one strength and one honest tradeoff, so no page wins on everything. All five pages appear together in every trial: a forced choice, order shuffled and logged each time. Seven low-tier models from **five providers** — OpenAI twice, Google twice, xAI, Xiaomi, DeepSeek — at temperature 0.1, so they're near-deterministic. After the choice, the model answers a short survey **in the same conversation**. Two runs: 1,041 completed trials in Run 2, and a follow-up Run 3 of 206 where I changed exactly one feature.

## S6 · The artefact [3:30–4:15]

This is the pipeline — one trial, end to end. The five frozen pages go in as raw HTML in a single shuffled prompt, to the model APIs, the survey follows in the same conversation, and every completed trial is appended to the CSVs that feed the cost ledger and the live report. The runner is **resumable**, has a **retry policy**, and enforces a **hundred-dollar hard cap**. I'll show it live in the demo shortly.

## S7 · The five offers [4:15–5:00]

These are the five offers. Ratings are compressed into a narrow band — 4.3 to 4.8 stars — review counts into a tight ladder, deliberately, to force real tradeoffs. (My first run had a 96 percent ceiling — this design fixed it.) **Remember this page: Canvas and Color** — the most reviews of the five, but the *lowest* rating. That combination is the lever for the second half of the talk.

## S8 · Run 2 result [5:00–5:45]

Run 2, all 1,041 trials. **No page reached the pre-registered 60 percent dominance line** — the ceiling is gone. But notice: this is not five-way balance. Artistry and Palette together take 96 percent of picks. The important sentence is this: the balance is **between models, not within models**. No model is unsure — each is decisive — they simply disagree with each other.

## S9 · Three signatures [5:45–6:30]

Per model, three stable signatures appear. **Three are credentials-first** — anchored on Artistry's Yale and MoMA profile. **Three are price-first** — anchored on Palette's $149. And **one is genuinely heterogeneous** — gpt-4.1-mini picked all five pages, and it was the only model to pick Canvas in Run 2: three times in a hundred and fifty. The exit survey agrees with the choices — reported as consistency, never cause.

## S10 · Stated vs revealed [6:30–7:00]

The survey, asked after the choice in the same conversation: description detail and review counts rate highest — 4.61, 4.56 — while badges, installment plans and price anchoring barely register, down at 2. That matches what they actually chose. But it's post-choice self-report — so it's reported as **consistency only**.

## S11 · Run 3 headline [7:00–8:00] ⚡ CLICK at the numbers

Now the heart of the study. Run 3 changes **exactly one feature**: Canvas's star rating, 4.3 to 4.6 — every other feature, and the other four pages, **byte-identical**. I compare like-for-like: the same five models that ran in both runs, on the same pages — 597 Run-2 trials against 146 in Run 3.

[PAUSE — then CLICK to reveal the big number]

Three wins in five hundred ninety-seven — point-five percent — became **forty-five of a hundred and forty-six — thirty point eight percent**. Thirty points up. Fisher's exact test, p below 0.001. Two models that only ever saw the old pages are excluded from this number and reported separately. This is **support for H1 — not confirmation**.

## S12 · Share shift [8:00–8:45]

Where did Canvas's share come from? Almost exactly **Palette's** — Palette loses 25 points, Canvas gains 30. Artistry, the leader, is statistically unchanged — p equals 0.46. So this is a **reordering of the middle, not a takeover** — Artistry still leads the pooled run at 43.7 percent. Fisher's exact is significant for both the rise and the fall; the whole model-by-page table gives a chi-square of 384.8.

## S13 · Not universal + uncertainty [8:45–9:15]

And it's honestly uncertain — this is why I say *support*. **Four of the five** like-for-like models moved toward Canvas; **gemini-3.8 did not** — it chose Artistry thirty out of thirty. With about thirty trials per model the confidence intervals are wide — Luna's 56.7 percent is really anywhere from 39 to 72. So: tendencies, counts beside every percentage, never overclaimed.

## S14 · Implications [9:15–9:45]

What does it mean? **For an SME seller:** a rating at the category floor costs your listing regardless of review volume; credentials belong high on the page; one concrete, legible price decides the price-first segment — and badges, strike-throughs and installment plans barely register. **For researchers:** choice behaviour is a property of a *population* of models — check self-reports against behaviour, declare stimulus versions, report counts with every percentage.

## S15 · Future work [9:45–10:05]

Future work: a human baseline arm; frontier models to test whether the signatures hold upward; more trials to tighten those intervals; a separating test for the review-volume bundle; replication in a second product category — and a pilot with a real SME, turning the page audit into a live engagement.

## S16 · Conclusion [10:05–10:30]

To conclude — three answers. **One: no single lever dominated** — the balance is a census of disagreeing models. **Two: stated reasons tracked choices** — as consistency only, never cause. **Three: rating was the binding constraint for the middle of the field** — support for H1: three of five hundred ninety-seven became forty-five of a hundred forty-six. Everything is checkable — the live report and the replication package are linked here. **Thank you — I'm happy to take questions.**

[STOP SLIDE SHARE — transition to demo]

---

## 🗣️ Plain-language alternates (optional — swap in any line that feels stiff)

**S4 · The selling point:**
> "For a seller: there are just three things on your page that actually change the AI's answer — your star rating, your teacher's credentials, and your price. Change those, and the recommendation changes. Everything else I tested made no difference.
> For a researcher: I tested it the fair way — one thing changed at a time, everything else identical — and the whole experiment cost just fifty-four dollars. Anyone can repeat it and check if they get the same result. Most AI studies can't offer that.
> For anyone: I didn't just write a paper — I built a live website that shows every result straight from my data, and put all my files online. Anyone can check any number for themselves. And the same system can test any product, not just courses."
> [CLICK] "And here's the hook: one small change — plus thirty points of recommendations. From point-five percent… to thirty-point-eight."

**S11 · Run 3 headline:**
> "Now the heart of the study. In Run 3 I changed exactly one thing: Canvas's star rating,4.3 to4.6 — and every other word on every page stayed copy-paste identical, not one comma different. The comparison is fair: the same five models, on the same pages —597 tries before,146 after."
> [CLICK] "Before: three wins in five hundred ninety-seven — half a percent. After: forty-five of a hundred and forty-six — thirty percent. That's a thirty-point jump from one small change. A statistics check says the odds of this being luck are less than one in a thousand. Two models are left out — they only ever saw the old pages, so including them would be unfair; they're reported separately. And the careful wording: this supports my hypothesis — it doesn't prove it."

**S15 · Future work:**
> "Future work — six next steps. First, put humans to the same test: do people choose the same pages the AI does? Second, test the expensive frontier models — do the big models share the same habits as the cheap ones? Third, run more trials so the numbers get tighter. Fourth, isolate review volume — reviews and rating travelled together, so next I change only the review count. Fifth, replicate in a different category — hotels, shoes. And sixth — a pilot with a real SME: fix their page, measure the real before-and-after. That's where the research becomes a service."

**S16 · Conclusion:**
> "To conclude — three answers. One: no single page won everything — and the balance isn't confusion. It's three different camps of models disagreeing: three always pick credentials, three always pick price, one wanders. Two: when I asked the models why, their answers matched their choices — but since they answered after deciding, I report it as consistency, not cause. Three: the weak page was held back by its low star rating — change only that, and it went from three wins in five hundred ninety-seven to forty-five of a hundred and forty-six. That supports my hypothesis. Everything here is checkable — the live report and all my files are linked on this slide. Thank you — I'm happy to take questions."
> [SLOW DOWN — one beat per answer. On "Thank you": stop talking, look at the camera, let the silence sit.]

---

# PART 2 — ARTEFACT DEMO (~7–8 minutes)

**Transition line:** "Now let me show you the artefact live — one trial, end to end, the same path as Figure 1."

> 🚫 **NEVER type `python -m src.run_experiment` or start the Flask run during recording** — it spends real money and appends rows to your finished dataset. Show files, don't execute runs.

**GitHub repository (share this tab for Stop 0):** https://github.com/chrisgomes1211/ai-course-recommendation-study

## Stop 0 · The repository — whole system in 60 sec [start of demo]

*[Share the browser tab with the GitHub repo open]*

"Everything starts here — this is the **whole artefact, public**. Organised by what it does:

- **`pages/`** — the five course pages and the feature manifest that defines them;
- **`prompts/`** — the exact prompts sent to the models, so any trial can be replayed;
- **`src/`** — the runner: scheduling, retries, resume, the budget cap;
- **`config.yaml`** — the model set, the prices, the hundred-dollar cap;
- **`results/`** — both trial CSVs, the cost ledger, the data documentation;
- **`templates/`** — the live report that renders everything from those CSVs.

Every folder maps to a part of the report — and it's all here, so anyone can check or rerun it. Now let me show you one trial, end to end."

## Stop 1 · The stimulus [~90 sec]

First, the stimuli. This is **Canvas and Color** — one of five course pages. The most reviews of the five, two hundred and sixty — but the lowest rating, 4.3. Everything on this page comes from the manifest.

`[Ctrl+U or right-click → View Page Source]`

And this raw HTML is **literally what the model receives** — no rendering, no JavaScript, byte-identical values for every model. That's why screenshots weren't an option: every model has to read the same exact numbers.

## Stop 2 · The runner [~90 sec]

Second, the runner — `src/run_experiment.py`. Three things to notice:

- The **retry policy** — up to three attempts for the choice, ten for the survey, exponential backoff;
- **Resume** — it skips completed cells, so an interrupted run continues from the last CSV row without repeating anything;
- The **budget** — a hard hundred-dollar cap, enforced in code.

Resumable, auditable, capped.

## Stop 3 · One row of the dataset [~2 min]

Third — one row. This is `results/results.csv` — a thousand and forty-one rows. Here is a single trial:

- **`which_page_won`** — the choice;
- **`page_order`** — the shuffled order as sent (this is how position bias stays auditable);
- tokens, latency, **`total_row_cost_usd`** — this row cost a fraction of a cent;
- **`choice_attempts`** — the retry trail;
- and **`choice_reasoning`** — the model's own stated reason for its pick.

So the pick, the stated reason, and the price are **one record**. Every number in the report reads from exactly these rows.

## Stop 4 · The live report [~90 sec]

Fourth — the live report. `[open the onrender.com/report tab]`

Every table here is rendered **directly from those CSVs** — the win shares, the per-model distributions, the Run-3 comparison. The web page and the paper cannot drift apart, because they share one source. *(If the page is asleep, it wakes in about fifty seconds — I pre-loaded it before recording.)*

## Stop 5 · The ledger [~60 sec]

Fifth — the cost ledger: `results/cost_ledger.md`.

Run 1: thirteen-fifty-nine. Run 2: thirty-four-sixteen. Run 3: six-eighty-two. **Total: fifty-four dollars fifty-seven of the hundred-dollar cap** — every row priced, provider receipts retained.

And that's the loop: **stimulus → runner → CSV → report → ledger — every number in the report traces back to these files, and the whole package is on GitHub.** Thank you — that's the artefact.

[STOP RECORDING]

---

## 🗣️ Simple-language demo script (use if the formal one feels stiff)

**Intro:** *"Now let me show you the actual project — one decision, start to finish."*

**Stop 0 — the project folder (online):**
> *"This is the whole project, open to everyone online. Six parts: **pages/** — the five test pages; **prompts/** — the exact words I sent to the AI; **src/** — the program that runs the test; **config.yaml** — the settings: which models, how much money it may spend; **results/** — all the results, the data files and the money list; **templates/** — the website that shows everything. Everything has its place — like a tidy kitchen."*

**Stop 1 — the test page:**
> *"This is one of the five pages — Canvas. The most reviews, two hundred and sixty — but the lowest star rating,4.3. Now look at the page source: this is exactly what the AI receives — just the text of the page, no pictures loading, no tricks. And every model gets the exact same text."*

**Stop 2 — the program:**
> *"This is the program that runs the test. Three things it does well: if something fails, it **tries again** — up to three times — instead of giving up; if it stops halfway, it **starts where it stopped** — no work done twice; and it has a built-in **money limit** — it can never spend more than a hundred dollars."*

**Stop 3 — one line of data:**
> *"One line equals one trial — one decision by one AI. On this line you can see: which page won, in what order the pages were shown, how much this trial cost — a fraction of a cent — how many tries it needed, and the AI's own explanation of its choice. The choice, the reason, and the price — all in one line."*

**Stop 4 — the website:**
> *"This is my results website. Every table here is **calculated straight from those data files** — I never typed a number in by hand. That's why the website and my paper can never disagree."*

**Stop 5 — the money + close:**
> *"And this is where the money is recorded — each run and its cost: **fifty-four dollars fifty-seven** out of the hundred I was allowed. So the loop is: page → program → data file → website → money list. **Every number in my report comes from here. Thank you — that's the artefact."***

[STOP RECORDING]

## ✅ Pre-flight checklist (before you hit record)

- [ ] Render the live report tab in advance (cold start ~50 s) — keep it open
- [ ] Open in separate tabs/windows: `pages/canvas_color.html`, `src/run_experiment.py`, `results/results.csv`, live report, `results/cost_ledger.md`
- [ ] Close everything else — notifications OFF, airplane mode if phone nearby
- [ ] Read Part 1 aloud once, timed; then Part 2 once, timed
- [ ] Record in Teams (camera optional — voice + screen matter), take a breath, go
- [ ] After: get the link → paste into `Video_Presentation_ChrisCrastoGomes.docx` → Part 6 ready

## 🎯 If you stumble

- [ ] Freeze, breathe, repeat the sentence from the top — no "sorry"s
- [ ] Lost your place in the script? Look at the **slide headline**, not the script — the notes in Presenter View are your safety net
- [ ] You can record in two takes and stitch verbally: "…and that's the report. Now, the artefact." — totally acceptable
