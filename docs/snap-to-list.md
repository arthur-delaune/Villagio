# Snap-to-List: an AI-prefilled listing from 1–3 photos

> A parent takes up to three photos of outgrown gear. A multimodal model reads the item, and the existing listing form comes back prefilled. The parent checks, corrects and publishes.

This is also my individual ESSEC project (*Personal Project Using AI*, track 3: AI-powered application). The product code lives in the team's private repository; this page documents the product decisions, the architecture and the evaluation.

---

## Why it matters

Supply is the bottleneck of any C2C marketplace. Every second a parent spends typing a listing is a reason not to list. Villagio already cut publishing down to two screens; Snap-to-List removes most of the typing.

| Without | With Snap-to-List |
|---|---|
| Type the title, pick the activity, look for the size label, write a description | Take photos, tap **« Générer mon annonce »**, check the highlighted fields |

**What the AI must get right, in priority order:** product type, brand, colour, and the size when a label is visible. Condition is always confirmed by the parent.

## User flow

1. **Snap.** Under the photo picker: an optional hint (« ex. : karaté, porté 1 an ») and the **« Générer mon annonce »** button.
2. **Review.** The existing form opens prefilled. Fields the model is unsure about (confidence < 0.7, or nothing detected) are framed **« À vérifier »** or **« Non détecté »**. Size is written in plain words in a single free-text field (« 152 cm », « Pointure 34 », « 10 ans », « M »); it is never mandatory, and an empty size shows « Taille unique ».
3. **Publish.** Unchanged flow. Afterwards, « Passer le relais d'un autre article » loops back to step 1.

**Fallback.** If the analysis fails or takes more than 15 s, the parent sees a single sentence and the empty manual form. If the photos show no recognisable gear (a screenshot of an online shop, a blurry shot), nothing is prefilled and the parent is told which photo would help. The manual form always works.

## Architecture

```
Browser ── 1–3 photos (HEIC → JPEG, ≤ 1568 px, location data stripped) + hint ──▶ POST /api/listings/analyze
                                                                                   │
                                                          one multimodal model call, strict JSON schema
                                                          server-side validation, one retry if invalid
                                                          deterministic price rule (not the model)
                                                          log: model, prompt version, latency, tokens, cost
Browser ◀──────────────── prefilled draft + flags + price logic ───────────────────┘
```

- **The API key never leaves the server.** The browser only talks to our own endpoint.
- **One call per analysis**, all photos together. Model name and prompt version are configuration and are logged with every result, so before/after comparisons stay valid.
- **The output contract is generated from the product catalogue** (activities, size kinds, condition scale): the form and the model can never disagree on a category.
- **Model:** Claude Haiku 5.5, chosen for latency and cost.

## Product and safety decisions

| Decision | Why |
|---|---|
| **Never invent a brand or a size.** Not visible → `null`, confidence 0 | A wrong size is worse than an empty field: it costs a failed hand-over |
| **Confidence drives the UI**, not the other way round | The parent's attention goes only where it is needed |
| **Children's names are removed.** Kids' gear often carries a sewn name label. The model reports names it can read; they are stripped from the text, never sent to the browser, never logged | Brand rule: no child's name on a public page |
| **Price is computed from the market, not generated** | A model's price is unexplainable; a median of real second-hand listings can be shown and trusted |
| **No price rather than a wrong price** | When size changes the price (a 1/4 vs. a 4/4 violin) and the size is unreadable, no suggestion is made |
| **Publishing never blocks** | Size is free text and optional; a parent who does not know the size can still list |
| **Condition is always confirmed by the parent** | The model is right about condition only about 6 times out of 10, so its suggestion is highlighted but never pre-selected: one tap to confirm |
| **Brand and size are pre-filled only above 0.7 confidence** | Below that, the field stays empty and flagged; on 33 items × 2 runs, no brand or size was invented at or above that threshold |
| **No new colours, no new menus** | The review screen uses the existing design system; listing must stay fast |
| **"Fields edited by the parent" is logged at publication** | It is the real-world accuracy signal, beyond the test set |

## Evaluation

A fixed test set, run through the same endpoint as the app, scored field by field against a hand-written ground truth.

**Test set (33 items).** 7 demo photos and 26 of the team's own items: judo gi, violin, football boots, guitars, hockey skates, bike helmet, painter's box, keyboard, track jackets, leggings, drum kit, rugby headgear, ballet set and shoes, acrylic paint set, pottery kit, football kits, bugle, clarinet, kids' bike, fencing jacket, tennis and padel rackets, swimming cap and goggles, bead and toy tool kits, a puzzle.

### First results (prompt v1, 3 Dec 2026, first 21 items)

| Field | Baseline `eval-v1` (10 items) | Extended `eval-v1.2` (21 items) |
|---|---|---|
| Product type | 90 % | **95 %** |
| Brand | 100 % | **95 %** |
| Colour | — (not yet measured) | **100 %** |
| Size | 100 % | **95 %** |
| Condition | 40 % | 52 % — always flagged for the parent |

| Latency p90 | Mean cost per listing |
|---|---|
| **4.6 s** (target < 10 s, with up to 3 photos) | **≈ $0.001** |

**What this shows.** The model reads what is printed on the item — including brands on a box or a bike frame that the human ground truth had missed at first — and when it hesitates, the interface says so. **Remaining errors:** one misread brand (« Skifty » for « Skirfy »), one size estimated from proportions (flagged as uncertain), one debatable product type. **Limits:** 21 items is still a small sample, condition labels are a human judgement, and answers vary slightly between runs.

### What real calls caught that a mock could not

- The API rejected one form of the JSON schema (a nullable enum) — fixed before the baseline.
- The model sometimes wrapped the title in the structure of the scored fields (`{"value": …}`) — now unwrapped deterministically, so raw JSON never reaches a parent.
- A screenshot of an online shop produced the title « Photo non exploitable » — the form is now left untouched in that case.

## Improving the prompt: a measured before / after

Same model, same items, only the prompt changes. Each version was run on the full test set; answers vary from one run to the next, so results are read with that margin.

| | v1 (baseline) | v2 | v3 | v4 | **v5 (in production)** |
|---|---|---|---|---|---|
| Change | — | condition rubric, seller-style descriptions | + no "photo" wording, capped condition confidence | narrower "not gear" rule | **"not gear" rule removed** |
| Original 21 items, mean per field | 91–92 % | 94 % | 90–93 % | 88 % | **89 %** |
| 12 new items, mean per field | — | — | 75 % | 79 % | **85 %** |
| Descriptions mentioning what is missing or "the photos" | **7–13 / 21** | 9 / 21 | 1–2 / 21 | 1 / 21 | **0 / 21** |
| Condition | 57–62 % | 76 % | 62–67 % | 62 % | 52 % |

**What the iterations taught.**
- **The clearest gain is the descriptions**: they now read like a seller's listing ("Aucun défaut apparent.") instead of an analysis report.
- **v2 fixed one problem and created another**: its condition rubric made the model write "no visible defect on the photo". Only the description metric revealed it; v3 fixed it.
- **v3 introduced a regression that only new items exposed**: a rule meant to reject non-gear photos made the model reject a clarinet photographed in a kitchen. v4 narrowed the rule (and then rejected a bugle); v5 removed it. The rule was unnecessary: when photos show no item for sale, the model already returns "nothing recognised", and the interface then prefills nothing.
- **Condition stays the weak field** (around 60 %), but every remaining condition error is under the confidence threshold, so the parent is always asked to check it.

### Stricter measurement and v6 (in production)

Before going further, we tightened how a version wins. The same prompt run twice on the same items moved by up to **3 points on the mean** and **5 points on condition**. Any smaller gain is noise.

**The rules we now apply:**
- **Full test set, repeated runs.** Every version runs on all 33 items, twice, and is compared on the average of the two runs.
- **A version wins only if** its gain on the targeted metric exceeds the run-to-run spread, with no regression beyond that spread elsewhere.
- **Serious errors are counted apart.** For brand and size, an **invention** (a value that is wrong, or given when nothing is readable) is separated from a **miss** (left empty when a label was readable). Misses are tolerated, since the parent fills them in. Inventions are not.
- **A frozen hold-out.** The 33 items are split once (23 for tuning, 10 for control) so that any future automated tuning can be checked on items it never saw.

| 33 items × 2 runs | v5 (reference) | **v6 (in production)** |
|---|---|---|
| Change | — | Always pick the most specific activity in the catalogue |
| **Activity** | 88 % (85–91) | **100 % (100–100)** |
| Product type · colour | 100 % · 100 % | 100 % · 100 % |
| Brand · size | 94 % · 91 % | 94 % · 92 % |
| Size invented with confidence ≥ 0.7 | 0 | **0** |
| Brand invented with confidence ≥ 0.7 | 0 | 0.5 (one item, see below) |
| Latency p90 | 4.6 s | 4.6 s |

**Targets** (set before measuring v6): no brand or size invented with confidence ≥ 0.7; activity ≥ 95 % when confidence is ≥ 0.7; p90 latency under 6 s. All are met except one open case: a brand read as « Skifty » instead of « Skirfy », in every version, with a confidence that hovers around the threshold.

### Two decisions the data forced

1. **Stop tuning condition with the prompt.** Across six versions condition moved between roughly 50 % and 76 %, with errors in both directions, and the model itself rated its confidence below 0.7 on 30 of 33 items. This is not a prompt problem: wear is hard to judge from phone photos, and even the human labels are a judgement call. **Condition is now never preselected.** The AI's suggestion is highlighted as « suggéré », and the parent must confirm it with one tap.
2. **Move the size safeguard from the prompt into the code.** The prompt already forbade guessing a size, yet low-confidence estimates (« 14 pouces » for a bike, « 20 » for a jersey) still appeared. Size is now prefilled only at confidence ≥ 0.7, in the form and in the price calculation. A rule written in code holds; a rule written in a prompt is a request.

**One more lesson:** when we checked the photos behind the "errors", several brands the model was penalised for (on a paint box, a pottery kit, a bike frame, swimming goggles) were printed on the item and missing from our own labels. Before improving the model, we had to fix the ground truth.

### Measuring honestly on a noisy bench

The same prompt run twice does not give the same numbers (up to 5 points apart). From v5 on, every version is measured on **all 33 items, twice**, and kept only if it beats the reference by more than the gap between runs, on the metric it targets, without regressing elsewhere. Brand and size errors are split into **inventions** (a wrong or made-up value — the serious kind) and **misses** (an empty field where a value was readable — tolerated, the parent completes it). A fixed random split sets aside 10 holdout items for future automated tuning.

| | v5 (reference) | **v6 (in production)** |
|---|---|---|
| Activity | 88 % (85–91) | **100 % (100–100)** |
| Brand or size invented at confidence ≥ 0.7 | 0 | 0 for size; one recurring misread brand whose confidence hovers around the threshold |
| p90 latency | 4.6 s | 4.6 s |

## Learning from parents in production

Every analysis, and the listing that follows, is stored (EU region, server-only access, no photos, no names): what the AI proposed, its confidence, and what the parent finally published. A report gives the **correction rate per field** — the real-world accuracy signal, beyond any test set — and watches for **anchoring** on condition: if parents almost never change the suggested condition while the model is right only about 6 times out of 10, they are confirming without looking, and the suggestion will be removed. Corrected listings will feed the test set, so it grows with real usage.

## Market-based price suggestion

The suggested price is a **median of real second-hand listings**, collected from marketplaces (202 Leboncoin listings for 20 items on Dec 4, 2026; there is no public API to call live):

1. The item is recognised from the product type the model returns; the size band is used only where size really changes the price (instrument fractions, child vs. adult shoe sizes, skates).
2. If the brand is detected and at least 3 observed listings share it, only those are kept.
3. Each observed price is brought back to a « good condition » equivalent; the median is then adjusted to the item's condition, and the 25th–75th percentile range is shown.
4. With fewer than 3 observations, it falls back to new price × condition coefficient, or makes no suggestion.

What the parent sees: « Se vend 14 à 17 € d'occasion (3 annonces, pointure enfant, relevé déc. 2026) · très bon état → 17 € ». The condition coefficients are hypotheses, to be recalibrated as observations accumulate.

## Next

1. **Refresh price observations** every 3–6 months (first collection: 202 Leboncoin listings, 20 items, Dec 4), and add the prices parents set when none was suggested.
2. **Watch the parents' correction rates** weekly, starting with condition (anchoring) and brand.
3. **Grow the test set from corrected listings**, so that measurement reflects real usage rather than a curated sample.
