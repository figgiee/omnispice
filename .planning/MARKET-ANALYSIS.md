# OmniSpice — Market & Licensing Analysis

**Prepared:** 2026-06-21
**Status:** Strategic analysis (not a roadmap commitment)
**Scope:** Market sizing, competitive landscape, profitability, and licensing strategy for higher education and adjacent markets.

> **TL;DR** — OmniSpice plays in a small but real niche: browser-based circuit
> simulation for electronics education. It will not be a venture-scale outcome,
> but it **can** be a profitable software business — most plausibly as a
> low-six-figure to low-seven-figure ARR institutional-license product. The
> economics work because the engine (ngspice WASM) is free, hosting is cheap
> (Cloudflare Workers/D1/R2), and the differentiated moat is the LMS/LTI
> integration and zero-install pedagogy — not the simulator itself. The hard
> part is **distribution into higher ed**, not the technology.

---

## 1. What OmniSpice Is (for grounding)

A zero-install, browser-based SPICE simulator aimed at undergraduate electrical
engineering courses. Key differentiators already built:

- **ngspice compiled to WASM** — real SPICE accuracy, runs entirely client-side, no server compute cost per simulation.
- **Modern modeless schematic editor** — live DC/AC/transient feedback, parameter scrubbing, pedagogy "insight" badges.
- **LTspice `.asc` import** — meets professors where their existing material lives.
- **Cloud accounts, sharing, real-time collaboration** (Yjs CRDT), offline (PWA).
- **Institutional layer** — LTI 1.3 deep linking + grade passback (Canvas/Moodle), guided labs with auto-checkpointing, PDF/LaTeX lab-report export.

The roadmap already frames the business correctly: **Phase 3 (classroom) = "the
revenue unlock," Phase 4 (LMS/site license) = "the site-license unlock."** This
analysis pressure-tests that framing.

---

## 2. Market Landscape

### 2.1 The broader market is large but mostly irrelevant

The total EDA software market is ~**$16B in 2026, growing toward ~$35B by 2034/35**.
That number is *not* OmniSpice's market — it's dominated by professional IC/PCB
design (Cadence, Synopsys, Siemens EDA). OmniSpice addresses the **education
sliver** of circuit simulation, which is a low-single-digit-percent slice and is
price-suppressed by free incumbents. Treat the $16B figure as context, not TAM.

### 2.2 Competitive landscape

| Product | Model | Price (academic) | Position vs. OmniSpice |
|---|---|---|---|
| **NI Multisim / Multisim Live** | Desktop + browser; Academic Volume License | Perpetual seats **$3.2k–$8.4k**; AVL min 5 seats; site licenses by quote | The incumbent OmniSpice displaces. Expensive, install-heavy, dated UX. **Strongest "switch from" target.** |
| **CircuitLab** | Browser, freemium + institutional | **Site license ~$1,200 / 6mo, $2,400 / yr**, covers all users | The closest business-model twin. **Validates institutional site-license pricing** and that it's a viable model. |
| **LTspice** (Analog Devices) | Desktop, free | Free | Free, ubiquitous, the de-facto standard for analog. **The gravity well.** OmniSpice's `.asc` import is a deliberate response. |
| **Falstad / CircuitJS** | Browser, free/open | Free | Beloved for intuition/teaching, not accurate SPICE. Sets the "free and instant" UX bar. |
| **Tinkercad Circuits** (Autodesk) | Browser, free | Free | Owns K-12 / intro / Arduino. Could move up-market. |
| **TINA-TI / PSpice for TI / LTspice** | Vendor-sponsored, free | Free | Semiconductor vendors give simulators away to sell chips. Permanent price pressure. |
| **Proteus, OrCAD/PSpice academic, Cadence/Synopsys university programs** | Desktop, licensed | Discounted/donated to top programs | Professional-grade; aimed at research and senior/grad design, not intro labs. |
| **EveryCircuit** | App, consumer subscription | ~$10–25 | Mobile/consumer hobbyist, animated. Different buyer. |

### 2.3 The central strategic tension

**You are charging in a market with strong, well-funded free options.** LTspice,
Falstad, Tinkercad, and vendor tools (TINA-TI, PSpice for TI) are all free and
will stay free — semiconductor companies subsidize simulators to sell silicon.

This means **OmniSpice cannot win on "it simulates circuits."** It must win on
the things free tools structurally *won't* build because they have no incentive
to: **institutional workflow** — LMS grade passback, guided/auto-graded labs,
submission dashboards, zero-install for the whole class, real-time collaboration,
and report export. That is precisely where the roadmap is pointed, which is the
right instinct. The simulator is table stakes; **the gradebook integration is the
product.**

---

## 3. Can It Be Profitable?

**Yes — modestly, with a favorable cost structure — but only if distribution is solved.**

### 3.1 Cost structure is the good news

The reason this can be profitable at small scale: **near-zero marginal cost.**

- **Simulation compute = $0 server cost.** ngspice runs in the user's browser (WASM). This is a genuine structural advantage over any server-side simulator. Every CircuitLab/Multisim-Live run costs *them* compute; every OmniSpice run costs you nothing.
- **Hosting** is Cloudflare Workers/D1/R2 — single-digit to low-hundreds of dollars/month until you're at serious scale. Static assets + WASM are cache-friendly.
- **ngspice is free/open** (BSD-style); no engine royalties (contrast: the team already dodged tldraw's $6k/yr license by choosing MIT React Flow — same discipline applies here).
- **Main variable cost is Clerk auth** (seat/MAU-priced) and **support/sales labor.** Clerk's pricing at university-IdP/SSO scale is already flagged as a roadmap risk — verify before signing institution-wide deals, because SSO/SAML tiers are where auth vendors charge real money.

### 3.2 Illustrative unit economics

Anchoring on CircuitLab's validated **~$2,400/institution/year** site license (a
defensible market price for the browser-based category):

| Scenario | Paying institutions | ARR @ ~$2.5k | ARR @ ~$5k (LMS premium) |
|---|---|---|---|
| Hobby / side income | 10 | $25k | $50k |
| Ramen-profitable solo/small team | 40 | $100k | $200k |
| Real small business | 150 | $375k | $750k |
| Strong niche outcome | 400 | $1.0M | $2.0M |

For context, there are **>350 ABET-accredited EE/ECE programs in the US** and
several thousand institutions teaching circuits worldwide (incl. community
colleges, technical schools, international). Capturing **a few hundred** paying
departments is a credible ceiling — not tens of thousands. **This is a
lifestyle/small-business outcome, not a VC unicorn**, and that's fine if framed
honestly.

### 3.3 What makes the difference between $50k and $1M

It is **not** more features. It is:

1. **A wedge that bypasses procurement** (see §5). The LTI integration is the single most important strategic asset because it lets a professor adopt without a purchasing committee.
2. **Per-department land-and-expand** — one professor → one course → the department → site license.
3. **Pricing above the "expense-it" line but below "needs a committee"** for the entry tier (~$1–3k a professor can put on a discretionary/departmental card).

---

## 4. Licensing Strategy

### 4.1 Recommended model: freemium individual → institutional site license

This mirrors what works in this exact category (CircuitLab) and fits the
product's zero-marginal-cost economics.

**Tier 0 — Free (individual, no login or free login)**
- Full simulator, schematic editor, local save, share links, LTspice import.
- **Purpose: distribution, not revenue.** Free tools win this market on instant access; you must match that to ever get in front of students and professors. The free tier *is* the marketing budget.
- Cost to you is ~$0 because simulation is client-side.

**Tier 1 — Pro / Educator (individual, paid)**
- Cloud storage limits lifted, private circuits, lab authoring, report export, priority features.
- Aimed at individual professors/TAs and serious students. Price point ~$5–15/mo or a student-friendly annual. Low revenue, but qualifies leads and funds the free tier.

**Tier 2 — Department / Course License (the core SMB revenue)**
- Per-course or per-department: classroom dashboard, assignment management, submission collection, grading. **This is Phase 3, "the revenue unlock."**
- Price ~$1,000–3,000/yr per department, or per-active-student bands. Buyable on a departmental card — *below the procurement threshold by design.*

**Tier 3 — Institutional Site License (the expansion revenue)**
- Everything, plus **LTI/LMS integration, SSO, grade passback, unlimited seats, admin controls, FERPA/data-handling assurances.** This is Phase 4, "the site-license unlock."
- Price by quote, ~$3,000–10,000+/yr depending on enrollment — undercuts Multisim AVL meaningfully while offering modern UX and zero install. **This is where the real money and the moat are.**

### 4.2 Licensing into higher education specifically — the realities

The user's direct question: *can this be licensed to higher ed?* **Yes, and it's
the right primary market — but understand the buying mechanics:**

- **Two buyers, two motions.** The *user* (professor) and the *buyer* (department chair / IT / procurement) are different people. Free-and-instant wins the professor; LMS integration + data/security assurances win the buyer. You need both.
- **The sales cycle is long (6–18 months) and seasonal.** Decisions cluster around the academic calendar; pilots run a semester before a paid commitment. The roadmap already notes this ("begin outreach during Phase 2, not after Phase 3") — that's correct and worth restating: **start design-partner pilots now, before the paid features are perfect.**
- **LTI 1.3 is your Trojan horse.** Because OmniSpice embeds in Canvas/Moodle and passes grades back, a single professor can adopt it *inside an LMS the institution already trusts*, with no new procurement. That bottom-up adoption is the highest-leverage GTM lever you have. Protect and lead with it.
- **Compliance is a gate, not a feature.** FERPA (US student data), accessibility (Section 508 / WCAG / VPAT), and SSO (SAML/Shibboleth) are checkbox requirements for site licenses. Budget for a VPAT and a basic security/data-handling one-pager — deals stall without them.
- **Don't fight the free vendor tools head-on.** TINA-TI/LTspice/PSpice-for-TI exist to sell chips; you can't out-free them. Position as the *teaching and assessment* layer, and treat their file formats as import targets (LTspice import already does this).

### 4.3 Adjacent / "relevant areas" beyond universities

Ranked by fit:

1. **Community colleges & technical/vocational schools** — large seat counts, budget-constrained, strongly favor zero-install browser tools. Excellent fit; often easier sales than R1 universities.
2. **High schools / AP Physics / CTE & STEM programs** — Tinkercad owns intro, but assessment/LMS integration is a wedge. Lower price points, higher volume.
3. **Corporate L&D / technician training** — defense, telecom, utilities, semiconductor onboarding. Higher willingness to pay per seat, but a different (longer, relationship-driven) sale.
4. **Textbook / courseware bundling** — license the simulator as the interactive companion to a circuits textbook (Pearson, McGraw-Hill, Wiley/Sedra-Smith). Distribution leverage, but publishers capture most margin and move slowly.
5. **MOOCs / online education** (Coursera, edX, university online programs) — embeddable, auto-graded labs are a natural fit and align with the LTI work already done.
6. **Bootcamps / IoT & embedded training providers** — smaller market, but fast-moving buyers.

---

## 5. Go-to-Market Recommendation (condensed)

1. **Lead with the free tier as distribution.** Get professors using it in front of students this semester. Instant, no-install, LTspice-import is the hook.
2. **Run 3–5 design-partner pilots now** (the roadmap already flags this). Free paid-tier access in exchange for feedback, a case study, and a reference. Pilots become your first paying site licenses and your sales collateral.
3. **Make LTI/Canvas embedding the headline feature in outreach** — it's the procurement-bypass and the thing free tools won't build.
4. **Price the entry (department) tier under the expense-it threshold** (~$1–3k) so a single professor can adopt without a committee; reserve quote-based pricing for site licenses.
5. **Build the compliance kit early** (FERPA one-pager, VPAT/accessibility statement, SSO) — these unblock the biggest deals.
6. **Instrument adoption** — track active classes, sims run, LTI launches; usage data is both your roadmap signal and your renewal/upsell argument.

---

## 6. Key Risks & Honest Caveats

- **Free incumbents cap pricing power.** You will never charge what Multisim charges; the ceiling is CircuitLab-like (~$1–10k/institution). Plan the business around that ceiling.
- **Education sales are slow and seasonal.** Cash flow lags effort by 1–3 semesters. Underestimating this kills otherwise-good EdTech.
- **Single-maintainer / sustainability risk.** Institutions buying a site license want confidence the tool will exist in 4 years. Have a support story.
- **Clerk/auth cost at SSO scale** (already a flagged roadmap risk) — verify SAML/Shibboleth pricing before quoting site licenses, or it eats the margin.
- **Accuracy liability.** Once it's an assessment tool, "the simulator gave the wrong answer" becomes a grading dispute. ngspice is solid, but the validation/error-translation work (already built) matters more in a graded context.
- **TAM is genuinely small.** Be clear-eyed: this is a few-hundred-customer business at best, not a platform play. The upside is it's *defensible* and *cheap to run*.

---

## 7. Bottom Line

- **Market:** small, niche, price-suppressed by free tools — but real and underserved on the *teaching/assessment* axis.
- **Profitable?** Yes, plausibly **$100k–$1M ARR** as a focused small business, thanks to ~zero marginal cost (client-side ngspice + cheap Cloudflare hosting). Not a venture-scale outcome.
- **License to higher ed?** Yes — this is the right primary market. Win it bottom-up via the **free tier + LTI/LMS integration**, monetize via **department and institutional site licenses** (Phase 3 + Phase 4), and expand into community colleges, technical schools, and courseware bundling.
- **The moat is workflow, not simulation.** Lean into LMS integration, auto-graded labs, and zero-install — exactly where the roadmap already aims.

---

## Sources

- [NI Academic Volume License (AVL)](https://www.ni.com/en/shop/academic-volume-license.html)
- [NI Multisim for Education](https://www.ni.com/en/shop/electronic-test-instrumentation/application-software-for-electronic-test-and-instrumentation-category/what-is-multisim/multisim-education.html)
- [Multisim Live Premium for Universities](https://www.multisim.com/premium/university/)
- [NI Multisim Pricing (G2)](https://www.g2.com/products/ni-multisim/pricing)
- [CircuitLab Academic Institution Program](https://www.circuitlab.com/accounts/aip/)
- [CircuitLab Memberships](https://www.circuitlab.com/accounts/upgrade/academic/)
- [EDA Software Market Size — Fortune Business Insights](https://www.fortunebusinessinsights.com/electronic-design-automation-software-market-105985)
- [EDA Software Market Size — Precedence Research](https://www.precedenceresearch.com/electronic-design-automation-software-market)
- [Circuit Simulation Software Market — Verified Market Reports](https://www.verifiedmarketreports.com/product/circuit-simulation-software-market/)
