# Build log

A high-level view of how the Villagio prototype is progressing. The product code lives in a private team repository. This log tracks milestones, not implementation details.

**Stack:** Next.js · React · Tailwind CSS · shadcn/ui, built with AI-assisted development (Claude Code)

---

## December 2026

### Dec 4: version frozen for evaluation
- **Snap-to-List is frozen** as the reference version for the ESSEC individual AI project (git tag `gel-2026-12-05`): prompt v6, activity recognised on 100 % of the 33 test items, no size invented at high confidence, 4.6 s p90, about $0.001 per listing. Any later improvement will be measured and reported as "after freeze", so the evaluated numbers stay true.

### Dec 4: real second-hand prices, test traffic kept apart
- **Market prices from real listings.** 202 second-hand listings collected from Leboncoin for 20 common items, by size band where size changes the price (violins, guitars, football boots, hockey skates). Lots, accessories sold alone, duplicates and outliers (a €5,000 concert violin) were removed. The suggested price is now a real market median: a 3/4 violin in very good condition → €93 (listed between €74 and €115). When the size cannot be read on the photos, no price is suggested rather than a wrong one.
- **Team tests no longer pollute the learning signal.** Every analysis and correction is tagged with its environment and whether it is a test (team visit, or anything before the clubs launch). The correction report shows only real parents by default.
- **Demo listings cleaned up.** Two listings outside our positioning (an adult jigsaw puzzle, a toy tool set) were removed, and five demo prices were brought in line with the observed second-hand medians, so the prototype shows the prices the app itself would suggest.
- **Prices parents set feed the price base.** When no price was suggested and a parent publishes one, the report lists it, ready to be added to the market data after review: the price base grows with usage, without manual collection.

### Dec 3: Snap-to-List live in production, market-based pricing, simpler publishing
- **Live.** The AI listing assistant now runs on the deployed site. The first real tests behaved as intended: a kit photo was read correctly (product, brand, size label) in about 3 s, and a screenshot of an online shop was rejected with a request for real photos instead of a made-up listing.
- **The site fills itself.** 23 new listings (drum kit, rugby headgear, ballet set, clarinet, fencing jacket, rackets, craft kits, kids' bike…) were created from the team's own photos with Snap-to-List, then reviewed. Every photo was checked: gear only, no child, no readable name, no home interior. The prototype now shows 31 listings (29 after the Dec 4 clean-up).
- **A measured before / after on the prompt.** Five prompt versions, each evaluated on the full test set (33 items). The production prompt (v5) writes descriptions like a seller (0 of 21 mention "the photos", vs 7–13 for v1), recognises every instrument, and keeps type, brand, colour and size at their best level. One version fixed a problem but created another; another passed the first 21 items but failed on new ones — only measurement caught both.
- **Evaluation extended to 21 items.** Product type 95 %, brand 95 %, colour 100 %, size 95 %, p90 latency 4.6 s, about $0.001 per listing. Two "errors" turned out to be the model being right: the brands were printed on the box and on the bike frame.
- **Market-based price suggestions.** The suggested price comes from second-hand prices observed on real listings, per item and per size band where size really changes the price, adjusted for condition, with a range. If the size matters but cannot be read, no price is suggested rather than a wrong one.
- **Honest measurement and learning from parents.** Each prompt version is now measured twice on all 33 items, with made-up brands or sizes counted apart from mere misses; v6 lifted activity to 100 % and is live. Condition is always confirmed by the parent with one tap, and brand and size are pre-filled only when the model is confident. Every correction parents make before publishing is stored (EU, server-only, no photos) and reported per field — the real-world accuracy signal.
- **Learning loop live in production.** Analyses and parents' corrections are now written to a database hosted in the EU (Paris region), reachable only by the server, with no photos and no names. Verified on the deployed site: a test analysis (rugby headgear, read correctly in 4 s, about $0.0008) was recorded, then deleted.
- **Publishing that never blocks.** Size is now one free-text field (« 150 cm », « 11-12 ans », « M », « pointure 34 »); left empty, the listing shows « Taille unique ». The helmet and protection questions were removed from the form to keep listing fast.

## November 2026

### Nov 16: Snap-to-List, AI-prefilled listings (built)
- **From photos to a prefilled form.** One to three photos and an optional hint; the existing form comes back prefilled, with uncertain fields framed « À vérifier » or « Non détecté ». If the analysis fails, the manual form is untouched.
- **Safety by design.** The API key stays on the server, location data is stripped from photos, and any child's name read on a sewn label is removed from the text and never logged.
- **Measurable from day one.** Every analysis is logged with model, prompt version, latency and cost, and an evaluation harness scores each field on a fixed test set.

### Nov 5: families and activities, two-screen publishing
- **Families and activities.** One shared catalogue structures the whole product. It has four families (Sport, Dance, Music, Arts), each with its activities, and it drives publishing, search and link previews.
- **Sizes the way parents say them.** Each kind of gear gets its own size logic: shoe size, clothing height in cm, instrument fractions (1/2, 3/4…), hockey ranges, helmet sizes. The common values are one tap away.
- **Publishing in two screens.** The listing flow went from several steps down to two. The activity is suggested automatically from the title. The faster a parent can list, the more listings the marketplace has.
- **Helmet safety shown to the buyer.** When an item is a helmet or protective gear, the seller states its safety standard and year, and both are shown on the listing. Sellers are reminded to list only gear that has never taken a hit and is still within its lifespan. This brings the *guides & labels* differentiator into the product itself.

### Nov 4: design system v1 and club spaces
- **Design system v1.** Brand guidelines, logo, icon set, and every page redesigned from the mockup. The signature element is *« L'étiquette »*, the name label passed from one child to the next. Colour, type and contrast rules are written down, so the product stays consistent as the team grows.
- **Brand homepage.** Campaign card, a "pass it on" banner, real gear photography and a desktop layout. The demo photos were checked one by one: gear only, no children, no names.
- **Club spaces (demo).** A club directory, a page for each club and access with a club code. This is the core differentiator from the product strategy, now clickable. Public club pages show only a counter of relays between families. Parents' names stay visible to club members only.

### Week of Nov 3: search, sharing and richer listings
- **Share to WhatsApp, with rich link previews.** Every listing generates its own branded preview card when it is shared. Parents already coordinate in club and class WhatsApp groups, so a listing that looks good there is Villagio's first organic distribution loop.
- **Richer listing details.** A clear condition scale (from "new with tags" to "fair", each with a one-line definition), brand and model, a negotiable flag and the original retail price, which shows the parent how much they save compared to buying new.
- **Give it away.** Parents can list an item for free. Passing outgrown gear on to the next family is core to the community spirit, and it seeds supply early on.
- **Search page with filters.** Parents can browse listings and narrow them down to find the right item quickly.
- **New activity: ice hockey.** A dedicated gear catalogue, helmet safety-standard guidance and sample listings, including the hockey bag. This tests how easily Villagio extends to a new activity, using the activity-specific *guides & labels* approach.
- **Platform maintenance.** The framework was kept up to date with the latest security release.

## October 2026

### Week of Oct 27: first screens and the publish flow
- **Homepage V0 and listing page.** These are the first end-to-end screens of the marketplace.
- **Homepage art direction.** Signature label, typography and colour palette, aligned with the brand: warm, reassuring and practical.
- **"Publish a listing" flow.** The seller journey from photo to published listing.
- **Photo upload done right.** Instant preview, support for iPhone photos (HEIC) and clear error messages. A small detail, but it removes a lot of friction for parents listing from their phones.

### Week of Oct 14: foundations
- The team set up the project foundations: the framework, the design-system components and the shared development conventions.

---

**Next up:** opening to the first clubs, a weekly review of parents' correction rates (condition first), local search by club and neighbourhood.
