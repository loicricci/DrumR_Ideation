# Scorecard — run 2026-12-07-0701

> Scored by Governance. Weights (from `CLAUDE.md`):
> **Composite = 0.40 × Desirability + 0.35 × Viability + 0.25 × Feasibility.**
> Gates: **Advance ≥ 7.5**, **Iterate 6.0–7.4**, **Park < 6.0**. Thresholds not lowered.
>
> Each dimension score is the rounded average of its sub-criteria. Scores above 7
> or below 4 cite a market-research finding. Run-specific constraints from the
> founder profile are weighed throughout: **self-serve buyers (no sales calls),
> ops automatable by one person, $1–3k MRR with paying users in ~90 days,
> positive per-user margin, and the anti-goals.**
>
> **This is an `/ideate` run — there is no `signals.md`.** Per the orchestrator's
> instruction, kill rule **K6 (evidenced pain)** is treated as satisfied *only*
> where `market-research.md` cites first-hand, dated customer language; each card
> states whether it is. K6 is not used to hard-Park ideas on this run (that is an
> `/engine` behaviour); instead the K6 gap caps Demand-evidence sub-scores. All
> ideas pass K1, K3, K5; K2/K4/K7 risk flags are noted where the research raises
> them. **No idea reaches Advance** — consistent with the November lesson that this
> buyer and these niches top out at Iterate. The evidence does not justify inflation.

## Ranked summary

| Rank | ID | Title | Desirability | Viability | Feasibility | Composite | Gate |
|------|----|-------|--------------|-----------|-------------|-----------|------|
| 1 | IDEA-10 | AgentAudit (productized agent-design critique) | 7 | 6 | 7 | 6.65 | Iterate |
| 2 | IDEA-03 | MeterKit (metering & paywall-in-a-box) | 7 | 6 | 6 | 6.40 | Iterate |
| 3 | IDEA-04 | Boomerang (growth-loop embed) | 5 | 6 | 8 | 6.10 | Iterate |
| 4 | IDEA-07 | LaunchDay (launch-day orchestration kit) | 6 | 4 | 9 | 6.05 | Iterate |
| 5 | IDEA-01 | LaunchPad (hosted agent demo pages) | 6 | 5 | 7 | 5.90 | Park |
| 6 | IDEA-02 | RegressionGuard (eval harness) | 5 | 5 | 8 | 5.75 | Park |
| 7 | IDEA-08 | ReelBot (auto demo videos) | 6 | 5 | 6 | 5.65 | Park |
| 8 | IDEA-09 | FirstHundred (cold-start user finder) | 6 | 5 | 6 | 5.65 | Park |
| 9 | IDEA-05 | ShipLog (build-in-public autopilot) | 6 | 4 | 7 | 5.55 | Park |
| 10 | IDEA-06 | PageForge (programmatic SEO) | 5 | 4 | 6 | 4.90 | Park |

---

## Detailed cards (ranked order)

### IDEA-10 — AgentAudit (productized agent-design critique)  ·  Composite: 6.65  ·  Gate: Iterate

**Desirability — 7**
- Pain intensity: 7 — "my agent works in the demo but is flaky/expensive in real use" is a widespread 2026 quality gap, supported by the cross-cutting agent-quality complaints. A painkiller, not a vitamin.
- Demand evidence: 7 — strongest WTP evidence in the set: people already *pay humans* for this outcome — Contra prompt-injection audit from $349, Fiverr retainers from $700/mo, a fixed ~$1k pre-launch agent/MCP audit. Actual transactions, not speculation. (K6: partial — the research cites paid-transaction evidence and dated "flaky/expensive" complaints, but no verbatim first-hand pain quote; treat K6 as weakly satisfied.)
- Willingness to pay: 6 — proven for the outcome at $349–$1k human prices, so an indie-priced automated version is attractive; but automated *self-serve* demand is unproven because no direct competitor exists to confirm it.
- Founder–market resonance: 9 — this maps to the founder's single rarest edge named in the profile: "deep taste in agent design… can judge and improve other builders' agents." Hardest dimension for a generic competitor to copy credibly.

**Viability — 6**
- Market size & growth: 6 — security-audit market is real and growing (OWASP Top 10 for Agentic Apps 2026); the design/quality-critique slice is "far less productized."
- Monetization & unit economics: 7 — per-audit wedge converting to continuous auditing; probing compute is low relative to the $349+ value anchor, so margin is healthy from the first sale.
- Defensibility / moat: 6 — "no clear productized self-serve competitor surfaced"; the founder's encoded taste is a genuine, hard-to-copy moat *if* the report is credible.
- Go-to-market realism: 6 — self-serve, reachable in agent dev communities; no sales calls required.
- Timing ("why now"): 7 — "a wave of 2026 builders ship agents fast with no idea whether they're well-designed" is well-supported by both market data and builder-quality complaints.

**Feasibility — 7**
- Technical complexity vs. capability: 7 — structured adversarial tests + scored report is squarely in the founder's agent/LLM wheelhouse and taste.
- Capital / resources vs. runway: 7 — probing/grading compute is modest and priced per audit; margin-positive small.
- Time to testable MVP: 7 — a one-shot audit on pasted prompts/tool specs/traces is shippable in ≤4 weeks.
- External dependencies: 7 — connects to the user's agent/endpoint; low regulatory exposure; no platform gatekeeper.

**Composite:** `0.40×7 + 0.35×6 + 0.25×7` = **6.65**
**Gate decision:** Iterate — best evidence-to-edge fit in the set and real proven WTP for the outcome, but the "no self-serve competitor" is a double-edged flag (whitespace *or* buyers prefer a human) and the credibility of automated taste is unproven.
**Biggest unknown:** Will builders pay for an *automated* critique, or does the empty self-serve space mean they trust only a human for a pre-launch audit?
**De-risking step:** Offer a paid one-shot AgentAudit to 10 builders in agent Discords/X at an indie price well below the $349 human floor, delivered concierge behind the scenes if needed, and measure how many pay **upfront, before seeing the report** — that isolates self-serve WTP from "humans sell audits."

---

### IDEA-03 — MeterKit (metering & paywall-in-a-box for AI apps)  ·  Composite: 6.40  ·  Gate: Iterate

**Desirability — 7**
- Pain intensity: 7 — a double painkiller: "I can't monetize" + "usage could blow my margin." The DEV piece quantifies the fear concretely ($0.05/conversation → 97% margin cheap model vs 61% pricey).
- Demand evidence: 7 — real and quantified: Stripe's Chipp.ai case implemented token billing "in two days" with a predictable ~30% margin; the DEV margin-blowup math is dated and concrete. (K6: partial — the DEV margin piece is first-hand/dated; the Stripe case is vendor-sourced. Treat K6 as moderately satisfied.)
- Willingness to pay: 6 — builders want revenue and margin safety, but would they pay a third party over Stripe's own native option? Alignment-based pricing (% of processed revenue) helps.
- Founder–market resonance: 8 — per the profile, "infrastructure & cost control are core strengths"; knowing per-token/per-tool economics is exactly what makes the margin guardrail trustworthy.

**Viability — 6**
- Market size & growth: 7 — strongly trending; Stripe itself is investing in usage-based AI billing frameworks.
- Monetization & unit economics: 7 — subscription + small revenue share aligns the founder with the builder making money; margin on the hosted proxy.
- Defensibility / moat: 4 — thin: once **Stripe's own token billing goes GA**, much of the plumbing is free/native; the margin-guardrail is the only durable differentiator (currently private-preview window).
- Go-to-market realism: 6 — self-serve SDK, dev-community distribution, no sales calls.
- Timing ("why now"): 7 — strong *specifically because* Stripe's native token billing is still private-preview/waitlist — a closing window, not an open-ended one.

**Feasibility — 6**
- Technical complexity vs. capability: 7 — a metering proxy/SDK + Stripe wiring is within the founder's infra capability.
- Capital / resources vs. runway: 6 — hosted proxy runs cost money but are priced; margin-positive.
- Time to testable MVP: 7 — a thin metering+limits+Stripe SDK is shippable in ≤4 weeks.
- External dependencies: 4 — **sitting in the billing path raises the reliability bar and support load** (a billing bug burns a customer), directly in tension with the founder's "no heavy support ops" anti-goal (K2); plus hard Stripe dependency.

**Composite:** `0.40×7 + 0.35×6 + 0.25×6` = **6.40**
**Gate decision:** Iterate — one of only two ideas with a genuine open window and concrete dated pain, but the Stripe-GA clock and the support-load/reliability burden (vs. the no-ops anti-goal) are serious.
**Biggest unknown:** How fast does Stripe token billing reach GA, and once it does, is the margin-guardrail alone enough to keep builders paying?
**De-risking step:** Interview/pre-sell 10 builders who already have free users: do they want a drop-in that charges *and* guards margin badly enough to pay now — and would they accept a third party in their billing path? Confirm before building anything that sits live in payments.

---

### IDEA-04 — Boomerang (growth-loop embed for agent apps)  ·  Composite: 6.10  ·  Gate: Iterate

**Desirability — 5**
- Pain intensity: 5 — "my users' outputs die in the downloads folder" is a real but secondary, growth-nice-to-have pain, not an urgent bleed.
- Demand evidence: 5 — mechanism is proven (Sacra: Beacons ~90% MoM off pages that double as ads; Cello: peers ask "how was this made?"), but Cello's sober benchmark is a dampener. (K6: weak — no first-hand builder quote asking for this; evidence is mechanism-level, not demand-for-the-tool.)
- Willingness to pay: 4 — capped: Cello notes B2B viral coefficients typically run 0.2–0.7 (>1.0 rare), so for most apps this is a "free marketing surface," not a growth engine; builders may also want to own the share page.
- Founder–market resonance: 7 — cheap infra for many lightweight pages + is-the-customer who has watched good output vanish.

**Viability — 6**
- Market size & growth: 5 — serviceable set is only apps with genuinely shareable output; narrower than it looks.
- Monetization & unit economics: 5 — subscription tiered by hosted pages; thin, and value prop below a true growth engine.
- Defensibility / moat: 5 — genuine gap (no tool productizes the output-artifact → branded-page → lead loop for agents), but hand-rollable.
- Go-to-market realism: 7 — the "Made with" badge is its own built-in growth loop, matching the founder's preference.
- Timing ("why now"): 6 — "shared-output mechanic proven, agent apps haven't adopted it" is fair and supported by the Beacons/AI-artifact evidence.

**Feasibility — 8**
- Technical complexity vs. capability: 8 — a small embed/SDK + hosted result pages with OG previews is well within capability.
- Capital / resources vs. runway: 8 — lightweight pages are cheap to host; margin-positive.
- Time to testable MVP: 8 — shippable in ≤4 weeks.
- External dependencies: 8 — low; no platform gatekeeper or regulatory exposure.

**Composite:** `0.40×5 + 0.35×6 + 0.25×8` = **6.10**
**Gate decision:** Iterate — cheap and fast to build with a built-in loop, but WTP is capped because for most apps the loop dampens rather than compounds, and the serviceable set is narrow.
**Biggest unknown:** How large is the set of agent apps with genuinely shareable output whose builders will *pay* for an embed rather than own the share page themselves?
**De-risking step:** Reframe around the subset with visual/shareable artifacts and land 5 of them on a paid embed; measure whether the branded pages drive any attributable signups (coefficient > 0) before pitching it as growth.

---

### IDEA-07 — LaunchDay (launch-day orchestration kit)  ·  Composite: 6.05  ·  Gate: Iterate

**Desirability — 6**
- Pain intensity: 6 — "launch day is chaos and I wing the copy/timing" is acute but infrequent (people launch rarely).
- Demand evidence: 6 — supply-side proof (several shipped/selling tools) plus the IH "launched to zero users" postmortem. (K6: moderate — the IH postmortem is first-hand/dated builder language about the launch pain.)
- Willingness to pay: 4 — the market has anchored this at **one-time $49** (LaunchKit lifetime) or cheap monthly; lumpy, low-recurring demand.
- Founder–market resonance: 7 — is-the-customer embedded in launch communities; knows what a strong first comment looks like.

**Viability — 4**
- Market size & growth: 4 — each builder launches rarely, so per-customer lifetime demand is thin.
- Monetization & unit economics: 3 — one-time $49 norm (LaunchKit) undercuts recurring pricing; **hard to reach durable $1–3k MRR alone**, against this run's goal.
- Defensibility / moat: 3 — commoditized: PH Launcher, FoxyApps, Hunt Master all already generate taglines + description + first comment.
- Go-to-market realism: 6 — self-serve, cheap, community-friendly.
- Timing ("why now"): 4 — pain is real but the tooling response already exists and is cheap/commoditized.

**Feasibility — 9**
- Technical complexity vs. capability: 9 — generating a launch pack from a URL + description is trivially within capability.
- Capital / resources vs. runway: 9 — negligible cost.
- Time to testable MVP: 9 — days, not weeks.
- External dependencies: 8 — low.

**Composite:** `0.40×6 + 0.35×4 + 0.25×9` = **6.05**
**Gate decision:** Iterate — the only thing holding it above Park is how trivially buildable and sellable-fast it is (a one-time $49 purchase *can* produce a paying user in 90 days); but as a standalone it fails the durable-MRR goal and is commoditized.
**Biggest unknown:** Can one-time launch-pack buyers be converted into a recurring motion, or is this only viable as a loss-leader funnel into LaunchPad/ShipLog?
**De-risking step:** Reframe as a funnel: sell the $49 pack, then measure what fraction opt into a recurring "launch-ready" subscription — decide on that conversion, not on pack sales.

---

### IDEA-01 — LaunchPad (hosted agent demo pages)  ·  Composite: 5.90  ·  Gate: Park

**Desirability — 6**
- Pain intensity: 7 — "I built the agent, now how does a stranger try it?" is a real, well-evidenced bottleneck; DEV 2026: "more builders can make agents than can operationalize them."
- Demand evidence: 6 — real and converging (Mastra Studio shareable, Rasa no-login share, Superfire, a PH "Demo Agent Builder"), but the category's center of gravity is sales-demo tooling, not indie "try-my-agent." (K6: partial — the DEV "where builders get stuck" and IH "spend days fighting infra" quotes are first-hand/dated; K6 weakly satisfied.)
- Willingness to pay: 4 — **the core widget is drifting toward free framework features** (Mastra/Rasa/Cursor ship shareable playgrounds free) and weekend-DIY; WTP rests on a thin premium over free.
- Founder–market resonance: 8 — cheap metered-playground infra + is-the-customer who knows what a launch-ready demo needs (profile's exact edge).

**Viability — 5**
- Market size & growth: 6 — large agent market, but the indie demo-page niche is thin and sales-demo incumbents own the paying segment.
- Monetization & unit economics: 5 — subscription with metered-run margin, but thin premium over free framework playgrounds.
- Defensibility / moat: 3 — "the 'try it live' widget is increasingly a free framework feature, not a product"; little durable moat.
- Go-to-market realism: 7 — one shareable link + a free-tier LaunchPad badge is a natural self-serve referral loop.
- Timing ("why now"): 5 — real, but frameworks are racing to absorb this exact feature — timing cuts both ways.

**Feasibility — 7**
- Technical complexity vs. capability: 8 — hosted playground + metering + email capture is in the founder's infra wheelhouse.
- Capital / resources vs. runway: 7 — hosted runs cost money, mitigated by BYO-key/metered pricing.
- Time to testable MVP: 8 — ≤4 weeks.
- External dependencies: 6 — platform risk from frameworks absorbing the feature.

**Composite:** `0.40×6 + 0.35×5 + 0.25×7` = **5.90**
**Gate decision:** Park — real pain and strong founder fit, but the core value is commoditizing into free framework playgrounds, so WTP and moat are too thin to clear the bar now. Closest Park to the Iterate line.
**Biggest unknown:** Will builders pay for hosted metered runs + conversion analytics once their framework ships a free shareable playground?
**De-risking step:** Strip to the part frameworks don't give away (metered BYO-key hosting + waitlist/conversion analytics) and test paid conversion against the free-playground substitute before building the full product.

---

### IDEA-02 — RegressionGuard (eval harness for agents)  ·  Composite: 5.75  ·  Gate: Park

**Desirability — 5**
- Pain intensity: 5 — silent regressions are a real fear, but for solo builders today it's handled by "eyeballing a few outputs" — closer to a vitamin until they're in production.
- Demand evidence: 5 — strong *secondary* demand (endless comparison content, "Braintrust vs LangSmith: is $249/mo worth it" pricing debates) but no first-hand verbatim pain. (K6: weak — no dated customer quote; demand is inferred from comparison/pricing content.)
- Willingness to pay: 3 — **the cheapest viable indie stack today is $0**: Promptfoo OSS (now OpenAI-owned) + LangSmith/Braintrust free tiers already cover the job.
- Founder–market resonance: 7 — strong engineering + the design taste to define what "good output" grading looks like (the hard part).

**Viability — 5**
- Market size & growth: 7 — one of the hottest, most-covered dev-tool segments of 2026.
- Monetization & unit economics: 4 — competes against free + OSS; model-graded runs have token cost; thin premium.
- Defensibility / moat: 3 — very crowded and the core feature is largely free; OpenAI's acquisition of Promptfoo raises the free bar further.
- Go-to-market realism: 6 — self-serve dev tool, community-reachable.
- Timing ("why now"): 4 — model churn is a valid driver, but the space matured and consolidated *before* this run — a late entry.

**Feasibility — 8**
- Technical complexity vs. capability: 8 — an eval harness is squarely within capability.
- Capital / resources vs. runway: 7 — token cost of graded runs, priced through.
- Time to testable MVP: 8 — ≤4 weeks.
- External dependencies: 8 — low.

**Composite:** `0.40×5 + 0.35×5 + 0.25×8` = **5.75**
**Gate decision:** Park — easy to build, but entering a crowded, partly-free category (High-confidence finding) where the indie's status-quo cost is $0; differentiation would have to be radical and WTP is unproven.
**Biggest unknown:** Is "radical simplicity + diff vs last passing run" worth paying for over the free Promptfoo + free-tier stack?
**De-risking step:** Put the simplest "diff vs last passing run" flow in front of 10 solo builders currently on the free stack and see if any convert to paid — if not, the wedge is dead.

---

### IDEA-08 — ReelBot (auto demo videos for agent apps)  ·  Composite: 5.65  ·  Gate: Park

**Desirability — 6**
- Pain intensity: 6 — "a demo video would 10x my launch but it's a day I don't have" is acute and real.
- Demand evidence: 6 — clear supply/demand: multiple URL/prompt-to-MP4 tools shipped and being compared. (K6: weak — pain is mapped by inference, no first-hand dated quote.)
- Willingness to pay: 4 — the capability is already a **per-use commodity (Slideshot $0.90/recording, no subscription) with a free OSS option (DemoMotion)**; a thin premium over that.
- Founder–market resonance: 8 — the profile's multimodal-pipeline edge + the no-face-on-camera preference match this exactly.

**Viability — 5**
- Market size & growth: 6 — short-form product video is table stakes for launches.
- Monetization & unit economics: 4 — per-render pricing is the only margin-safe model (Slideshot's $0.90 anchor), and render compute squeezes margin (K4 flag).
- Defensibility / moat: 3 — "the auto-drive-and-render capability is already a cheap/per-use commodity, and a free OSS option exists."
- Go-to-market realism: 6 — self-serve.
- Timing ("why now"): 4 — valid driver, but competitors already acted — a crowded late entry.

**Feasibility — 6**
- Technical complexity vs. capability: 6 — reliably auto-driving arbitrary web apps is brittle; the founder's multimodal edge helps but doesn't remove it.
- Capital / resources vs. runway: 5 — video render compute is a real margin risk (K4).
- Time to testable MVP: 7 — a guided-script GIF/clip MVP is ≤4 weeks.
- External dependencies: 5 — brittle automation of third-party apps.

**Composite:** `0.40×6 + 0.35×5 + 0.25×6` = **5.65**
**Gate decision:** Park — strong founder-format fit, but entering a crowded space where the core is already a $0.90/render commodity with a free OSS alternative, and render margin is at risk.
**Biggest unknown:** Can it beat Slideshot/DemoMotion on agent-app-specific flows enough to justify a price above per-render commodity rates?
**De-risking step:** Not recommended this run — the free OSS + $0.90 commodity floor makes margin and differentiation structurally hard.

---

### IDEA-09 — FirstHundred (cold-start user finder)  ·  Composite: 5.65  ·  Gate: Park

**Desirability — 6**
- Pain intensity: 7 — "where are the people who need this, right now?" is the acute, first-order pain the whole thesis sits on.
- Demand evidence: 6 — many launched/funded tools; community-led growth is the dominant affordable GTM for AI indies in 2026. (K6: weak — no first-hand dated quote specific to this tool; demand inferred from the crowded competitor set.)
- Willingness to pay: 5 — competitors have established pricing ($19–$79/mo), proving WTP exists, but differentiation (reply quality) is hard to prove and the buyer is tool-fatigued.
- Founder–market resonance: 7 — is-the-customer embedded in these communities; knows a welcome reply from spam.

**Viability — 5**
- Market size & growth: 6 — fast-growing but crowded niche.
- Monetization & unit economics: 6 — subscription with established competitor pricing.
- Defensibility / moat: 3 — "little pricing/feature whitespace"; differentiation is reply-quality judgment, hard to demo.
- Go-to-market realism: 6 — self-serve, community-led.
- Timing ("why now"): 4 — the market already crowded around this — late, not early.

**Feasibility — 6**
- Technical complexity vs. capability: 7 — multi-source monitoring + intent matching + drafting is within capability.
- Capital / resources vs. runway: 6 — monitoring compute is moderate.
- Time to testable MVP: 7 — ≤4 weeks.
- External dependencies: 4 — **heavy: Reddit-API dependence (rate-limit/pricing risk) and platform ToS/reputational spam exposure** (K7-adjacent); human-approve mitigates but does not remove it.

**Composite:** `0.40×6 + 0.35×5 + 0.25×6` = **5.65**
**Gate decision:** Park — the pain is the sharpest in the set, but it lands in a crowded niche with no feature whitespace and a real platform/reputational dependency that cuts against the no-trust-&-safety-ops anti-goal.
**Biggest unknown:** Can reply-quality ("welcome vs. spam") be a demonstrable, defensible differentiator in a field of near-identical $19–$79/mo tools?
**De-risking step:** Not recommended this run — crowded field + Reddit-API/platform risk make it a hard differentiated entry under the run's constraints.

---

### IDEA-05 — ShipLog (build-in-public autopilot)  ·  Composite: 5.55  ·  Gate: Park

**Desirability — 6**
- Pain intensity: 6 — "I ship constantly but I'm invisible because I never post" is real, but a vitamin for many.
- Demand evidence: 6 — strong supply-side proof (a crowd of shipped products — builders are making and buying these). (K6: weak-moderate — the DEV "commits are engineering evidence, not a public narrative" caution is first-hand/dated editorial, not a buyer demand quote.)
- Willingness to pay: 4 — free tiers everywhere (shiploud 3 posts/day free, Typefully free) cap the premium.
- Founder–market resonance: 7 — is-the-customer with the exact felt pain, embedded in the target communities.

**Viability — 4**
- Market size & growth: 5 — real niche but saturated.
- Monetization & unit economics: 4 — thin per-post margin against free tiers.
- Defensibility / moat: 3 — **red ocean: the exact idea is already a shipped product name (TimeToPost, $49.99/mo), plus shiploud, Push to Draft, GitPost, OSS, etc.**
- Go-to-market realism: 6 — self-serve, build-in-public.
- Timing ("why now"): 3 — valid driver but "the market already acted on it" — a late entry into a saturated niche.

**Feasibility — 7**
- Technical complexity vs. capability: 8 — commit→narrative drafting + scheduling is within capability.
- Capital / resources vs. runway: 8 — small drafting cost.
- Time to testable MVP: 8 — ≤4 weeks.
- External dependencies: 5 — platform spam-rule risk on auto-posting; multi-platform APIs.

**Composite:** `0.40×6 + 0.35×4 + 0.25×7` = **5.55**
**Gate decision:** Park — a direct clone (TimeToPost) already owns the exact name and motion; High-confidence saturation with free tiers leaves no defensible wedge.
**Biggest unknown:** Is voice-authenticity + multi-channel (Reddit/Discord) a strong enough differentiator against an identical incumbent?
**De-risking step:** Not recommended this run — saturated red ocean with free substitutes.

---

### IDEA-06 — PageForge (programmatic SEO for AI tools)  ·  Composite: 4.90  ·  Gate: Park

**Desirability — 5**
- Pain intensity: 5 — "traffic dies three days after launch" is real, but SEO is slow relief, not an acute painkiller.
- Demand evidence: 5 — practitioner case studies exist ("3,200 comparison pages"), but sentiment is split between "still works" and "Google killed it." (K6: weak — no first-hand dated buyer demand quote.)
- Willingness to pay: 4 — must sell the page *asset* (not the ranking) to a broke, slow-payoff-averse buyer.
- Founder–market resonance: 6 — agent generation + cheap hosting + is-the-customer, but SEO is not a core edge.

**Viability — 4**
- Market size & growth: 5 — mature, heavily contested pSEO.
- Monetization & unit economics: 5 — subscription by live pages.
- Defensibility / moat: 3 — many pSEO platforms/agencies + DIY CMS; not clean whitespace.
- Go-to-market realism: 4 — payoff lags, so selling against a 90-day paying-user expectation is hard.
- Timing ("why now"): 3 — **weakest in the set: Google's scaled-content-abuse enforcement is tightening (claimed 50–80% traffic cuts, unconfirmed) and payoff is slow** — both against this run's constraints.

**Feasibility — 6**
- Technical complexity vs. capability: 8 — page generation + hosting + schema is buildable.
- Capital / resources vs. runway: 8 — cheap hosting.
- Time to testable MVP: 6 — the generator ships in ≤4 weeks, but the *value* (ranking) materializes well beyond 90 days.
- External dependencies: 3 — Google enforcement/platform risk is the defining headwind.

**Composite:** `0.40×5 + 0.35×4 + 0.25×6` = **4.90**
**Gate decision:** Park — lowest in the set; slow payoff plus tightening search-engine enforcement make it the worst fit for a 90-day paying-user goal.
**Biggest unknown:** Whether quality pSEO still earns durable traffic under 2026 enforcement — but even if yes, the payoff lag fails the run's timeline.
**De-risking step:** Not recommended this run — timing and enforcement both work against the constraints.

---

## Top 3 recommendation

Nothing clears Advance; the top three are the strongest **Iterate** candidates and the right places to spend validation effort.

1. **IDEA-10 — AgentAudit.** The best fit between the evidence and the founder's rarest edge (agent-design taste), and the only idea with WTP proven by *actual paid transactions* ($349–$1k human audits) into a space with no self-serve competitor. **Highest-priority validation step:** pre-sell a paid one-shot audit to 10 builders at an indie price below the $349 human floor and count how many pay **before** seeing the report — that isolates whether buyers will pay for *automated* critique or only trust a human.

2. **IDEA-03 — MeterKit.** Concrete, dated margin pain and a genuine timing window while Stripe's native token billing is private-preview. **Validation step:** confirm with 10 builders who have free users that they'll pay for a drop-in that charges *and* guards margin — and that they'll accept a third party in their billing path — before writing any live payment code (the support-load/reliability burden is the real risk vs. the no-ops anti-goal).

3. **IDEA-04 — Boomerang.** Cheap, fast, and carries its own growth loop. **Validation step:** reframe to the subset of agent apps with genuinely shareable visual output, land 5 on a paid embed, and measure whether the branded pages produce any attributable signups (viral coefficient > 0) before positioning it as a growth engine.

---

### Notes for the orchestrator / memory
- No `ideas-bank`/signals persistence facts were read from memory this run (memory index was empty for this session). Nothing new to store beyond this scorecard.
- All sub-scores above 7 / below 4 are tied to a cited `market-research.md` finding, per rubric.
