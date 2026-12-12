# Fish Audio premium plan: what “Premium” actually means, what Plus, Pro and Max cost, and which tier you should buy (with a full price and per‑minute table)

There is no Fish Audio plan called Premium. The paid tiers are **Plus at $15/month** ($11/month if you pay $132 for a year), **Pro at $100/month** ($75/month, $900 a year) and **Max at $999/month** ($749/month, $8,988 a year), sitting on top of a free tier. For almost everyone searching for a “premium plan”, the tier you want is Plus. Buy it monthly for the first cycle, watch your real minute usage, then move to the $132 annual only if you actually brush against the 200‑minute cap.

The word does show up on Fish Audio’s own pricing page, which is where the confusion starts. The FAQ there says:

> “Free plan gives you free generations per month while Premium provides credits for up to 200 minutes of highest quality speech generation.”

Two hundred minutes is exactly the Plus allowance. “Premium” in that sentence is Plus. Third‑party write‑ups use the word the same loose way, as a category label for anything paid.

## The short version: which tier to pick

- **Solo creator doing paid work, up to 200 minutes a month:** Plus. $15 monthly, or $132 a year for a $48 saving. 👉 [Start on Plus at $15 for the first month](https://fish.audio/plan?fpr=updths)
- **Three people, or scripts that run past 15,000 characters:** Pro. $100 monthly or $900 a year, three seats included.
- **Ten seats, or 15 professional voice slots:** Max. $999 monthly or $8,988 a year.
- **You can call an API and don’t need the web editor:** price the pay‑as‑you‑go API first. At 1,000 minutes a month it comes out around $20.80 against Pro’s $75 annual.

## All four plans, side by side

| Plan | Price (monthly / yearly) | Credits and included minutes | Per generation / voices and seats | Buy |
| --- | --- | --- | --- | --- |
| **Free** | $0 | 8,000 credits, up to 7 minutes | 500 characters; 3 public voice slots | [Use the free tier](https://fish.audio/plan?fpr=updths) |
| **Plus** | $15 / $11 per month ($132 a year, save $48) | 250,000 credits, up to 200 minutes | 15,000 characters; unlimited public + 10 private slots, 1 professional slot | [Get Plus](https://fish.audio/plan?fpr=updths) |
| **Pro** | $100 / $75 per month ($900 a year, save $300) | 2,000,000 credits, up to 1,620 minutes | 30,000 characters; unlimited voice slots, 5 professional slots, 3 team seats | [Get Pro](https://fish.audio/plan?fpr=updths) |
| **Max** | $999 / $749 per month ($8,988 a year, save $3,000) | 25,000,000 credits, up to 20,000 minutes | 10 team seats, 15 professional voice slots | [Get Max](https://fish.audio/plan?fpr=updths) |
| **Enterprise** | Not listed; contact sales | Custom | Custom, with zero data retention and on‑premise deployment | [Ask about Enterprise](https://fish.audio/plan?fpr=updths) |

Enterprise doesn’t appear on the public pricing page at all. One pricing snapshot from late November 2026 records a one‑time platform fee from $10,000 plus a $10,000 monthly minimum on a 12‑month commitment, running in your own VPC, on‑premise or in an air‑gapped environment. That figure comes from a single third‑party record, so treat it as a starting range to ask about, not a published price.

Commercial use starts at Plus. You also need to be using voices you own and have verified, which matters more than the tier itself (see below).

## What a minute actually costs on each tier

Divide the plan price by the minutes on the plan card and you get the best‑case rate, assuming you burn the whole allowance:

| Plan | Monthly billing | Yearly billing |
| --- | --- | --- |
| Plus | $0.075/min | $0.055/min |
| Pro | $0.062/min | $0.046/min |
| Max | $0.05/min | $0.0375/min |

Pro is roughly 17% cheaper per minute than Plus, and Max is cheaper again. That gap is not the reason to buy Max. Max is priced for 10 seats and 15 professional voice slots. A solo creator paying $999 to get minutes at $0.05 is overpaying by about $900 compared with Pro plus the odd API top‑up.

**Watch out for old Max numbers.** Articles written in October and November 2026 list Max at 6,250 minutes and $0.16 per minute, because the page they read said so. The current card says up to 20,000 minutes. If you find a review telling you Max is the worst value per minute, it’s working from a stale or misread figure.

The credits math on the page isn’t clean either. The FAQ states about 1,250 credits per minute (one credit per UTF‑8 byte of text, roughly 1,250 bytes for a minute of English speech). Some trackers recorded 600 to 625 credits per minute from the same page, which would stretch Plus to 400 minutes or more. The plan cards are a third set of numbers: 250,000 credits on Plus for 200 minutes implies 1,250; Max’s 25,000,000 credits are 12.5 times Pro’s but the card gives it 20,000 minutes rather than 12.5 times 1,620. Budget with the minutes printed on the card. That’s the conservative reading, and running dry mid‑project is the failure mode that costs you money.

👉 [See all four tiers and the current allowances](https://fish.audio/plan?fpr=updths)

## Four things the pricing page doesn’t tell you

**1. Credits reset and do not roll over.** Unused minutes expire at the end of each billing cycle. If you cancel or downgrade, remaining credits are void. Plans renew automatically at whatever the non‑promotional price is at renewal time, with no prorated refunds. Plan credits and API credits are separate pools; a subscription does not top up your API balance.

**2. The per‑generation character cap is the real upgrade trigger.** Free allows 500 characters per generation, Plus 15,000 and Pro 30,000. Paste a chapter into the box and it gets truncated. Solo creators who move from Plus to Pro usually do it because a script won’t fit in one generation, not because 200 minutes ran out. If your work is short ads and social clips, 15,000 characters is plenty.

**3. There is no published price for an extra seat.** Pro includes three seats, Max includes ten, and the plan page lists no add‑on. A fourth person on Pro means jumping to Max. On annual billing that works out to $25 per seat per month with three people on Pro, and $74.90 per seat with ten on Max. A team of four or five should look at three seats plus API calls, or splitting across two accounts, before committing to a $749/month bill.

**4. Pro’s “7 days money back guarantee” is not a trial.** The Pro card promises it. The terms say fees already paid are not refunded except as the agreement expressly provides, and the help centre describes purchases as non‑refundable, accidental ones included, with a processing fee of around 15% possible when support reviews a case. Read that as a dispute path, not a free week. Buy monthly for the first cycle and you’ve built your own trial for $100.

## Commercial rights: read the free tier card carefully

The Free Tier feature list on the pricing page includes the words “Commercial use”. The FAQ and every third‑party record say the opposite: the free tier is for personal, non‑commercial projects only, and published audio from it needs a credit to Fish Audio or fish.audio in the title or description. Assume paid is the commercial starting line, check the terms before you invoice a client, and keep the subscription active for the period in which the audio was produced. Audio made before or after a paid subscription is not covered.

The other half of the licence is the voice itself. Fish Audio requires that you use voices you own and have verified for commercial work. Its public voice library is a browsing feature, not a licence; the platform has had documented problems with uploaded celebrity and game‑character voices, and the company’s own position is that it removes clones once an owner proves ownership. If a client asks whether the voice in the ad is cleared, “it was in the public library” is not an answer.

👉 [Compare Plus and Pro on the pricing page before you pay](https://fish.audio/plan?fpr=updths)

## Subscription or API? Run the numbers first

The API bills separately and needs no subscription. Text to speech on s3‑pro costs $15 per million UTF‑8 bytes, which works out to roughly $1.25 per hour of English speech, or about $0.0208 a minute.

- 60 minutes a month: about $1.25 on the API, against $15 on Plus.
- 1,000 minutes a month: about $20.80 on the API, against $75 for Pro on annual billing.
- 6,000 minutes a month: about $124.80 on the API, against $749 for Max on annual billing.

The subscription buys the web app, the voice slots, the seats and the editor. The API buys none of that. Pay‑as‑you‑go also caps you at 5 concurrent requests; concurrency packages start at $20/month for 10, $100/month for 15 and $500/month for 50, and topping up credit doesn’t raise the cap. If you write code and your output goes into a product rather than a timeline, the API is cheaper at every volume above a handful of minutes.

For testing there’s s3‑pro‑free at $0 under fair‑use limits, without the low‑latency mode or a data processing agreement. It’s the cheapest way to hear whether the model fits before you commit to either billing model. Voice Design costs $0.01 per successful API request, and is included in the web app from Plus upward.

👉 [Check plan prices before you default to the API](https://fish.audio/plan?fpr=updths)

## Three dates in December that affect API users

Plan prices have been steady for a couple of months; the API side has deadlines.

- **December 14, 2026:** Drama 3, the voice‑direction model, is at $10 per million UTF‑8 bytes against a $50 list price.
- **December 31, 2026:** Transcribe 2 Pro is $0.06 per audio hour instead of $0.16, and Voice Agent calls are $0.035 per minute instead of $0.07. Phone numbers cost $1.20/month plus $0.01 per minute; importing a SIP number or connecting WhatsApp carries no surcharge.
- **December 31, 2026:** the s1 and transcribe‑1 models retire. Requests to s1 are served and billed as s3‑pro at the same $15 per million bytes; transcribe‑1 requests move to transcribe‑2‑pro pricing.

None of this changes what Plus, Pro or Max cost. It matters if you’re choosing a stack this month rather than just upgrading a subscription.

## Where the $11 to $15 tier sits

Fish Audio’s nearest competitors start lower on paper. ElevenLabs has a $6/month Starter tier and a $99/month Pro plan; Cartesia starts at $5/month; MiniMax Audio at $5/month; Typecast at $5/month with a 3,000‑credit lifetime free allowance. Those entry prices buy much smaller allowances than Plus’s 250,000 credits and 200 minutes, which is why KeenVerdict scored Fish Audio 9.0 on value (8.3 on features and 8.3 on ease of use) and ranked it second among AI voice generators, behind ElevenLabs at 9.1 and ahead of Murf AI, WellSaid and Descript. Its summary line was that Plus buys more audio per dollar than most creator plans in the category.

That’s a value judgement about list prices, not a feature‑for‑feature comparison. Voice quality, language coverage and cloning fidelity are the things to test with your own script; the free tier and s3‑pro‑free both let you do that for nothing.

## The final call

- Under 7 minutes a month and nothing commercial: stay on Free.
- Paid solo work, short scripts, under 200 minutes: Plus monthly at $15, then annual at $132 once a month of usage confirms it.
- Long scripts that break the 15,000‑character limit, or two colleagues who need access: Pro, monthly first at $100, annual at $900 after a month or two.
- More than three people, or you need 15 professional voice slots: Max, and check whether the API plus a smaller plan gets you there for less.
- Speech inside your own product, written by code: the API, with a concurrency package if you need more than 5 parallel requests.

Two things to confirm before you enter card details. First, that every voice you plan to publish is one you own and have verified, because the commercial licence starts at Plus and stops at the edge of your own voice rights. Second, that you’ve read the refund terms rather than the badge on the Pro card. Both are on the site, both are easy to skip, and both are the reasons people email support unhappy.

👉 [Pick your tier on Fish Audio’s pricing page](https://fish.audio/?fpr=updths)
