# OmniSpice — Leanest Path to First Revenue

**Prepared:** 2026-06-21
**Companion to:** `MARKET-ANALYSIS.md`
**Thesis:** OmniSpice is already feature-complete enough to charge for. The gap
to first revenue is **distribution and packaging, not engineering.** Do not build
more product to get paid — sell what exists to a handful of professors this
academic cycle.

---

## 0. Reality check — what's actually built

A scan of the repo (not the roadmap table, which is stale) shows the teaching and
assessment workflow is **already shipped**:

| Capability | Status | Evidence |
|---|---|---|
| Browser SPICE simulator, schematic editor, waveforms | ✅ | Phases 1–2, 5, 6 |
| Cloud accounts, save, share links, LTspice import, export | ✅ | Phase 2 |
| Classroom: courses, assignments, submissions, grading UI | ✅ | `CoursePage`, `CreateAssignmentModal`, `SubmissionTable`, `GradingPanel`, `ClassroomModeBar` |
| LTI 1.3 launch + deep linking + grade passback | ✅ | `worker/src/routes/lti.ts`, `ltiAdmin.ts` |
| Guided labs with auto-checkpointing | ✅ | `worker/src/routes/labs.ts`, `LabEditorPage`, `LabRunnerPage` |
| Lab-report PDF/LaTeX export | ✅ | `src/report/`, `ReportPreviewPage` |
| **Billing / entitlements / paywall** | ❌ **MISSING** | no `stripe`/`billing`/`subscription` code anywhere |

**Conclusion:** the only thing standing between OmniSpice and revenue is the
ability to *take money* — and even that can be deferred (see §2). Everything a
professor needs to run a graded circuits lab already works.

---

## 1. The minimum slice that makes a department pay

A department pays when OmniSpice **saves a professor real time on something they
already do every semester**: assign a circuit, collect student work, grade it.
That loop already exists. The minimum viable *sellable* unit is:

> **"Embed an auto-graded circuits assignment in Canvas/Moodle; grades land in
> the gradebook automatically; students never install anything or make a second
> login."**

That sentence is the entire pitch, and it's already true in the code. Nothing
new needs to be built for the *pilot*. The only hardening worth doing before
charging:

1. **Smoke-test the LTI round-trip against one live LMS** (a free Canvas Free-for-Teacher account or Moodle sandbox) end to end: deep-link an assignment → student launches → submits → grade appears. This is the single highest-value pre-sales task. (Roadmap already flags Canvas test-tenant provisioning as a prerequisite — do it now.)
2. **One polished reference lab** (e.g. RC low-pass or BJT common-emitter) authored in the lab editor, so a pilot professor sees a finished example, not a blank canvas.
3. **A "known-good" error path** — make sure a broken student circuit gives the human-readable error, not a crash, since this is now graded.

That's it. Resist building Phase-anything-else before the first pilot.

---

## 2. How to take money without building billing

**Do not build Stripe for the first 5–10 customers.** Manual invoicing is faster,
validates willingness-to-pay, and avoids weeks of work on a feature no pilot
needs yet.

- **Pilot (semester 1): free.** Design-partner deal — free site access in
  exchange for (a) real classroom usage, (b) a 30-min feedback call, (c)
  permission to use them as a reference / case study.
- **First paid (semester 2): manual invoice.** "Department license, $X/year,
  net-30, PO accepted." A `.pdf` invoice and a bank transfer. Universities are
  *completely comfortable* paying by PO/invoice — it's often easier for them than
  a credit-card SaaS signup.
- **Gate access with a flag, not a payment system.** Add a single
  `entitlement` field (e.g. on the Clerk org / course record) checked server-side
  before classroom/LTI features unlock. Flip it manually when the invoice clears.
  This is a day of work vs. weeks for Stripe, and it's all you need until ~10+
  customers justify self-serve billing.

Build real billing (Stripe + self-serve) only once you have proof people pay and
a pipeline big enough that manual invoicing is the bottleneck. That's a good
problem to have and a clear signal, not a guess.

---

## 3. The pilot-outreach plan (the actual hard part)

This is where the work is. The goal: **3–5 professors running OmniSpice with
real students within one to two academic terms.**

### 3.1 Build the target list (week 1)

- Pull ~50–100 instructors who teach **intro circuits / electronics I & II / linear
  circuits** at:
  - **Community colleges & technical schools first** — budget-conscious,
    zero-install resonates hardest, shorter decision chains, often a single
    department head decides. Highest hit rate.
  - **Mid-tier regional universities** — big intro EE/ECE sections, less likely
    to have a sweetheart Cadence/NI deal than R1s.
- Source from public course catalogs / syllabi (search `"circuits" syllabus
  filetype:pdf`), department faculty pages, and LinkedIn. Capture: name, school,
  course, email, and a one-line "why them" (e.g. "uses LTspice in lab — import
  is a wedge").

### 3.2 The outreach message

Keep it to ~5 sentences. Lead with the pain you remove, not the feature list.

> *Subject: A no-install circuit simulator that auto-grades into Canvas*
>
> Hi Prof. ___ — I built OmniSpice, a browser-based SPICE simulator for intro
> circuits courses. Students run real ngspice simulations with zero install, and
> assignments embed directly in Canvas/Moodle with grades passed back
> automatically — so no separate logins and no manual grade entry. It imports
> existing LTspice files, so your current lab material works as-is. Could I give
> you free access for a semester in exchange for your feedback? Happy to set up
> your first assignment myself.

Personalize the first line per recipient. Send in small batches; iterate on the
subject line based on open/reply rate.

### 3.3 Convert interest → usage (the make-or-break step)

The #1 reason EdTech pilots die: the professor signs up and never sets it up.
**Remove all setup friction:**

- Offer to **build their first assignment for them** on a 30-minute screen-share.
- Provide the **one reference lab** (§1.2) as a starting template they can clone.
- Send a **2-minute Loom** showing the student experience start to finish.
- Follow up on a calendar cadence tied to the *term*, not to days (syllabus prep
  → week 1 → first assignment → midterm).

### 3.4 Convert usage → revenue (next term)

- After a successful term, the ask is easy: *"Want to keep it for the whole
  department next year? It's $X."* You now have a reference, usage data ("Y
  students ran Z simulations"), and a relationship.
- Price the first paid tier **under the discretionary/expense-it threshold**
  (~$1–3k) so the professor or chair can say yes without procurement.
- Use the first paying customer as the reference for the next five.

---

## 4. Supporting assets to create (in priority order)

1. **Landing page with a live "try it now" demo** (no signup) + a clear
   "For educators" section and a pricing page. The free, instant demo is the
   conversion engine — match the free competitors on time-to-first-simulation.
2. **One reference guided lab** (also serves as the demo content).
3. **A 2-minute student-experience video** (Loom is fine).
4. **A one-page "How OmniSpice works with your LMS"** PDF for the professor to
   forward to their IT/LMS admin (pre-answers the "is this allowed?" question).
5. **A basic data-handling / FERPA one-pager** — needed the moment a deal moves
   from "one professor" to "department/site license." Don't over-invest, but
   have it ready; deals stall without it.
6. (Later, for site licenses) **Accessibility statement / VPAT** and **SSO
   (SAML/Shibboleth)**. Defer until a site-license deal actually requires them.

---

## 5. 90-day plan (concrete)

| Weeks | Focus | Output |
|---|---|---|
| 1 | Verify LTI round-trip on a live LMS; build 1 reference lab; harden graded-error path | A demo you'd stake a sale on |
| 1–2 | Landing page + try-now demo + Loom video + LMS one-pager | Conversion assets live |
| 2 | Build target list of 50–100 instructors with "why them" notes | Outreach pipeline |
| 3–6 | Send personalized outreach in batches; book setup calls; build their first assignments | 3–5 active pilots |
| 6–12 | Support pilots through real classroom use; collect usage data + a quote/testimonial | Case study + references |
| ~term end | Convert 1–2 pilots to paid department licenses via manual invoice | **First revenue** |
| post-revenue | Add the single `entitlement` flag; only consider Stripe once invoicing is the bottleneck | Repeatable sales motion |

---

## 6. What NOT to do (the discipline)

- ❌ **Don't build more product features first.** The teaching loop already works;
  more features won't make the first sale and will delay it.
- ❌ **Don't build Stripe/self-serve billing before ~10 customers.** Manual
  invoicing is faster and validates willingness-to-pay.
- ❌ **Don't chase R1 universities or enterprise/site licenses first.** Long
  cycles, procurement, incumbent deals. Start with community colleges and
  individual professors where one person can say yes.
- ❌ **Don't try to out-free LTspice/Falstad.** Compete on workflow (LMS,
  grading, zero-install), not on "it simulates."
- ❌ **Don't skip the live-LMS smoke test.** A grade-passback failure in front of
  a pilot professor is the fastest way to lose them.

---

## 7. Bottom line

The build is largely done. The remaining work is **(1)** prove the LTI loop on a
real LMS, **(2)** create a handful of sales/demo assets, and **(3)** do the
unglamorous outreach to get 3–5 professors using it with real students. Charge
the survivors via manual invoice next term. First revenue is a
distribution problem you can start solving this week — not a product you still
need to build.
