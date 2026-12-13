# Oh Dear vs Pingdom: cheaper at 10, 25 or 100 sites? What the $55 plan bundles, the 98% jump at site 11, and when Pingdom is the better buy (full 9-plan table)

Count one Pingdom uptime check against one Oh Dear site and Pingdom is the cheaper bill at every size Oh Dear publishes. Ten sites cost $18 a month on Pingdom against $55 on Oh Dear. At 100 sites it's $149 against $275. The multiple narrows as you grow, from roughly 3× at 10 sites to about 1.5× at 200.

Two numbers you'll see in search results are out of date. Oh Dear's $17 plan covers **2 sites**, not 10; the "$17 for 10 sites, $34 for 25, $59 for 100" list has been retired. Oh Dear's own comparison page also quotes Pingdom at "$15 a month" with metered users, but that page is dated June 2026. Pingdom's current pricing page says $18 a month ($16.50 on annual billing) with unlimited users on every tier.

The rest of this article is about which of those two bills fits your situation, what the Oh Dear site count actually includes, and the point where its plan ladder turns expensive.

> **Most agencies end up on Freelance or Studio.** Freelance is $55/mo for 10 sites and servers, Studio is $109/mo for 25. Every plan carries identical features (all check types, unlimited users, SSO, status pages), so the only variable is headroom. Solo at $17 covers 2 sites, which is enough if you're watching your own product rather than a client list.
> 👉 [See the current Oh Dear plans and prices](https://ohdear.app/pricing?via=li)

## The full Oh Dear price list, 2 sites to 200

| Plan | Sites + servers | Monthly (USD) | Per site / month | Sign up |
| --- | --- | --- | --- | --- |
| Solo | 2 | $17 | $8.50 | [Start with Solo](https://ohdear.app/pricing?via=li) |
| Solo Plus | 5 | $32 | $6.40 | [See Solo Plus](https://ohdear.app/pricing?via=li) |
| Freelance | 10 | $55 | $5.50 | [See Freelance](https://ohdear.app/pricing?via=li) |
| Studio | 25 | $109 | $4.36 | [See Studio](https://ohdear.app/pricing?via=li) |
| Agency | 50 | $165 | $3.30 | [See Agency](https://ohdear.app/pricing?via=li) |
| Agency Plus | 75 | $219 | $2.92 | [See Agency Plus](https://ohdear.app/pricing?via=li) |
| Portfolio | 100 | $275 | $2.75 | [See Portfolio](https://ohdear.app/pricing?via=li) |
| Portfolio Plus | 150 | $365 | $2.43 | [See Portfolio Plus](https://ohdear.app/pricing?via=li) |
| Scale | 200 | $439 | $2.20 | [See Scale](https://ohdear.app/pricing?via=li) |
| Enterprise | 200+ | Quote | — | [Request Enterprise pricing](https://ohdear.app/pricing?via=li) |

Annual billing is charged at ten times the monthly price, so you pay for 10 months and get 12 (16.7% off). Oh Dear counts **sites and servers in the same slot**, so a server monitor uses up one of your two on Solo. Above 200 sites the plan list stops and pricing goes to a quote.

## Why a site costs $5.50 on Oh Dear and $1.80 on Pingdom

An Oh Dear site is a bundle of checks running on different clocks, not one URL pinged every minute. Per Oh Dear's documentation, uptime runs every minute (settable from 1 to 60), the SSL certificate every 30 minutes, performance every 15 minutes, DNS every two hours, and the broken-link and mixed-content crawl once a day. On top of that: Lighthouse once a day by default, sitemap monitoring, domain expiry, DNS blocklist checks against 11 lists, cron job monitoring and port scanning.

Pingdom's per-check price buys a narrower thing done well. It probes over HTTP(S), HTTP Custom, ping, TCP, UDP, DNS, SMTP, POP3(S) and IMAP(S), runs page speed tests every 30 minutes from a region you pick, and replays multi-step transactions such as logins and checkouts. At $18 a month you get 10 uptime checks, one advanced check and 50 SMS alerts.

At 25 sites the comparison is $109 a month against $40 for availability alone. The extra $69 buys a crawler, Lighthouse, client reports and cron monitoring. If you already pay for those separately, Oh Dear can come out ahead. If you don't need them, you're paying for software you won't open.

## The plan jump that catches agencies

Oh Dear has nine tiers between 2 and 200 sites. Pingdom has a 22-step ladder running to 30,000 checks. Fewer steps means bigger ones, and the eleventh site is the expensive one: it pushes you from Freelance at $55 to Studio at $109, a 98% increase for one additional site.

That changes the real per-site price. At 10 sites you pay $5.50 each. Add an eleventh and you're at $9.91 per site, close to double the headline rate. The 26th site adds $56 and the 51st adds $54. Pingdom's equivalent steps cost $22 (10 to 25 checks) and $38 (25 to 50).

If your client list sits just above 10, 25 or 50 sites, run the maths on the next tier up before you commit, or check whether you can park the overflow on a second account.

## Which currency you're quoted matters

Oh Dear is a Belgian company and bills in euros. Visitors outside the US see EUR prices, and the USD list runs about 10% to 13% higher. Ten sites is €49 or $55 depending on where you're reading from; Solo is €15 or $17. If you're comparing Oh Dear against a US-priced competitor and the gap looks bigger than these numbers suggest, check the currency toggle on the pricing page first.

## SMS is included on one side, bring-your-own on the other

Pingdom bundles SMS alerts into every tier, starting at 50 messages a month at the entry level. Oh Dear supports SMS as a notification channel on all plans, but its docs ask for your own Vonage API key and secret, so Vonage bills you per message. If paging by text matters to your team, that's a small recurring cost on Oh Dear and a hard cap to watch on Pingdom. Email, Slack, Teams, PagerDuty, Opsgenie and webhooks cost nothing extra on either side.

Both vendors give you a way to test before paying. Oh Dear runs a 10-day trial with every feature unlocked and no credit card, and new customers get a 30-day money-back guarantee on top.

👉 [Start the 10-day Oh Dear trial](https://ohdear.app/pricing?via=li)

## When Pingdom is the better call

There are four situations where the cheaper per-site bill is also the correct choice:

- **You need scripted transactions.** Login, signup, search and checkout flows replayed step by step. Oh Dear's feature list has no multi-step browser check at all.
- **You need reach.** Pingdom probes from more than 100 servers worldwide. Oh Dear documents 33 checker servers in 16 cities, and Faun.dev's criteria scoring gives it 55 for location coverage against Pingdom's 82.
- **You need real user monitoring.** Pingdom sells RUM as a separate subscription from $18 a month for 100,000 pageviews. Oh Dear has no RUM product.
- **You watch many short-lived endpoints.** Pingdom's 22-step ladder lets you add a handful of checks at a time. Oh Dear makes you buy a whole tier. The trade-off is that Pingdom charges overage fees when you exceed your check limit, which Toolradar lists as its main watch-out.

## What Oh Dear can't do

These limits come from Oh Dear's own documentation and are worth knowing before you commit:

- The broken-link crawl stops at **5,000 pages or 20 minutes** per run. Large sites get a partial crawl, not a full one.
- The crawler doesn't execute JavaScript, so links injected by scripts are missed.
- AI-powered checks are free for the first 5 calls, then you supply your own provider API key.
- There is no separate WCAG audit, only the Lighthouse accessibility score.
- Status pages keep up to 90 days of uptime history.
- Lighthouse runs once a day by default (or every 2 to 5 days). If you ship front-end changes several times a day, that cadence will lag behind you.
- Neither tool does incident management or on-call scheduling.

Oh Dear does cover things Pingdom doesn't: sitemap validation, domain expiry, DNS blocklist monitoring, port scanning, cron checks, scoped client access for agencies, and white-label status pages and reports. It also ships an official MCP server and a full API on every plan, and hosts data in the EU with a DPA available to sign.

## What other buyers say

Toolradar's comparison page, with prices checked on 3 December 2026 and ratings from 19 November 2026, gives Oh Dear **4.5/5 from 100 reviews** (SourceForge 4.3, G2 4.7) and Pingdom **3.8/5 from 85 reviews** (Capterra 4.5, Trustpilot 2.3). Faun.dev scores Oh Dear higher on ease of use (86 vs 72) and documentation (84 vs 58), and Pingdom higher on check types (74 vs 72) and location coverage (55 vs 82). Oh Dear publishes customer logos including Bitmovin, Laravel, Stanford University and Takeaway.com.

## How to decide

Match your situation to a line:

- **One or two sites of your own** → Solo, $17/mo. Nothing above it adds features, only slots.
- **Around 10 client sites** → Freelance, $55/mo. Best per-site rate in the ladder at $5.50.
- **11 to 25 sites** → Studio, $109/mo. Budget for the jump rather than being surprised at checkout.
- **Availability and transaction flows only** → Pingdom costs less at every size Oh Dear publishes, and its transaction checks are the reason to pick it.
- **You'd otherwise buy a crawler, Lighthouse and client reporting** → Oh Dear's bundle is the reason to pay more per site.

Three things to confirm before you enter a card: switch the pricing page to the currency you'll actually be billed in, count servers alongside sites so you don't land one slot short, and check where your site count will be in six months. Annual billing at ten months' price is worth taking if you'll stay a year, and the 30-day money-back guarantee covers the case where you don't.

👉 [Pick your Oh Dear plan and start the free trial](https://ohdear.app/pricing?via=li)
