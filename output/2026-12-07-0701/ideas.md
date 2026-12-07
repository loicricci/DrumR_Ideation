# Ideas — run 2026-12-07-0701

> Strategic logic of the set: the founder's sharpest edge is being *the customer* —
> an agent builder who has felt the "it works but nobody uses it" pain — plus cheap
> agent infra and genuine taste in agent design. So the set clusters on the
> **distribution, launch and monetization layer for agent/LLM builders** (the
> founder's pulled-toward theme), while deliberately spanning the risk spectrum:
> safe, payable dev-tool wedges (eval harness, metering, demo pages); ambitious
> growth-loop and launch-automation plays; and two contrarian bets (a cold-start
> user-finder and a productized "agent taste audit" that encodes the founder's own
> design judgment). Every idea is self-serve, credit-card, solo-operable, and
> plausibly ships an MVP in ≤4 weeks with margin from the first user. These IDs are
> stable across the pipeline — do not renumber. No `signals.md` exists for this run,
> so each idea's pain is grounded in the founder's first-hand experience and
> community observation, not a scouted signal (flagged under Thesis check as a K6
> gap to close before an engine pass).

---

## IDEA-01 — LaunchPad (hosted agent demo pages)

- **One-liner:** Paste your agent's endpoint or prompt and get a hosted, interactive "try it live" demo page with a built-in waitlist and conversion analytics in minutes.
- **Target customer:** Indie agent/LLM builders who have a working agent but only a GitHub repo or a raw API — nothing a non-technical visitor can actually try.
- **Problem / job to be done:** "I built the thing, now how do people experience it?" Today builders either record a GIF, stand up a janky Streamlit/Next.js playground by hand, or share a repo nobody runs. The job is: let a stranger try my agent and leave their email without me building a frontend.
- **Solution wedge:** A no-frontend generator: connect your agent (hosted endpoint, OpenAI-compatible API, or pasted system prompt + model), get a polished shareable page with a chat/run widget, rate limits, BYO-key or metered usage, and an email capture. One link to drop in a launch post.
- **Business model:** Monthly subscription per builder (e.g. tiered by demo count / monthly runs); free tier with the LaunchPad badge drives referral discovery.
- **Founder edge:** Cheap agent infra (hosting metered playgrounds at low per-run cost) + is-the-customer (knows exactly what a launch-ready demo needs) + agent-design taste.
- **Why now:** 2026 has a glut of agents built fast with vibe-coding/agent frameworks; the bottleneck has shifted from building to showing. Shareable interactive demos are the new launch currency.
- **Biggest risk:** Builders see a demo page as a weekend-DIY, not a subscription — willingness-to-pay may be thin unless the hosted-runs value (infra they'd otherwise pay for) is obvious.
- **Signals:** none (no signals.md this run)
- **Thesis check:** passes K1–K5, K7; K6 not yet evidenced (founder first-hand pain only — needs a dated signal before an engine pass).
- **Parent:** none

---

## IDEA-02 — RegressionGuard (eval harness for agents)

- **One-liner:** Catch the moment a prompt, model, or tool change silently breaks your agent — upload example cases once, get a pass/fail diff on every change.
- **Target customer:** Small-team and solo builders shipping agents into production who keep tweaking prompts and swapping models and fear silent regressions.
- **Problem / job to be done:** "I changed one line of the prompt and something downstream broke, but I didn't notice for a week." Today builders eyeball a few outputs, keep ad-hoc spreadsheets, or wire up LangSmith/Promptfoo-style tooling that's heavier than they want. The job: know fast whether a change made my agent better or worse.
- **Solution wedge:** Dead-simple self-serve: define test cases (input + an assertion or a model-graded rubric), run them against your agent on demand or on each change, see a side-by-side diff vs. the last passing run. No infra to stand up.
- **Business model:** Subscription per project, metered on eval runs (the model-graded checks have real token cost, so price covers margin).
- **Founder edge:** Deep agent/LLM systems engineering + design taste (knowing what "good" output looks like is the hard part of grading) + cheap orchestration infra.
- **Why now:** Model churn is constant (new frontier + cheap models every few weeks); builders switch models for cost and get burned by regressions. Eval is moving from "nice to have" to "how do I ship safely solo."
- **Biggest risk:** Crowded adjacent space (Promptfoo, LangSmith, Braintrust); differentiation must be radical simplicity for the indie, or it drowns.
- **Signals:** none (no signals.md this run)
- **Thesis check:** passes K1–K5, K7; K6 not yet evidenced (needs a dated signal).
- **Parent:** none

---

## IDEA-03 — MeterKit (metering & paywall-in-a-box for AI apps)

- **One-liner:** Drop-in usage metering, limits, and Stripe billing for LLM/agent apps so you can charge per use without building billing — with live margin guardrails so a heavy user never costs you more than they pay.
- **Target customer:** Builders who have free users but no way to charge, and who are scared that metered LLM usage could turn a customer into a loss.
- **Problem / job to be done:** "People use my agent but I can't monetize it, and if I did, token costs could blow my margin." Today they hand-roll usage counting + Stripe + rate limits, or give up and stay free. The job: turn usage into recurring revenue without a billing project and without margin blowups.
- **Solution wedge:** A thin SDK/proxy that meters per-run token/tool cost, enforces plan limits, and wires Stripe checkout + usage-based invoicing. The differentiator: a real-time margin dashboard that flags when a user's cost approaches their price.
- **Business model:** Subscription + small percentage of processed revenue (aligned with the builder making money); founder takes margin on hosted proxy runs.
- **Founder edge:** Infra & cost-control is a core strength — knowing per-token/per-tool economics is exactly what makes the margin-guardrail trustworthy. Directly serves the founder's "distribution *and monetization* layer" mission.
- **Why now:** Thousands of free AI side-projects in 2026 want to convert to paid; usage-based pricing is now the norm for AI, but the billing/limits plumbing is still DIY and dangerous on margin.
- **Biggest risk:** Touching money + Stripe raises trust and reliability bars; a billing bug burns a customer badly. Also competes with Stripe's own usage-based billing and metering startups.
- **Signals:** none (no signals.md this run)
- **Thesis check:** passes K1–K5, K7 (payments plumbing, not regulated finance); K6 not yet evidenced. Watch K4 reliability — must not sit in the critical billing path in a way that creates support load (K2).
- **Parent:** none

---

## IDEA-04 — Boomerang (growth-loop embed for agent apps)

- **One-liner:** Every result your agent produces becomes a branded, shareable link that captures the viewer as a lead and sends them back to you — a viral loop you install, not build.
- **Target customer:** Builders of agent apps that produce a shareable artifact (a generated doc, image, analysis, plan, chat transcript) who get zero compounding growth from their outputs.
- **Problem / job to be done:** "My users create cool stuff and then it dies in their downloads folder." Today the output has no attribution, no share surface, no path back. The job: make each output pull in the next user automatically.
- **Solution wedge:** A small embed/SDK that wraps any agent output in a hosted, branded result page ("Made with <app>") with a clean share link, OG preview, and a soft CTA + email capture that routes new visitors to the builder's signup.
- **Business model:** Subscription tiered by hosted result pages / monthly shares; free tier keeps the "Made with" badge (doubling as the founder's own growth loop).
- **Founder edge:** Cheap infra for hosting many lightweight result pages + is-the-customer who has watched good agent output vanish with no distribution payoff.
- **Why now:** The viral "shared output" mechanic (think generated-image share pages) is proven; agent apps mostly haven't adopted it, and builders are starved for organic distribution in 2026's crowded market.
- **Biggest risk:** Only works for apps with genuinely shareable output; the serviceable set may be smaller than it looks, and builders may want to own the share page themselves.
- **Signals:** none (no signals.md this run)
- **Thesis check:** passes K1–K5, K7; K6 not yet evidenced.
- **Parent:** none

---

## IDEA-05 — ShipLog (build-in-public autopilot)

- **One-liner:** Turn your git commits and changelog into drafted, scheduled build-in-public posts across X, Reddit, and your Discord — so launching becomes a byproduct of shipping.
- **Target customer:** Solo/indie agent builders who know "build in public" works but never keep up with posting while heads-down coding.
- **Problem / job to be done:** "I ship constantly but I'm invisible because I never post." Today they either post nothing or burn an evening writing threads by hand. The job: consistent, authentic launch content without the context-switch.
- **Solution wedge:** Connect a repo (or paste commits/changelog); an agent drafts a week of posts in the builder's voice, the builder approves/edits in one screen, and it schedules them. Starts with X threads + a weekly Reddit/indie-hacker update.
- **Business model:** Monthly subscription per builder; margin on the drafting runs is small per post.
- **Founder edge:** Is-the-customer with the exact felt pain (distribution/launch) + agent/LLM engineering to turn commit diffs into good narrative posts + embedded in the communities this content targets.
- **Why now:** Build-in-public is the dominant indie GTM in 2026 and algorithms reward consistency; LLMs are finally good enough to draft in a credible personal voice from raw commits.
- **Biggest risk:** AI-generated social posts can feel generic and get penalized/ignored; voice authenticity is make-or-break, and auto-posting flirts with platform spam rules (keep human-approve in the loop).
- **Signals:** none (no signals.md this run)
- **Thesis check:** passes K1–K5, K7; K6 not yet evidenced. Keep approval human to stay clear of platform spam enforcement (K2/K7-adjacent).
- **Parent:** none

---

## IDEA-06 — PageForge (programmatic SEO for AI tools)

- **One-liner:** Generate and host a cluster of high-intent landing pages — "X vs Y", "best tool for <use case>", integration pages — that rank your AI tool for the long tail without you writing content.
- **Target customer:** Builders who have a live AI product but survive only on launch-day spikes and have no organic acquisition channel.
- **Problem / job to be done:** "Traffic dies three days after launch and I have no SEO." Today they'd need to write dozens of pages and manage a CMS. The job: a durable inbound channel that compounds while they build.
- **Solution wedge:** Describe your product + competitors + use cases; an agent generates a structured set of comparison/use-case/alternative pages, hosts them on a subdomain or the builder's domain, with internal linking and schema markup. Start with the highest-intent "alternatives / vs" pages.
- **Business model:** Subscription tiered by number of live pages / refresh frequency.
- **Founder edge:** Agent/LLM engineering to generate genuinely useful, differentiated pages (not thin spam) + cheap hosting infra + is-the-customer who needs this themselves.
- **Why now:** Programmatic SEO still works for high-intent queries, and the AI-tools niche has explosive long-tail search demand ("best agent for X") that's under-served by quality pages.
- **Biggest risk:** Search engines penalize mass-generated thin content; quality/uniqueness bar is high, and SEO payoff is slow — tension with the 90-day paying-user goal (sell on the asset, not the ranking).
- **Signals:** none (no signals.md this run)
- **Thesis check:** passes K1–K5, K7; K6 not yet evidenced. Watch K4/value-timing: payoff lags, so the product must feel valuable at purchase (the page asset), not only when it ranks.
- **Parent:** none

---

## IDEA-07 — LaunchDay (launch-day orchestration kit)

- **One-liner:** An agent that prepares everything you need for a Product Hunt / Hacker News / Reddit launch — tagline variants, gallery copy, the maker's first comment, a FAQ, and a posting schedule — the night before.
- **Target customer:** Builders about to launch who freeze on launch-day logistics and copy and leave the launch underpowered.
- **Problem / job to be done:** "Launch day is chaos and I wing the copy and timing." Today they scramble through blog-post checklists and Google Docs. The job: show up to launch day with every asset ready and a plan.
- **Solution wedge:** Point it at your product (URL + a short description); it returns a complete, editable launch pack: positioning variants, gallery captions, the all-important first comment, objection-handling replies, and an hour-by-hour schedule. One polished workspace.
- **Business model:** Low-friction one-time "launch pack" purchase as the wedge, plus a subscription for builders who launch features repeatedly.
- **Founder edge:** Is-the-customer embedded in launch communities (knows what a strong first comment looks like) + agent engineering to assemble the pack.
- **Why now:** Launch platforms are more competitive than ever in 2026; a mediocre launch wastes the one shot, and builders feel it.
- **Biggest risk:** One-time purchase = weak recurring revenue and lumpy demand (people launch rarely); must convert into a repeat/subscription motion or stay a loss-leader funnel into LaunchPad/ShipLog.
- **Signals:** none (no signals.md this run)
- **Thesis check:** passes K1–K5, K7; K6 not yet evidenced. Watch recurring-revenue preference — one-time sales may not reach durable MRR alone.
- **Parent:** none

---

## IDEA-08 — ReelBot (auto demo videos for agent apps)

- **One-liner:** Give it your app URL or a short script and it auto-produces a narrated walkthrough video and social-ready GIFs of your agent in action — no screen recording, no face on camera.
- **Target customer:** Builders who need a demo video for their landing page, Product Hunt gallery, and X/LinkedIn but hate (or can't) make one.
- **Problem / job to be done:** "A demo video would 10x my launch but recording/editing one is a day I don't have." Today they screen-record badly or skip it. The job: a credible product demo clip with zero production effort.
- **Solution wedge:** An agent drives a scripted run of the app (or stitches provided screenshots/clips), adds captions and an optional AI voiceover, and renders a landing-page video plus vertical/square social cuts. Start with GIF/short-clip generation from a guided script.
- **Business model:** Subscription tiered by renders/month; rendering has real compute cost so price covers margin.
- **Founder edge:** Multimodal pipeline experience (explicitly in the profile) + cheap infra for render orchestration + is-the-customer who needs launch video and won't go on camera (matches the founder's own format preference).
- **Why now:** Short-form product video is now table stakes for launches, AI voice/video tooling is cheap and good in 2026, and most indie builders still have no video.
- **Biggest risk:** Reliably auto-driving arbitrary web apps is technically fiddly (brittle automation); quality and compute cost of video rendering could squeeze margin (K4).
- **Signals:** none (no signals.md this run)
- **Thesis check:** at risk on K4 (render compute) — must price per-render to stay margin-positive; passes K1–K3, K5, K7; K6 not yet evidenced.
- **Parent:** none

---

## IDEA-09 — FirstHundred (cold-start user finder) [contrarian]

- **One-liner:** An agent that monitors Reddit, Hacker News, Discords, and X for people actively asking for what your tool does, and drafts a genuinely helpful reply you approve and post — find your first users where they already raised their hand.
- **Target customer:** Pre-traction builders who have a product but no audience and don't know where their first users are talking.
- **Problem / job to be done:** "Where are the people who need this, right now?" Today builders manually lurk subreddits and search X, or buy ads they can't afford. The job: surface high-intent conversations and help in them before competitors do.
- **Solution wedge:** Describe your tool + ideal user; the agent returns a ranked daily feed of live threads/posts expressing the matching need, each with a drafted, context-specific, non-spammy reply the builder reviews and posts themselves (human-in-approval, by design).
- **Business model:** Subscription tiered by monitored sources / daily matches.
- **Founder edge:** Agent orchestration (multi-source monitoring + intent matching) + is-the-customer embedded in exactly these communities, so the founder knows what a *welcome* reply vs. spam looks like.
- **Why now:** Organic community-led growth is the dominant affordable GTM for AI indies in 2026; LLMs can now judge intent and draft contextual replies well enough to shortlist, with the human still posting.
- **Biggest risk:** Thin line between helpful and spam — if it nudges users toward self-promotion that communities punish, it harms them and gets flagged; must stay suggestion + human-approve, never auto-post, and must respect platform ToS (K7-adjacent reputational risk).
- **Signals:** none (no signals.md this run)
- **Thesis check:** at risk on K7/reputational if it enables spam — structurally mitigated by human approval and no auto-posting; passes K1–K5; K6 not yet evidenced.
- **Parent:** none

---

## IDEA-10 — AgentAudit (productized agent-design critique) [contrarian]

- **One-liner:** Point it at your agent and get a graded design audit — prompt structure, tool design, failure modes, cost, and UX — with specific fixes, as if an expert agent builder reviewed it, on demand.
- **Target customer:** Builders whose agent "works in the demo" but is flaky, expensive, or clunky in real use and who have no senior agent engineer to review it.
- **Problem / job to be done:** "Is my agent actually good, and what would a pro change?" Today the only option is luck, forum threads, or hiring a consultant. The job: expert-grade feedback on my agent's design without a consultant's price or a sales call.
- **Solution wedge:** Connect the agent (prompts, tool specs, sample traces, or an endpoint it probes); it runs structured adversarial tests and returns a scored report — brittleness, prompt-injection exposure, redundant tool calls, cost hotspots, UX friction — with prioritized, concrete fixes. Starts as a one-shot audit.
- **Business model:** Per-audit purchase as the wedge, converting to a subscription for continuous auditing on every change (bridges naturally into RegressionGuard territory).
- **Founder edge:** This is the founder's rarest edge — **deep taste in agent design**, encoded into a repeatable automated critique. Hard for a generic competitor to copy credibly.
- **Why now:** A wave of 2026 builders ship agents fast with no idea whether they're well-designed; "my agent is flaky/expensive" is a widespread, unaddressed quality gap.
- **Biggest risk:** Encoding genuine expert taste into an automated critique that stays credible (not generic LLM platitudes) is hard; if the report feels shallow, trust and WTP collapse.
- **Signals:** none (no signals.md this run)
- **Thesis check:** passes K1–K5, K7; K6 not yet evidenced. One-shot pricing risks recurring-revenue preference — convert to continuous auditing.
- **Parent:** none
