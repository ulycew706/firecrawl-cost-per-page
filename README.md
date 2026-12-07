# Is Firecrawl Worth It? Real Cost per Page, All Six Plans, and Where a Free Scraper Wins

Firecrawl is worth paying for when you need clean, LLM-ready page text at a volume a hand-rolled script can't reach, and the plan question has a short answer. Stay on the free 1,000 credits until they run out mid-month, then pay $19 for Hobby. Cross roughly 21,000 pages a month, or run JSON extraction over thousands of pages, and Standard at $99 is cheaper than topping up Hobby.

What follows is the arithmetic behind those numbers: what one credit actually buys, what a page costs at each tier once you account for real usage, the billing rules that surprise people after they've paid, the token math that decides whether the Markdown output pays for itself, and the cases where a free scraper or a different vendor is the better call. Prices below were checked against Firecrawl's pricing page and billing docs in December 2026; the current table there took effect September 4, 2026.

> **Quick verdict**
> - Testing an idea, running a personal agent, or producing a weekly report: free plan, 1,000 credits a month, no card.
> - A small team scraping a few thousand pages: Hobby at $19/month, or $16/month billed annually.
> - 20,000+ pages a month, or JSON on 4,000+ pages: Standard at $99/month, or $83 billed annually.
>
> 👉 [Open a free Firecrawl account with 1,000 monthly credits](https://firecrawl.link/frvps)

## Every Firecrawl plan, price and who it fits

Firecrawl sells five self-serve tiers plus a quote-based Enterprise plan. Annual billing saves 16.7% to 20%, and every price is in US dollars.

| Plan | Price | Credits/month | Concurrent browsers | Best for | Sign up |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | 1,000 | 2 | Testing an idea or running one small agent | [ Free plan](https://firecrawl.link/frvps) |
| Hobby | $19/mo, or $16/mo annually ($190/yr) | 5,000 | 5 | Hobby projects, small teams, a few thousand pages | [ Hobby plan](https://firecrawl.link/frvps) |
| Standard | $99/mo, or $83/mo annually ($990/yr) | 100,000 | 25 | Production RAG or agents past ~21,000 pages | [ Standard plan](https://firecrawl.link/frvps) |
| Growth | $399/mo, or $333/mo annually ($3,990/yr) | 500,000 | 50 | Teams running several pipelines | [ Growth plan](https://firecrawl.link/frvps) |
| Scale | $749/mo, or $599/mo annually ($7,190/yr) | 1,000,000 | 100 | Bursty workloads that need carryover | [ Scale plan](https://firecrawl.link/frvps) |
| Enterprise | Quote-based | Custom | Custom | SSO, zero data retention, IP-restricted keys | [ Request Enterprise pricing](https://firecrawl.link/frvps) |

Enterprise pricing isn't published anywhere, so treat any specific number you see quoted elsewhere as invented. Standard and above add a DPA; SOC 2 Type II applies to every tier including the free one.

Price per 1,000 credits falls fast as you climb: $3.80 on Hobby, $0.99 on Standard, $0.80 on Growth, $0.75 on Scale. That spread, not the headline monthly fee, is what decides most purchases.

## What one credit actually buys

A credit is not a page in the general case. The plainest scrape or crawl page costs 1. Everything else multiplies.

- **Basic scrape or crawl page:** 1 credit, Markdown or HTML.
- **JSON, Question or Highlight output:** 5 credits per page, because the structured formats add 4. Extracting five fields from 10,000 product pages is a 50,000-credit job, not 10,000.
- **PDF:** billed per PDF page, and a 6-page PDF in one test cost 6 credits while a 2-page PDF cost 2.
- **Search:** 2 credits per 10 results, rounded up, plus 1 credit for each result page you then scrape. 11 results bills 4 credits before any scraping.
- **Map:** the billing docs say 1 credit per call; the pricing page table says 1 credit per page found. A 30-URL map could bill 1 or 30 depending on which one you believe. Budget for the higher figure.
- **Interact:** 2 credits per browser minute for code-driven sessions, 7 with an AI prompt attached.
- **Monitor:** 1 credit per page per check, or a flat 7 per page per check with the deterministic-extraction engine.
- **x.com requests:** 30 credits, or 34 with JSON.
- **LinkedIn profiles and company pages:** served from third-party data providers at 5 to 40 credits per record.
- **PII redaction:** 4 extra credits per page.
- **Agent:** still in preview, 5 free runs a day, dynamic pricing after that, and `maxCredits` defaults to 2,500.

One number worth internalizing: a real account's 30-day log showed 694 successful scrape jobs consuming 1,725 credits, about 2.5 credits per job. Extra output formats and long PDFs push the average above the 1-credit floor, so budget at 2 to 2.5 credits per page unless every request is plain Markdown.

## The real cost per page, and where Hobby stops making sense

This is the part most pricing write-ups skip. Your cost per page on Hobby depends entirely on how much of the allowance you use.

At 5,000 credits fully consumed, Hobby works out to **$0.0047 per page**. Use half the allowance and it's $0.0093. Use 1,000 credits and you're paying $0.0233 per page for the same product. Standard's 100,000 credits at $99 put the rate at $0.99 per 1,000, roughly a quarter of Hobby's.

Top-ups cost more than the plan rate. On Hobby, $5 buys 1,000 extra credits, against $3.80 per 1,000 inside the plan. Standard gets 2,000 credits per $5, Growth 2,500 and Scale 5,000, so the penalty for running dry shrinks as you move up.

Run the crossover. Hobby plus top-ups reaches $99 at 21,000 credits: $19 for the plan and $80 for 16,000 extra credits. Past that volume, Standard's flat $99 is the cheaper route to the same 100,000 credits, and it adds 25 concurrent browsers instead of 5.

A couple of worked examples using the rates above:

- **Ten competitors a week:** one search (2 credits), a 20-page crawl (20), five JSON extractions (25). That's 47 credits per competitor, 470 a week, roughly 2,000 a month. Hobby covers it with room to spare.
- **3,000 pages a month of plain Markdown:** 3,000 credits. Hobby, comfortably.
- **20,000 pages a month of JSON extraction:** 100,000 credits. Standard, exactly.

The ugly case is the bursty one. A team that needs 50,000 pages in one month and almost nothing the next pays $297 across three months of Standard to use one month of capacity, because credits expire. There's no monthly pause on any plan below Scale.

👉 [See what Standard's 100,000 credits cost on annual billing](https://firecrawl.link/frvps)

## Billing rules that decide whether it's worth it

None of these are on the pricing table's headline. All of them change what you actually get for the money.

- **Credits expire every month** on Free, Hobby, Standard and Growth. Only Scale ($749) rolls unused credits into the next month, and only for one month.
- **The free plan has no pay-as-you-go.** When the 1,000 credits run out, requests fail with HTTP 402 until the monthly reset on the 1st.
- **Upgrades are not prorated.** They take effect immediately at the full new-plan price, the billing cycle restarts, and unused credits migrate across. Moving from monthly to annual on the same tier counts as an upgrade. Downgrades wait for the renewal date.
- **A crawl without a `limit` defaults to 10,000 pages.** On a small balance the job fails before it starts. Always pass a limit.
- **Cached pages come back by default.** Firecrawl may serve a copy up to two days old unless you set `maxAge` to 0. Fine for a docs crawl, wrong for price checks.
- **Failed page fetches still bill.** A page that returns 403 or 404 is returned to you and costs 1 credit. A scrape that returns no document at all isn't charged.
- **Browser sessions are the expensive line item.** Two Interact sessions in one reconciliation cost 98 credits.
- **The overage allowance is headroom, not credit.** It runs from 1,500 credits on Hobby to 600,000 on Scale, keeps a burst alive while a top-up settles, and then stops.
- **MCP calls have a daily allowance Firecrawl doesn't publish.** One editorial team's usage page logged 2,351 credits of work over the first 19 days of November while the balance panel showed 1,000 used, with the gap attributed to that unpublished MCP quota. If you rely on the Claude or ChatGPT connectors, watch the usage page rather than the balance.
- **You can cap spend per key.** Every API key accepts daily, weekly or monthly credit limits, and paid plans accept a monthly pay-as-you-go cap in $5 steps. A blank cap means no limit, which is how agents burn through budgets overnight.

That last point matters more than it sounds. Firecrawl's MCP tool descriptions don't state what a call costs, and a developer request on GitHub asked for exactly that, noting that neither the assistant nor the person approving a call can weigh the price first. An agent in a loop calling crawl with no limit can spend a month's credits in a minute.

👉 [Start a paid plan and set a per-key credit cap before your agent runs](https://firecrawl.link/frvps)

## Does the Markdown output actually save you tokens?

Firecrawl's pitch is that its Markdown uses 93% fewer input tokens than raw HTML. That's the vendor's figure, and an independent study lands in the same place.

Actual Intelligence Labs fetched 252 URLs across 84 sites in October 2026 and counted tokens with OpenAI's tokenizer. Firecrawl's default Markdown averaged 1,624 tokens per page against 26,798 for raw HTML, a 94% cut. Content recall was 90%, the highest of the 12 pipelines tested; raw HTML and Jina Reader hit 83%, trafilatura 66%.

The comparison that matters for your wallet is against the free tools, and there Firecrawl loses on volume. The same study measured trafilatura's output at 487 tokens per page, so Firecrawl uses **2.91 times as many tokens**, and 1.42 times as many as BeautifulSoup's plain text. Link targets and Markdown wrappers make up 37% of Firecrawl's token count. Strip the link targets and you get 931 tokens, which is still above trafilatura but with far better recall.

So the break-even depends on what you're comparing against. Versus raw HTML, at $0.0047 per page and roughly 87,000 tokens saved per page, the API pays for itself as long as your model charges more than about $0.054 per million input tokens (Claude's tokenizer inflates counts, so its effective line is nearer $0.037). Versus trafilatura, you're paying for coverage and structure, not for token savings.

Two more things the tests turned up.

**Coverage gains are real but narrow.** Of 247 URLs cited across 38 published posts, a plain GET with text extraction read 228 of the 245 still online, or 93%. Firecrawl recovered 16 of the 17 failures; Jina recovered 8. Eleven of the misses came from Forbes, Reuters and Bloomberg returning 401 or 403. If your targets are ordinary blogs and docs pages, the free route already works most of the time.

**Output can balloon.** One scrape of an 8,745-word review returned 34,247 words, because infinite scroll pulled five more posts into the page. Running it again with `onlyMainContent` produced an identical file. That filter is on by default elsewhere and cut boilerplate leakage from 92% to 39% across 72 URLs, though it can also drop footer details like a contact email, so test with it off if you're scraping for leads.

On hard targets, the results are mixed. AIMultiple's Agentic Data Benchmark, published November 13, 2026, had agents using Firecrawl's tools answer 99.0% of 100 open-data questions correctly, against 53% for Claude's built-in search. On 100 questions about public Instagram, Facebook, X and YouTube accounts, Firecrawl scored 80.0% and Apify 98.0%. AIMultiple discloses that Apify and Zyte subscribe to its benchmarking service, so discount that second number accordingly.

## Firecrawl inside Claude Code: 19/20 accuracy at 3.13 times the price

This is the calculation almost nobody runs before wiring Firecrawl into a coding agent, and it's the one that decides whether the MCP server is worth enabling by default.

In the same October study, 20 single-page fact-finding tasks were run twice in Claude Code: once with Firecrawl's MCP server and once with the built-in WebFetch. Firecrawl answered 19 of 20 correctly. WebFetch answered 12. With no web tool at all, Sonnet got none of them right.

Then the bill. The MCP run used **4.06 times the tokens** and cost **3.13 times as much per task**, $0.0274 against $0.0096. The 20 tasks consumed 104 Firecrawl credits, about 5 per task.

The cause is structural. Firecrawl's MCP server exposes 28 tool definitions, and those add roughly 25,000 tokens to every model call whether you use them or not. WebFetch routes the page through Haiku and hands Sonnet a digest that runs 93 tokens at the median; the MCP hands over the page itself, 1,518 tokens at the median.

The practical rule: leave the MCP server off for anything WebFetch can read, and turn it on for the domains WebFetch can't. Of WebFetch's eight failures, four were rate limits or timeouts that a retry might fix, and three were persistent: the Guardian is blocked outright, and two small-business pages returned only a title or the word "Store". On persistent failures alone the MCP led 3 to 0, which is too small a sample to be confident about, but it's the only category where the extra cost buys something.

For agents outside Claude Code the calculus changes, since hosted MCP calls don't carry that 25,000-token tool tax in the same way. There, the limit is the unpublished daily allowance and the 5-credit average per task.

## Who shouldn't buy Firecrawl

**You want the answer to one question.** ChatGPT or Claude's own search handles "what does this company do" for free. Firecrawl earns its money when a program needs to read many pages repeatedly.

**You scrape static articles and can run a script.** trafilatura is free, produces 2.91 times fewer tokens, and handles ordinary blog and documentation pages at 66% recall against Firecrawl's 90%. If your pipeline can tolerate missing a third of the hard pages, you don't need to pay anyone.

**You need Google Maps, Instagram or marketplace data at scale.** Apify starts free and runs from $19/month, carries 114,000+ prebuilt Actors for specific sites, and scored 98.0% against Firecrawl's 80.0% on the social-account questions in the AIMultiple benchmark. That benchmark relationship is worth remembering when you read the number, but the general point about site-specific scrapers holds.

**Your data can't leave your network.** Firecrawl is AGPL-3.0 and self-hostable with Docker Compose, and credits become irrelevant. The self-hosted build ships without the managed anti-bot engine (Fire-engine), screenshots, page actions, Agent, Browser and Interact. It is, in Firecrawl's own framing, a different product.

## FAQ

**How many pages can I scrape on the free plan?**
1,000 credits a month, 2 concurrent browsers, no card required. That's 1,000 plain Markdown pages, 500 searches returning 10 results, or 200 pages of JSON extraction. One account ran 1,029 jobs over 30 days on the free tier with 1,025 successes, averaging about 2.5 credits per job.

**What happens when credits run out?**
On the free plan, requests return HTTP 402 until the monthly reset on the 1st. On paid plans, the overage allowance keeps requests running while a top-up settles; after that you're cut off unless a pay-as-you-go cap allows more spending.

**Can it scrape LinkedIn and X?**
X requests bill 30 credits each, or 34 with JSON, routed through a third-party API. LinkedIn profile and company data comes from data providers at 5 to 40 credits per record. Both are expensive per record compared with ordinary pages, so price the job before committing.

**Why does JSON cost five times as much?**
Because the structured formats add 4 credits to the 1-credit base. It's the single biggest driver of plan choice: 10,000 pages of Markdown fits Hobby with top-ups, while 10,000 pages of JSON needs Standard.

**What are the limits on the keyless MCP endpoint?**
Without an API key, the hosted endpoint exposes three tools (search, scrape, parse), capped per IP address per day at a level Firecrawl doesn't publish. Over the cap you get a 429, and some requests are refused outright as suspicious IPs. Plan on a free account rather than keyless if anything depends on it.

## The final rule

Match the plan to monthly credits, not to page count, then multiply by five for any page that needs structured output.

- Under 1,000 credits: free plan.
- 1,000 to 5,000: Hobby at $19.
- 5,000 to about 21,000: Hobby plus top-ups, with a monthly cap set.
- 21,000 to 100,000: Standard at $99.
- 100,000 to 500,000: Growth at $399.
- Bursty, with unused capacity you can't afford to lose: Scale at $749, or self-host.

Two things to confirm before you enter a card. First, count how many of your pages need JSON, Question or Highlight output, because that multiplier moves most buyers up a tier. Second, decide the per-key credit limit and the monthly pay-as-you-go cap now, while you're still the one deciding, rather than after an agent has spent a month's allowance in an afternoon.

👉 [Compare all six plans and start on the free tier](https://firecrawl.link/frvps)
