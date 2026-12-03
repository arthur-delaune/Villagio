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
2. **Review.** The existing form opens prefilled. Fields the model is unsure about (confidence < 0.7, or nothing detected) are framed **« À vérifier »** or **« Non détecté »**.
3. **Publish.** Unchanged flow. Afterwards, « Passer le relais d'un autre article » loops back to step 1.

**Fallback.** If the analysis fails or takes more than 15 s, the parent sees a single sentence and the empty manual form. The manual form always works.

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
| **Price is computed, not generated** | A model's price is unexplainable; a rule can be shown and trusted |
| **No new colours, no new menus** | The review screen uses the existing design system; listing must stay fast |
| **"Fields edited by the parent" is logged at publication** | It is the real-world accuracy signal, beyond the test set |

## Evaluation

A fixed test set, run through the same endpoint as the app, scored field by field against a hand-written ground truth.

**Test set (10 items).** 7 demo photos (judo gi, violin, football boots, classical guitar, hockey skates, bike helmet, painter's box) and 3 real items with a readable size label (electronic keyboard, track jacket, turf football shoes). One multi-item photo was excluded: multi-item listings are out of scope for V1.

### Baseline `eval-v1` (prompt v1, 3 Dec 2026)

| Field | Accuracy | Reading |
|---|---|---|
| Activity | **100 %** | Including one item where the model was unsure and the field was flagged |
| Product type | **90 %** | One debatable miss (box easel vs. painter's box) |
| Brand | **100 %** | 6 brands found, none invented on the 4 items without a visible brand |
| Size | **100 %** | Both readable labels read (152 cm, EU 34); nothing invented on the other 8 |
| Condition | 40 % | The model defaults to « bon état » with low confidence, so it is flagged 9 times out of 10 |

| Latency p90 | Mean cost per listing |
|---|---|
| **4.4 s** (target < 10 s, with up to 3 photos) | **≈ $0.0009** |

**What this shows.** The model reads what is there and does not make things up; when it hesitates, the interface tells the parent. **Limits:** 10 items is a small sample, only 2 had a readable label, condition labels are a human judgement, and answers vary slightly between runs.

### What real calls caught that a mock could not

- The API rejected one form of the JSON schema (a nullable enum) — fixed before the baseline.
- The model sometimes wrapped the title in the structure of the scored fields (`{"value": …}`) — now unwrapped deterministically, so raw JSON never reaches a parent.

## Next

1. **Colour in the evaluation.** The model already returns it; the ground truth and scoring will measure it.
2. **Market-based price suggestion.** Median second-hand price observed on real listings, per item and per size band where size actually changes the price (instrument fractions, child vs. adult shoe sizes), adjusted for condition, with a range: « Se vend 12 à 18 € d'occasion · bon état → 15 € ». Fallback to new price × condition coefficient when no observation exists. Still deterministic and server-side.
3. **Prompt v2**, measured against `eval-v1`: better condition estimates, no "size not visible" sentences in public descriptions, no English words, no contradictions.
