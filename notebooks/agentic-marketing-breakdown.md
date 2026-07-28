# Agentic Marketing — Source Breakdown

> **Source:** "Marketing Agents Are Too Good Now" — Greg Isenberg (host) with Cody Schneider (guest)
> **Channel:** Greg Isenberg · **Length:** 37:47 · **Published:** 2026-07-27
> **URL:** https://youtu.be/U2hogriGmEw
> **Guest's company:** graphed.com

---

## 1. Source Overview

A two-part conversation. Part one is a startup idea (AI-first products for the WordPress
ecosystem). Part two — the substance — is Cody Schneider walking through the complete
technical stack behind a **Facebook ads agent** that runs autonomously: it researches
customer pain points, generates static and video creative, publishes via the Facebook
Marketing API, kills losing ads, promotes winners, and feeds results back into its own
creative decisions.

The WordPress idea is deliberately used as a **sandbox** — a concrete business to hang the
agent architecture on, so the abstract stack has a real target to point at.

**Central claim:** most of what people call "marketing agents" are linear automation
workflows. A real one requires infrastructure most people are skipping.

---

## 2. The Core Definition (the load-bearing idea)

Cody sets a hard three-part bar. An automation is only a **marketing agent** if it has all three:

| # | Requirement | What it means in practice |
|---|---|---|
| 1 | **Unified data** | The agent sees the *whole* pipeline in one place — ad spend through to revenue — not one channel in isolation |
| 2 | **Autonomous decisions on a cadence** | It runs on a schedule with a thinking loop, not on a human trigger |
| 3 | **Learns from its own results** | It reads back outcomes and changes what it produces next |

> *"I'm not talking about some like Zapier automation workflow that's linear. I'm talking about
> like code in the cloud that's making decisions off of your live business data."* — [01:00]

**Explicit anti-definition:** he does *not* want AGI-style open-ended reasoning.

> *"It doesn't have to be this like AGI Hermes thing... I actually don't want that. Like I want
> something that is doing a process for me and then looking at the data and then improving
> based off of the data that's getting back from it."* — [02:30]

This is the most useful frame in the video: **an agent is a narrow process + a data feedback
loop**, not a general thinker. The intelligence lives in the loop, not the model.

---

## 3. The Reference Architecture

Three infrastructure pieces, all self-hostable:

```
  ┌─────────────┐  ┌──────────────┐  ┌────────┐  ┌────────┐
  │ Facebook Ads│  │Google Analytics│ │  CRM   │  │ Stripe │
  └──────┬──────┘  └───────┬──────┘  └───┬────┘  └───┬────┘
         └─────────────────┴─────────────┴───────────┘
                              │
                    ┌─────────▼─────────┐
                    │  PIPELINE          │   Airbyte (open source, self-host)
                    │  pre-built         │
                    │  connectors        │
                    └─────────┬─────────┘
                              │
                    ┌─────────▼─────────┐
                    │  WAREHOUSE         │   ClickHouse (open source, self-host)
                    │  one place, full   │
                    │  ad → revenue path │
                    └────┬─────────┬────┘
                         │         ▲
                    read │         │ results flow back
                         ▼         │
                    ┌──────────────┴────┐
                    │  AGENT             │   Hosted on Heroku / Railway / any cloud
                    │  decision loop     │
                    └─────────┬─────────┘
                              │ WRITES ONLY
                              ▼
                    ┌───────────────────┐
                    │ Facebook Marketing│   publish / pause / promote
                    │        API        │
                    └───────────────────┘
```

**Layer 1 — Data pipeline: Airbyte.** Open source, self-hostable, pre-built connectors.
Cody notes you can have Claude Code set this up for you.

**Layer 2 — Data warehouse: ClickHouse.** Open source, self-hostable. Purpose is unification:

> *"A data warehouse is a way to unify all of your data sources into a single location so that
> your agent has the ability to understand all of the data in context."* — [19:30]

The four-to-five sources he names for a Facebook ads agent specifically: **Facebook Ads,
Google Analytics, PostHog, CRM (e.g. HubSpot), Stripe.** The reason for the full set is
attribution — tying a *specific ad* to *actual revenue*, not to a click.

**Layer 3 — Cloud hosting: Heroku, Railway, or equivalent.** His aside here is pointed:
people are running these locally on Mac Minis. Don't. It's just code — deploy it.

> *"An agent is just code under the hood. It's just a decision tree that's like, cool, here's a
> live data stream, I have some decision loop where an LLM is thinking, and I'm optimizing for
> an outcome — which for most companies is how do I make the business more revenue."* — [23:30]

**Bonus benefit of the warehouse:** conversational analytics. Once your business data is
unified, you can query it from Claude Code / Codex directly — *"we're having trouble hitting
payroll this month, what is going wrong?" → "your accounts receivable are off."*

---

## 4. The Facebook Ads Agent — Full Pipeline

### Stage 1 — Pain point research
Run Perplexity against **Reddit** to extract real pain points and desired outcomes of the
target customer. Reddit specifically because it's unfiltered complaint dialogue.

Then — the step most people skip — **rank-stack by most-referenced** to get the top 3. Those
three become the ad angles.

For the WordPress example, the top three surfaced as:
1. The plugin layer (biggest pain point)
2. Performance and speed
3. Security and maintenance

*Caveat he raises himself:* Reddit is being degraded by people gaming it for LLM visibility.
*"I am the problem."* — [14:00]

### Stage 2 — Creative generation

**Statics:** Kai AI as the interface, Google Nano Banana as the model. The technique that
makes it work: **seed it with an example of an ad already running** — from a competitor or a
tangentially related industry. Then put a **vision model over every output** to check it
against brand style guides (fonts, colors, is the text actually readable).

**Video:** HeyGen for AI-avatar UGC — still the workhorse, which he calls out as surprising
since it isn't the best model available. Seedance is where it's heading, but clips cap around
9 seconds, so 30-second spots require frame stitching, which is the current blocker.

### Stage 3 — Publishing
Facebook Marketing API. **Critical operational rule:**

> *"The agent is not the reason it got banned. The reason it got banned is because they
> violated TOS and they spammed the API — they were trying to pull in hundreds of millions of
> rows of data."* — [18:00]

**→ Use the Marketing API for writes only** — publish, pause, promote. Get your *read* data
through the pipeline (Airbyte → warehouse), not by hammering the API. This is the single
most actionable risk-mitigation detail in the video.

### Stage 4 — The learning loop
A live production cadence he's running for clients:

- **2 ad sets per day, 5 ads per ad set** (10 ads/day) auto-published
- **2–3 day window** to gather initial signal
- Agent reads performance *from the warehouse*, kills worst performers
- Winners graduate to a **winners pool** and compete against each other for budget
- Over the top: a **database of every ad ever created** — storing the literal JSON prompts
  sent to Nano Banana and the scripts sent to HeyGen/Seedance

That last piece is the actual feedback mechanism. The agent analyzes *its own prompt-to-
performance history* to get better at generating creative that converts.

---

## 5. Entropy — The Failure Mode Nobody Talks About

The most valuable non-obvious section.

**The problem:** the agent gets stuck thinking the same way. Output converges. It feels
great on day one, slightly worse on day two, and degrades from there.

> *"The people that say [you just set it up and it's good] have never set up anything."* — [31:30]

**The fix is to inject fresh DNA from outside the loop.** Three named sources:

| Source | Mechanism |
|---|---|
| **Facebook Ads Library** | Pull competitor ads → new creative patterns into the system |
| **YouTube + podcast transcripts** | Hundreds of channels per niche; extract insights, run ads off them |
| **Viral Loop (API)** | Scrapes TikTok (and reportedly IG Reels) — query the most viral posts in a category over the last week, extract trending concept formats |

The underlying principle: a closed loop optimizing against its own history will converge to
a local maximum. You need an external entropy source feeding it novelty on an ongoing basis.

---

## 6. Why Paid Ads Specifically

### Andromeda changed the targeting model
Meta's ad algorithm now reads **the creative itself and the landing page** and decides
placement from that.

> *"You don't do interest-based targeting [anymore]. You just have to make ad creative that is
> talking to the pain points or the outcomes of the person you're trying to sell to."* — [10:00]

**Implication: the ad copy IS the targeting.** Write the ad in the customer's own language
and Facebook finds them. His stronger claim from this:

> *"Facebook has turned into the best B2B ads channel that exists right now... we'll make ads
> so obscure that maybe there's 10 people in the US who'd have this problem, and Facebook will
> find those people."* — [11:00]

### The market picks the winner — you don't
Both hosts hammer this. The mistake is trying **3 ads**, seeing them fail, and quitting. The
correct move is **the same core ad with the positioning changed 10–20 times.**

> *"A lot of people come into marketing and they're like, I know what the market wants, I'm
> going to impose this idea on the market. That is not how this works. We're not Don Draper."* — [29:30]

> *"I can test a thousand different ad creatives and I'm going to have clear delineation on
> what is winning... and you're going to know that within 48 hours."* — [30:00]

Greg's example of a positioning angle you'd never guess: for a WordPress SEO plugin,
straight-up **"Yoast is bad" / anti-Yoast** framing.

### Campaigns are dead as a mental model
> *"People think about marketing in campaigns — I start a thing and then I stop a thing. That
> is not how this works anymore."* — [32:00]

Feedback loops are fast enough (fashion trend cycles are ~10x faster than the early 2000s)
that marketing is now continuous observation and adjustment, not discrete pushes. Trends
originate on short-form social and trickle everywhere else.

---

## 7. The Sandbox Business Idea (WordPress)

Included because it's the concrete target, and it's a legitimately interesting idea on its own.

**The opening:** WordPress powers **43% of all Google-indexed websites**, and effectively
nobody is building AI-first products for it. Blue ocean.

**Idea A — "Lovable for WordPress."** A vibe-coding layer over WordPress that also *bundles*
the plugin stack people normally hodgepodge together (forms, CRM, security). Token-based
pricing, ~$29/mo base tier. The wedge is bundle economics: pay a fifth of what 10 separate
plugins cost, and get AI site-building on top. Cody's estimate: **$10M/yr within ~24 months**
for a team that executes and positions well.

**Idea B — rebuild proven plugins as AI-first.** Greg's reframe, arguably the sharper play:
find plugins with *already-validated paid demand* and no AI component, then ship the AI-first
version. Demand risk is already retired.

| Plugin | AI-first version |
|---|---|
| Yoast SEO | Instead of red/green dots telling *you* to fix things — an agent that writes the meta, restructures content, adds internal links |
| WPForms | Conversational agent that qualifies the lead and answers questions, not a static form |
| WooCommerce | "AI storekeeper" — writes product descriptions, runs abandoned cart flows |
| Akismet / Wordfence | Spam and security, agent-driven |

Greg's credibility on this: he ran an agency officially partnered with WordPress doing CMS
migrations, including time.com and techcrunch.com. His read on the plugin ecosystem money
was *"absolutely absurd."*

**The honest hard part** (Greg states it plainly): building the product and finding a
distribution channel. Which loops back to why the whole rest of the episode is about
distribution.

---

## 8. The Career Argument

> *"I talk to so many marketers and they're all like, is my job secure? I'm like — I don't
> know. Can you do this?"* — [27:00]

The role he describes: **"agent jockey."** You take domain knowledge you already have and
encode it into a system. His claim on the barrier to entry — and he's explicit that he's not
technical himself:

> *"The models are smart enough now where a semi-technical person, or just if you have access
> to Claude Code, [can] literally give it the transcript we just created on this call and say
> 'I want to set this up, walk me through this process.'"* — [27:30]

The stated compression: 100 ads into Facebook was ~2 weeks of work historically. Now the
whole system described here can be stood up in roughly **an hour and a half**, with a human
in the loop initially, then handed to an agent once you know what works.

*(Worth calibrating: "an hour and a half" is the pitch. Airbyte + ClickHouse + cloud hosting +
API integration + creative pipeline is a real build. The direction is right; the timeline is
promotional.)*

---

## 9. Complete Tool Stack Named

| Layer | Tool | Notes |
|---|---|---|
| Data pipeline | **Airbyte** | Open source, self-host, pre-built connectors |
| Data warehouse | **ClickHouse** | Open source, self-host |
| Agent hosting | **Heroku / Railway** | Any cloud; "not a Mac Mini" |
| Agent authoring | **Claude Code / Codex** | Also the interface for conversational analytics |
| Pain-point research | **Perplexity** → Reddit | Then rank-stack by most-referenced |
| Image generation | **Kai AI** + **Google Nano Banana** | Kai as multi-model surface |
| Brand QA | vision model over outputs | Fonts, colors, text legibility vs. style guide |
| Video / avatar UGC | **HeyGen** (now), **Seedance** (next) | Seedance ~9s cap → stitching problem |
| Publishing | **Facebook Marketing API** | **Writes only** |
| Entropy injection | **Facebook Ads Library**, YouTube/podcast transcripts, **Viral Loop API** | Ongoing, not one-time |
| Voice (mentioned) | **ElevenLabs** | For the podcast-agent idea |
| Analytics sources | Google Analytics, PostHog, HubSpot, Stripe | Into the warehouse |

---

## 10. Study Questions

1. Why does Cody consider a linear Zapier workflow *not* an agent? Which of his three criteria does it fail?
2. Why does the warehouse need Stripe and CRM data — why isn't Facebook Ads data sufficient for a Facebook ads agent?
3. Explain the writes-only rule for the Marketing API. What replaces the reads?
4. Under Andromeda, what actually performs the targeting function that interest selection used to?
5. What is entropy in this context, and why does a self-referential learning loop necessarily produce it?
6. Why is "test 3 ads and quit" the wrong protocol, and what's the right one?
7. What makes the "rebuild proven plugins as AI-first" play lower-risk than a net-new product?
8. Why does storing the *JSON prompts* sent to the image model matter more than storing the images?

---

## 11. Ideas Teased for Follow-Up Episodes

Cody rattles these off at the end as the agents he'd cover next:

- **Google Ads agents** — running the account end to end
- **Influencer outreach agents** — research influencers in category, cold email, negotiate pricing, hand-raise for human review
- **Cold email agents** — find target customers, find emails, send, then *manage the inbox* and book meetings
- **TikTok reel farms** — 10 cloud-hosted accounts, slideshows at scale, scheduling, aggregate views
- **SEO agents** — keyword research → article research → writing with brand voice and a genuine POV
- **AI search / citation building** — cold outreach to get listed on the sources LLMs already cite in your category
- **Social media management agents** — running LinkedIn and Twitter accounts
- **Podcast → newsletter agents** — research, script, ElevenLabs voice, lead magnets to build an email list

---

## 12. Three Things to Take Away

1. **The moat is the data layer, not the prompts.** Anyone can generate 100 ads. Almost
   nobody has wired ad spend to Stripe revenue in one warehouse the agent can read. That
   unification is what turns generation into a learning loop — and it's the part people skip.

2. **Closed loops decay; budget for entropy from day one.** The agent gets worse on day
   three, not day one, which is exactly when everyone has stopped watching. Competitor ad
   libraries, transcripts, and viral-trend APIs aren't nice-to-haves — they're the mechanism
   that keeps the system from converging on itself.

3. **Stop authoring, start testing.** Andromeda made the creative the targeting, which means
   your job is generating enough varied angles for the market to pick from, and reading the
   verdict in 48 hours. Volume plus honest measurement beats conviction.

---

*Breakdown compiled from the full 37:47 auto-generated transcript. Timestamps in brackets
refer to the source video. Quotes lightly cleaned of filler for readability; substance
unchanged.*
