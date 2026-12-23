# AI Search Visibility Audit: How to Run One, What to Check, and What It Costs to Track Properly

Most businesses can recite their Google rankings. Very few can tell you whether ChatGPT recommends them when a buyer asks for options in their category — and that gap stays invisible until a customer mentions they never saw your name in the answer.

An AI search visibility audit closes that gap. It's a structured check of whether tools like ChatGPT, Perplexity, Gemini, Google's AI Overviews and Claude can reach your site, describe your business correctly, and name or cite you when buyers ask what you sell. The same work circulates under other names — GEO audit, AEO audit, LLM visibility audit, AI SEO audit. If a proposal uses one of those labels, the six checks below tell you what it should actually contain.

Two shifts made this worth doing in 2026 rather than "eventually." Pew Research tracked US adults' browsing in March 2025 and found that when an AI summary appeared in Google, users clicked a traditional result in 8% of visits, versus 15% without one — and clicked a link inside the summary in roughly 1% of visits. The shortlist gets set before your site gets a look. And BrightLocal's Local Consumer Review Survey 2026 found the share of consumers using AI tools for local business recommendations jumped from 6% in 2025 to 45% in 2026, making AI tools the third most-used source, behind Google and Facebook.

Here's the plan for this article: the six checks in the order that matters, the things that waste your time, where a tool earns its keep versus doing it by hand, and the full current pricing for the one tool built around this exact job at a single-brand price. Full disclosure so there's no surprise later: I earn a commission when you buy through the links on this page, at no extra cost to you, and I'd rather you buy the cheap plan that fits than the expensive one that doesn't.

## Webmatik's plans at a glance

Webmatik is a web-based audit tool that scores a site across eight areas — technical SEO, performance, design, conversion, accessibility, security and AI search visibility — and ranks every fix by impact. Its AI visibility features are the reason it's in this article; everything in the table below comes from its own pricing page as of December 2026.

| Plan | Price | What you get | Best for |
| --- | --- | --- | --- |
| Free | $0 | 3 checks/month, approximate score, full issue list, one explained issue, 2 buyer prompts run through ChatGPT | A first look at where you stand |
| Credits | $4.99 one audit; $25 for 10 | One full Starter-level audit per credit, never expires, no subscription | One-off audits |
| Starter | $19/mo, 10 audits | 70+ technical signals, 10-site monitoring, 100-page weekly crawl, Search Console integration, API, PDF export — no AI visibility | Technical SEO at a fair price |
| AI Visibility | $29/mo, 10 audits | 8 prompts across ChatGPT, Gemini, Perplexity and Google AI Mode, your own prompts, share of voice vs up to 3 competitors, cited-source breakdown, weekly tracking of 3 sites with alerts | The core job of this article |
| Growth | $99/mo, 50 audits | Everything in AI Visibility plus backlink profile vs competitors, 50 keywords, 300-page weekly crawl, 6 inner pages, CSV export, Send to Dev | Businesses and small agencies |
| Agency | $199/mo, 100 audits | Growth for 5 seats, branded client portals, white-label PDFs, lead-gen audit widget | Client-facing agencies |

If you want to see it before paying anything, 👉 [run a free check on Webmatik](https://webmatik.ai/?ref=wen) — no card required, and the free audit now previews how AI assistants answer buyer questions about your category. The AI Visibility plan is the one most readers of this article will want: 👉 [see it on Webmatik's pricing page](https://webmatik.ai/pricing?ref=wen#ai). Every first purchase carries a 7-day money-back guarantee, and if an audit fails, the credit comes back automatically.

Now, the audit itself.

## The six checks, in the order that matters

The order isn't cosmetic. Each part depends on the one before it, so work top down and fix the lowest score first. A simple way to score: give each part 0, 1 or 2 points, out of 12 total.

### 1. Access — can AI systems read your pages at all?

Google's position is the simplest: there are no extra technical requirements or special files for AI Overviews or AI Mode. A page needs to be indexed and eligible to show with a snippet. So for Google, this is regular SEO hygiene.

The other engines run their own crawlers, and the names matter because search and training are separate decisions:

- **OAI-SearchBot** powers ChatGPT search; **GPTBot** is for model training. OpenAI states plainly that sites opted out of OAI-SearchBot will not appear in ChatGPT search answers.
- **PerplexityBot** fetches Perplexity's search results.
- **Claude-SearchBot** handles Claude's web search; **ClaudeBot** is the training crawler.
- **Google-Extended** covers Gemini training and grounding, but does not affect inclusion in Google Search itself.

Check robots.txt against all of these. Then go one step further, because it's the mistake people miss: a crawler your robots.txt allows can still be turned away by a firewall or CDN. If your logs show requests from any of these bots getting 403s, your pages are invisible no matter how good your content is.

### 2. Entity facts — do the AI tools know who you are?

Write down the facts that must match everywhere: business name, a one-sentence description of what you do and for whom, locations or service area, your services, and contact details. Then compare across your website, LinkedIn, Google Business Profile, directories and review platforms. Wrong or conflicting facts in any of these sources leak straight into AI answers.

If you've rebranded, connect the old name — in structured data via `alternateName` and on old profiles — or AI tools may treat you as two different companies. Google's guidance also notes that Business Profiles and Merchant Center feeds can make your services and products visible in AI responses, so treat those as part of the audit, not an afterthought.

### 3. Prompt testing — what do the answers actually say?

Build a fixed list of 20–50 buyer questions covering your category, your competitors and "best X for Y" style queries. Run each one more than once — answers vary between runs — and record three things separately: whether you're mentioned, whether your site is cited as a source, and whether the description of you is accurate. A brand can be cited without being mentioned (an update opportunity), or mentioned with the wrong positioning (an entity problem from check 2).

### 4. Citation sources — who gets quoted instead of you?

AI answers lean heavily on a small set of recurring domains. In Pew's study, Wikipedia, YouTube and Reddit together accounted for 15% of the sources listed in Google's AI summaries. Your category will have its own short list. Identify which external sources the answers draw on — review sites, directories, community threads, publisher articles — and work on the ones that shape answers about you: claim listings, update profiles, and be genuinely present in the communities your buyers use.

### 5. Content — are your pages quotable?

Pages that get cited tend to share a few traits: the main question answered in the first two or three sentences; definitions stated plainly; comparisons and steps in tables and lists; FAQ sections covering cost, timing, alternatives and risks; bottom-of-funnel pages for comparisons, alternatives and use cases, which AI tools draw on when making recommendations; and visible "last updated" dates.

### 6. Measurement — can you see it happening?

This part changed in 2026. Google announced generative AI performance reports for Search Console in June 2026, and its documentation says the report had reached all sites by August 31, 2026 — so you can now see first-party impressions from AI Overviews and AI Mode instead of relying only on third-party estimates. Start there. Add referral traffic from chatgpt.com, perplexity.ai and gemini.google.com in your analytics, and keep a log of inaccuracies in how AI describes you, tagged to the source page that probably caused them, so you fix things at the source.

## What to skip

Four things keep showing up in pitches that aren't worth your money:

- **llms.txt as a visibility lever.** It's a proposed file from September 2024, cheap to add and harmless, but not a ratified standard, and Google has said Search doesn't use it. Ahrefs' study of 137,000 domains found that 97% of the llms.txt files on them received no requests at all in May 2026. Publish one if you like; don't count it as progress.
- **Rewriting pages into chunks for AI.** Google says you don't need to.
- **Adding schema "for AI."** Structured data isn't required for Google's AI features. Keep it accurate for the regular search features it does power, because wrong structured data can create conflicting entity facts.
- **Tools claiming inside knowledge of Google's systems.** Google's own guidance warns against products that claim to report internal metrics from its AI systems.

One more, because it can get you in real trouble: building separate pages for AI crawlers — showing bots something different from what people see — is cloaking, which Google's spam policies prohibit.

## Doing it by hand versus paying for it

A small team can genuinely run the six checks once in a working day: 20–30 prompts across the major engines, a robots.txt review, an entity comparison, a look at which sources get cited. If you've never done this, do it by hand at least once — you'll learn more from one manual run than from any dashboard.

What doesn't work by hand is the follow-through. AI answers shift, competitors move, and a brand that gets checked monthly or weekly catches changes while they're fixable. Copy-pasting 30 prompts into four engines every week is drudgery that dies in week three.

That's the gap Webmatik's AI Visibility plan fills, and it does the specific things this article asks for: it runs 8 prompts per audit across ChatGPT, Gemini, Perplexity and Google AI Mode; you can write up to 8 of your own buyer questions per site; it ranks the brands AI recommends across all answers, with you highlighted if you appear; it lists the sources the answers cited, classified as directories, communities, publishers and competitors, with a short list of listings to claim; and it gives you share of voice against up to three competitors. Weekly tracking of up to 3 sites comes with an alert when a prompt starts or stops mentioning you — which is exactly the change you'd otherwise miss.

There's a second reason it's a sensible buy: the same report carries the audit's technical half. Every Webmatik audit covers 70+ signals including performance from real Chrome user data (CrUX), PageSpeed, and an AI review of design, and produces a ranked fix list. Checks 1, 2 and 5 above live in that technical layer; check 3 and 4 live in the AI visibility layer. One subscription covers both instead of you stitching a crawler check, a schema validator and a prompt tracker together.

Being straight about the limits:

- The **$19 Starter plan has no AI visibility at all**. If AI visibility is why you're buying, Starter is the wrong plan.
- The **$29 AI Visibility plan omits Search Console integration, API access and backlinks** — those live on Growth. If you want Search Console data wired in alongside AI tracking, Growth at $99 is the coherent choice.
- The **free check is a teaser**: approximate score, one issue explained in full, two ChatGPT prompts. Useful for a first read, not for actionable output.
- Audits cover **3 inner pages** on Starter, credits and AI Visibility, **6 on Growth** — a shallow crawl by deep-crawl standards.

## When a bigger tool is the better fit

Honest comparison, no hype either way. Semrush's AI Visibility Toolkit and Ahrefs' Brand Radar do this same job at larger scale — bigger prompt databases, historical trends across many platforms, multi-region and multi-language benchmarking. Semrush also offers a free AI visibility checker, and both platforms suit teams that already pay for their broader SEO suites. If you run multiple brands across markets, or need enterprise reporting, those platforms are the stronger choice and you should look at them directly.

If you're one brand trying to answer one question — "does ChatGPT recommend us, and if not, why not?" — every week, Webmatik's $29 plan sits in a different price class for the same core loop: prompts in, brands named, sources listed, competitors compared, alerts when something changes.

## FAQ

**How often should I re-run the audit?** The full six-part audit once or twice a year, and again after anything that can break access or change your facts: a site migration, a new host or firewall, a rebrand, a new service line or location. The prompt-testing part deserves monthly checks at minimum; AI answers shift enough that trends over months matter more than any single result.

**Should I block AI crawlers?** Allow the search crawlers — OAI-SearchBot, PerplexityBot, Claude-SearchBot — because that's what keeps you eligible to appear in AI answers. Training crawlers like GPTBot and ClaudeBot are a separate decision you can make independently. Blocking training does not affect ChatGPT search answers.

**Can I change what ChatGPT says about my company?** Not directly. You change the sources it draws on: your own pages, your profiles, directories and third-party articles. Clear, consistent, well-cited information across those sources is what moves the answers over time — which is why the entity and citation checks come before measurement.

**Is this just SEO with a new name?** It builds on SEO. Access and content checks are mostly fundamentals you should have anyway. What's genuinely new is that AI answers name brands and cite sources rather than ranking URLs — so entity consistency, third-party mentions and ongoing prompt measurement matter in ways a rank tracker never showed you.

## The bottom line

An AI search visibility audit is six checks in a fixed order: access, entity facts, prompt testing, citation sources, content, measurement. Do it by hand once so you understand your own category. Then decide whether tracking it weekly is worth $29 a month to you — for most businesses reading this, it's the difference between finding out a competitor owns your AI shortlist from a dashboard, or finding out from a lost customer.

If that math works for you, 👉 [start with Webmatik's free check](https://webmatik.ai/?ref=wen) and see who the AI tools name in your category before you spend anything.
