# Meta Ads Playbook: Funnel System + 2026 Andromeda Reality

> Base system distilled from Sannidhya Baweja's "Increase the ROAS of Your Facebook Ads" (funnel architecture, diagnostics, scaling). Updated July 2026 for Meta's Andromeda/GEM era. Where the two conflict, the 2026 section wins; the diagnostic logic and funnel thinking remain timeless.

---

## PART A: The 2026 reality (read first, it reframes everything below)

**Andromeda** (Meta's AI ad delivery engine, fully rolled out late 2025) replaced audience-based targeting with **creative-based targeting**. The system reads the creative itself to predict who should see it. Consequences:

1. **Creative is the targeting.** Interest stacks and lookalike layering barely move performance anymore. The three levers that matter: creative diversity (15-20 active ads with different hooks/formats/angles), simplified structure, clean signal.
2. **Advantage+ Shopping (ASC) is the default** for e-commerce at meaningful budget (roughly $100+/day or Rs. 8,000+/day): ~17% lower CPA than manual structures. Feed it at least 6 strong creatives, ideally 10-15.
3. **Signal quality is non-negotiable**: Pixel + Conversions API (CAPI) running together, Event Match Quality above 7. For any brand spending over Rs. 1-2L/month, CAPI is mandatory. Minimum event stack for ecom: PageView, ViewContent, AddToCart, InitiateCheckout, Purchase. For leads: PageView, ViewContent, Lead.
4. **Spend split**: ~70% prospecting / 30% retargeting is the proven D2C baseline (India's top D2C brands run 60-70% prospecting).
5. **Creative refresh every 3-4 weeks** (fatigue arrives faster now). Weekly refresh among top Indian D2C brands.
6. **UGC and "ugly" ads win**: shot-on-phone customer testimonial content converts 2-3x better than polished brand video in D2C, especially skincare/personal care. This confirms the book's "the more amateur it looks, the better it performs" rule.
7. **Reels-first**: Reels placements run 15-35% cheaper CPM than Feed in India with higher engagement. Vertical, fast, hook in first 2 seconds.
8. India D2C ROAS bands 2026: **2.4x to 4.8x** depending on category and maturity. Use as sanity check, not promise.

What survives from the classic playbook: funnel logic (TOFU/MOFU/BOFU messaging), the retargeting windows, the diagnostic dashboard, learning phase discipline, scaling method, revival sequence, and every creative principle. What is demoted: single-interest ad set testing and heavy lookalike engineering (still useful as *signal seeds* and for retargeting exclusions, no longer the core skill).

---

## PART B: Funnel architecture

**Facebook funnel** (brand-oriented, unlike the classic marketing funnel):
- **TOFU**: never heard of the brand. Split mentally into TOFU-cold (unaware of product/problem: educate) and TOFU-warm (aware of product category: differentiate). If a TOFU audience does not produce, treat it as cold and switch to awareness creative instead of offer creative.
- **MOFU**: lookalikes of best customers and high-intent actors. Warm by definition (they know the product category).
- **BOFU**: retargeting; everyone who interacted (site visitors, cart abandoners, engagers, video viewers, customers).

**Budget split**: new account 55% TOFU / 35% MOFU / 10% BOFU. Mature account 30 / 50 / 20. Brands with strong SEO/brand equity may push retargeting to 40%.

**Audience sizes**: BOFU 1.5k-50k (whatever converts). TOFU/MOFU 250k-7M, never below 100k except rare cases (and then refresh creatives weekly). Always exclude BOFU from TOFU/MOFU campaigns, and exclude BOFU audiences from each other (e.g. remove Add-to-Cart-30d and Purchasers from the Wishlist campaign) to kill auction overlap.

### Finding TOFU audiences (persona method, still useful for creative angles)
Map the customer persona's day and life: music, sports, books, food brands, relaxing activities, news sources, profession, lifestyle brands, trusted pages, motivational figures, entertainment, hobbies. In 2026 this list drives **creative angles and copy vocabulary** more than targeting inputs. "Contained Procrastination": spend a timeboxed 10 minutes walking through one persona's typical day, then their vacation day; the angles surface over the next day.

### BOFU audiences that print money (with windows)
1. **Cart abandoners**, 4 windows: 2-day, 3-7 day, 8-15 day, 16-30 day. Typical ROAS order: 2-day > 3-7 > 16-30 > 8-15. Merge a dead window into its neighbor (8-30) to grow the pool and cut CPM.
2. **Wishlist adds**: same windows, more aggressive offer (lower intent). Pair with push notifications carrying 5-10% off.
3. **Visitors by time on site** (top 5% / 10% / 25%): best for lead-gen and high-AOV. Small traffic: top 25%. Big traffic: top 5%.
4. **Upsell/cross-sell customer lists**: upload lists manually (post-iOS Pixel data alone is unreliable). Cool-off before re-selling: ecom typically 7-15 days, sometimes 40-60; category-dependent (F&B weekly, apparel 40-50 days, car finance years). Never resell the same product to a one-time-need buyer; sell the complement or warranty.
5. **Email list**: watch channel cannibalization; run one month, compare blended revenue vs email channel dip.
6. **Post/ad engagers**: 30-day window is the sweet spot (shorter raises CPM, longer kills CR). Big budgets: split 0-15 and 15-30.
7. **Video viewers**: retarget 75%-watchers with a limited-time offer (50% for short/broad videos).

### MOFU audiences
1. **Super lookalike of purchasers**: club 0-1%, 0-2%, 0-3%, 0-4% lookalikes into one saved audience, exclude existing customers. Historically beat plain 0-4% ~90% of the time.
2. Lookalike of cart abandoners or top-5% website visitors (B2B).
3. Lookalike of email list, video viewers (95%-watch source ideally, 75% practically, 180-day window, 5000+ source size), instant experience engagers.
- Source audience minimum ~1000, prefer bigger sources over higher-intent-but-tiny sources.
- 2026 note: run these as signal seeds and tests; ASC broad usually wins at scale.

---

## PART C: Account structure

**Discovery phase** (finding what works), three valid structures:
1. One campaign per audience (1 campaign = 1 ad set = 1 audience): cleanest reads, most overhead.
2. One ABO campaign, one audience per ad set, budget set per ad set.
3. One CBO campaign, audiences in separate ad sets with minimum-spend floors. Best at controlling auction overlap. Keep audience sizes comparable inside one CBO or the big one eats everything.

Name and group campaigns by funnel stage (TOFU/MOFU/BOFU) and only compare like with like: TOFU CPC vs TOFU CPC, never TOFU vs BOFU (TOFU has cheaper clicks, BOFU has cheaper conversions).

**Consolidation phase**: club proven TOFU audiences into one ad set/campaign, same for MOFU (often skip clubbing BOFU). Optionally go granular on winning attributes (age/gender/location/daypart/placement) with dedicated budget and hyper-personalized creative; use dynamic UTMs + backend data since Ads Manager breakdowns undercount.

**2026 default end-state**: 1 ASC campaign (prospecting, 10-20 creatives) + 1 retargeting campaign (BOFU windows) + 1 always-on creative-testing campaign on the best audience. That testing campaign is the single most important habit: it builds the reservoir of proven creatives you fall back on when anything dies.

**Objectives**: conversions (sales) almost always; catalogue/Advantage+ catalog for ecom; traffic or reach only at massive budgets as CPL experiments.
**Bidding**: default lowest cost. Caps give 2-3 days of false comfort. Cost cap is a revival tool only.

---

## PART D: Learning phase discipline

- Exit requires ~50 optimization events per ad set per week. Budget math: (cost per event × 50) / 7 = minimum daily budget to exit in a week. Do not run experiments too underfunded to ever exit.
- **Significant edits reset learning**: any targeting change, creative change, optimization event change, new ad added, 7+ day pause, bid strategy change. Budget changes: only large ones reset.
- Tricks: pre-create extra ads inside the ad set and keep them paused; enable them later instead of adding new (no reset). Need a change? Duplicate into a new campaign, keep the old one running as fallback.
- An ad set that never hit target even one day during learning will not recover after learning. Kill it. **Exception: if CPC is excellent but CR lags, let it run; Meta finds converting pockets for cheap traffic eventually. Meta never fixes expensive traffic.**

---

## PART E: The diagnostic dashboard (memorize this)

Column order mirrors the customer journey. Left to right:
**Spend → Results → Cost/Result (north star) → Impressions → CPM → Link Clicks → CPC → CTR → ATC + Cost/ATC + ATC-per-Visitor% (custom: unique ATC / unique link clicks × 100) → Purchases + Cost/Purchase + CR + Purchase-per-ATC% (custom: purchases / ATC × 100) → Revenue → ROAS**

For ads add: post likes/comments/shares/saves, cost per engagement, and video retention (2s, 10s, 25/50/75/100%).

**The CPC × CTR quadrant** (creative diagnosis):
- CPC high + CTR low: creative not click-worthy. Replace it.
- CPC low + CTR low: they engage but will not leave the platform. Add stronger CTA/offer.
- CPC high + CTR high: click-worthy but does not stop the scroll. Add pattern interrupt.
- CPC low + CTR high: ideal. Scale it.

**Leak location logic**: CPM high vs peers = creative/audience mismatch. CPC/CTR fine but ATC% low = product page or price problem. ATC fine but Purchase/ATC% low = checkout friction (add COD/WhatsApp for high AOV, trust badges, shipping clarity).

**When to first judge**: small budget after 3 days, big budget after 5-6 days. Small budgets should show good CPL even during learning (low-hanging fruit); big budgets are unstable in learning, judge post-exit.

Three post-launch patterns:
1. Never good, not even one day: kill (CPC exception above).
2. One good day then tanks after learning exits: kill, relaunch with fresh creative (CR is broken, not CPC).
3. "Rise of the phoenix": volatile at learning exit but cheap results existed early and CPC is right: hold, it stabilizes.

---

## PART F: Creative rules (the highest-leverage section)

Base law: **the more amateur/native it looks, the better it performs** (2026 UGC data confirms: 2-3x). Brand-polish only where brand equity demands it.

Static image tactics: show price with strikethrough (never mismatch ad vs site price downward); highlight the offer and refresh offers periodically; visualize benefits; sell the problem (make the villain strong); FOMO/scarcity honestly; green ticks (lift CTR, especially women); never arrows/fake play buttons/cursors (rejections or CPC penalty); zoom on faces and eyes; contrasting colors (avoid Facebook blue/white/black; try yellow, neon green, crimson, orange, magenta); sequential AIDA carousels for education; instant experience ads (cheap touchpoints); collages as pattern interrupt; testimonials (cut the ~7 required touchpoints to 4-5); nano (1k-10k) and micro (10k-25k) influencer faces via barter; memes (shares crash CPM); FAQ-answering ads for BOFU; produce all 3 ratios (1:1, 9:16, 1.91:1); native animation features; one idea per creative.

Video tactics: Reels-native look; heavy motion in the first seconds; pattern interrupts; jump cuts and B-roll; big top headline + captions + progress bar (mute-watchable); AIDA storytelling; stop motion for upsell bundles; video testimonials over image ones; mute ads with expressive faces.

Ad copy: about them, never about the brand; always a CTA; storytelling; "according to a study" + numbers builds trust; end with a question ("What are your thoughts?") for engagement. Never advertise an out-of-stock product.

Match message to temperature: cold gets education/entertainment/news/quizzes (authority building), warm gets before/after, testimonials, demos, case studies, webinar clips, FOMO offers. Warm audiences ask "why you?"; answer that, not "what is this product".

---

## PART G: Scaling, reviving, and the nuclear option

**Scaling**:
- Horizontal: proven creatives → new audiences (the always-on testing campaign feeds this).
- Vertical: raise budget stepwise until cost/result crosses the profitability line, then step back to the last profitable level. The 20% rule is contextual: $10→$100 in one jump is fine far from threshold; at $1000/day even +20% deserves caution. Re-test thresholds as the Pixel matures.

**Revival sequence when performance dies** (in order):
1. Wait 3 days (often self-heals).
2. Check frequency: >2.5 (TOFU/MOFU) or >4 (BOFU) with falling CTR + rising CPM = ad fatigue → swap in proven creatives from the testing campaign, or new ones.
3. Not fatigue? Refresh the offer (with pricing team sign-off).
4. Small creative edit (add a button/stripe) as a new ad in the same ad set: resets creative learning, finds new pockets.
5. Add motion/transitions to statics.
6. Diagnose with the dashboard (Part E leak logic).
7. Cost cap (the only time to use one).
8. Duplicate the campaign with historical winning creatives. ("Pocket theory": Meta locks onto one converting pocket of the audience and exhausts it; a reset forces it to find a new pocket. Works at any budget.)

**When the whole account melts down**: accept it happens to everyone; pause the unstable campaigns; duplicate historically stable audiences with evergreen winning ads at significantly LOWER budgets (low-budget traffic is quality traffic); do not chase per-metric culprits during a meltdown; let it stabilize a few days, then scale again.

**Operating philosophy**: CPC and CPM are the levers you control with creative alone. Cutting CPC from $1 to $0.65 is far easier than lifting CR from 10% to 13.5%, and both cut cost/result 35%. Chase cheap, quality traffic first; conversion optimization second.

**Quick answers** (from the book's FAQ, still valid):
- Test budget: ~10% of spend on an established account; 100% when brand-new.
- Every ad needs ~8000 impressions within 2-3 days to be judged; max ~6 enabled ads per ad set (2026: more total creatives, spread across the account).
- Meta always favors old ads inside an ad set; test new creatives in a separate ad set/campaign, then promote winners.
- Automatic placements first; later exploit winning placements with dedicated campaigns, but do not over-constrain.
- Ad scheduling via lifetime budget beats automated rules.
- Creative test before audience test, always (every industry has an obvious base audience; creatives are the unknown).
- Radius targeting ≈ multi-town lists in cost; use radius, save the effort.
