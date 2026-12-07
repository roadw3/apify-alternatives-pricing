# Apify alternatives: what each one costs per 1,000 pages, who fixes a broken scraper, and how to stop paying three bills at once

Apify retired its rental Actor pricing on October 1, 2026, and the remaining rental Actors are being migrated to pay-per-usage. If a pipeline of yours ran on a rented Actor, you now have three choices: rebuild it on Apify's usage pricing, follow the Actor's maintainer to their own service, or move that job somewhere else.

The billing that replaced it is the part people underestimate. Starter is $19/month, compute units cost $0.20 each on Free and Starter ($0.13 on higher plans), residential proxy runs about $8/GB, and prepaid usage you don't spend expires at the end of each billing cycle.

This comparison sticks to the numbers that decide the bill: price per 1,000 pages or records, what each free tier includes as of October 2026, and who is on the hook when a target site changes its markup.

> **If what you want is a bill you can predict:** treg has no subscription and no seats. You call a provider endpoint through one token and pay that provider's own published rate from a prepaid balance at $0.000 markup. A new team gets $1.00 of credit once, with no card required. 👉 [Create a team and claim the $1.00 credit](https://go.treg.to/frvps)

## What does treg actually sell?

There is no Starter, Pro or Enterprise ladder to compare. treg is a catalog of 4,200+ provider endpoints behind one base URL and one token, with 178 documented operations plus a call route that relays the real upstream request. No seat count, no monthly minimum, no annual commitment. So the plan table is really a table of ways to pay for a single call.

| Route | What you pay | What's included | Who it fits | Get started |
| --- | --- | --- | --- | --- |
| Catalog call on treg's key | The provider's own published rate, $0.000 markup, deducted from your prepaid balance | Full catalog, one token, REST and MCP and CLI sharing the same balance | Teams replacing a subscription with per-call spend | [Pay per call from a prepaid balance](https://go.treg.to/frvps) |
| Call with your own provider key | Nothing to treg; that call is never metered | Your existing provider contract, held server-side and never exposed to the caller | Teams already paying a scraping or data provider | [Bring an existing provider key](https://go.treg.to/frvps) |
| Anonymous call on a verified public route | Free | No provider account, no token | Checking one endpoint before committing | [Try a catalog call before signing up](https://go.treg.to/frvps) |

Three details matter more than the table. An endpoint with no published price is refused rather than served free, so you can't wander into an unpriced bill. If your own key fails (rejected, out of credit, rate-limited), treg sends the request once more on its own key, bills your balance for it and discloses that on the response, and a team can switch that behavior off. When several providers cover the same job, the catalog lists them side by side with measured success rate, speed and price. It compares; it doesn't pick for you and doesn't fail over silently.

The interfaces are the same balance. A REST call, an MCP tool call from Claude or Cursor, and a CLI run all draw on one prepaid amount, which matters if part of your team works in code and part works in an agent client.

## How the bill behaves once you run real volume

Apify's total comes from three meters running at once: the plan fee, platform usage, and whatever each Actor charges per result or per event. Ten gigabytes of residential proxy in a month is $80 before any Actor fee, roughly four times the Starter plan itself.

The unit prices aren't the problem. The problem is that a generic or self-built Actor bills pure compute-unit usage that moves with run time and memory, while most Store Actors add a per-result rate visible only on that Actor's own page. A January 2026 G2 review from web designer Deep G. says it directly: "the pricing can become expensive when you run scrapers at scale," with costs climbing on data-heavy sources and frequent crawls.

Per-call alternatives publish the unit price up front, and even then the headline number can mislead. Zyte charges $0.13 to $1.27 per 1,000 HTTP requests and $1.01 to $16.08 per 1,000 browser-rendered ones, so the tier you land on for the same thousand pages can cost sixteen times the cheapest one. ScrapingBee prices in credits that depend on the options you enable: a premium residential proxy costs 10 credits without JavaScript rendering, 25 with it, and a stealth proxy 75.

Per-call pricing only helps if you can see the number before the request goes out. treg's catalog search returns price next to each provider covering the job, and the balance is deducted at the provider's own rate rather than a marked-up one. 👉 [Search the catalog by job and check prices first](https://go.treg.to/frvps)

## Who fixes it when a target site changes?

This is where the alternatives split cleanly, and it costs more working hours than the price difference usually does.

Bright Data writes and maintains its own library of 1,400+ pre-built scrapers. Most site-specific scrapers on the Apify Store come from independent developers instead, inside a marketplace of 87,000+ Actors with uneven maintenance and pricing. An August 2026 G2 review from front-end developer Oaida A. describes the practical result: "some popular actors are poorly maintained," and one Actor broke after an update until their pipeline began throwing errors.

Vendors have started answering that with repair automation. Bright Data's Scraper Studio prepares a fix when a scraper breaks and runs it after you approve; Octoparse advertises AI-assisted XPath plus automatic selector self-repair in its desktop app.

treg sits at a different layer. It relays the provider's real path, parameters and response verbatim, and models none of those APIs, so a provider changing its own API doesn't break the integration you wrote. What arrives is still whatever that provider returns, which means a field changing upstream is your parsing problem. The trade you're making is one integration against many, not immunity from site changes.

## Free tiers as of October 2026

Worth knowing before you pay anything, because the sizes differ by orders of magnitude:

- **Firecrawl** — 1,000 credits/month, one credit per page
- **Bright Data** — 5,000 records/month
- **ScrapingBee** — 1,000 trial credits, no permanent free tier
- **Browse AI** — 50 credits/month
- **Octoparse** — 10 tasks, up to 10,000 rows per export
- **Zyte** — $5 credit for 30 days
- **Apify** — $5 of monthly usage credit that doesn't roll over
- **treg** — $1.00 credit once per new team, no card, plus free anonymous calls on verified public routes

Fifty credits a month on Browse AI is a trial, not a tier. If your volume is a few hundred pages a week, that distinction decides more than any feature comparison.

## Apify alternatives compared on verified pricing

Prices below are reported figures as of October 2026, not quotes pulled live from each vendor's checkout. Treat them as a starting point for your own check.

| Tool | Billing unit | Entry price | Free tier | Watch out for |
| --- | --- | --- | --- | --- |
| Apify | Plan fee + compute units + per-Actor fees | $19/mo Starter, $199 Scale, $999 Business | $5 usage credit/month, expires | Unused prepaid usage expires each cycle; 87,000+ Actors mostly third-party |
| Bright Data | Per 1,000 records, or per product | $1.50 per 1,000 records; plans around $499/mo | 5,000 records/mo | Unlocker, Browser API, SERP, Datasets and proxies sold separately; Datasets orders start at $250 |
| Zyte | Per successful response, priced by target difficulty | $0.13–$1.27 per 1,000 HTTP; $1.01–$16.08 rendered | $5 for 30 days | Hard targets land at the top of the range |
| ScrapingBee | Credits per request, by options | $19/mo Hobby | 1,000 trial credits | Stealth proxy is 75 credits per request |
| Firecrawl | Credits per page | $19/mo, about $16/mo billed yearly | 1,000 credits/mo | 1 credit per page; failed requests aren't billed |
| Octoparse | Flat monthly by tasks | $83/mo, $69/mo billed annually | 10 tasks | Some templates bill per result; 680+ templates as of September 2026 |
| ScraperAPI | Per successful request | $49/mo ($44 annual) for 100,000 requests | Free tier plus 7-day trial | A proxy and rendering layer; parsing stays your code |
| Oxylabs | Credits under a unified Web API | Around $49/mo for the scraper API; residential proxies from about $99/mo | $5 welcome credit, no free plan | Moved to credit pricing; the old Web Scraper API survives as "Classic," so older quotes don't compare |
| Browse AI | Credits per row extracted | $19/mo billed annually | 50 credits/mo | Integration counts are reported as both 7,000+ and 9,000+ |

## Which one fits your job?

**You run an agent that waits on each answer.** Apify's general-purpose `ai-web-scraper` Actor took 27 to 101 seconds per page in a third-party test run on July 7–8, 2026. Fine for overnight batches, painful for an agent blocking on every call. Look at a per-call endpoint that returns a single page, which is what treg's routed extract and search endpoints are for.

**You already pay a provider.** Registering that key with treg costs nothing and those calls are never metered, so you keep your contract and gain one interface for everything else. This is the cheapest migration path on the page.

**Your targets are heavily protected and volume is high.** Bright Data at $1.50 per 1,000 records with self-maintained scrapers is built for that, and $499/month plans make sense once you're past the point where per-call arithmetic matters.

**You need a browser you can drive.** Apify's browser Actors run inside its containers and expose no endpoint to connect to. Bright Data's Browser API hands Playwright and Puppeteer a `wss://` endpoint and Selenium a WebDriver endpoint. If your code needs to attach, that difference decides it before price does.

**You have no code and no intention of writing any.** Octoparse at $69/month annual, or Browse AI at $19/month annual for monitored pages, will get you further than any API.

**You scrape one site occasionally.** Firecrawl's 1,000 free credits a month at one credit per page covers it, and the $19 Hobby plan covers a lot more.

## FAQ

### Is there a free Apify alternative?

Several, within limits. Firecrawl gives 1,000 credits a month, Bright Data 5,000 records, Octoparse 10 tasks, Zyte $5 for 30 days, Browse AI 50 credits. treg gives $1.00 once and serves anonymous calls on verified public routes free. None of these replace a real production volume for long.

### How much work is migrating off Apify?

Less than a platform switch implies, if you drop the Actor abstraction. The three official paths are rebuilding on usage pricing, following the maintainer, or replacing the job. With a per-call catalog, an Actor that fetched product pages becomes one endpoint call with the same inputs, and the output shape is the provider's rather than a marketplace developer's.

### Per-result or per-usage: which is cheaper?

Per-result wins when most of your requests fail, because several providers bill only successes (ScraperAPI charges only on successful requests, Zyte per successful response, Firecrawl doesn't bill failures). Per-usage wins when you know your targets are easy and volume is steady. The one cost nobody quotes is your own retry loop: a failed call you retry four times is five calls on a per-call plan, so tell the agent to skip and report rather than try harder.

## Before you order

Match the billing unit to your failure rate, then check three things in writing: whether unused balance expires, what the overage rate is once you pass the included volume, and whether you can export everything you've collected.

For most readers coming off an Apify subscription, the deciding factor is that treg removes the subscription entirely. You pay the provider's rate per call, your own keys stay free, and the $1.00 credit is enough to run a real endpoint against your own target before spending anything.

👉 [Start with the $1.00 credit and price your first call](https://go.treg.to/frvps)
