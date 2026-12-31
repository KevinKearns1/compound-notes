---
layout: post
title: "Tax-Loss Harvesting and the Wash Sale Rule: The Technique and Its Trap"
date: 2026-12-21
description: >-
  Selling a losing investment on purpose can lower your tax bill - but
  buy the same thing back too soon and the IRS erases the benefit
  entirely. Here's how tax-loss harvesting actually works, and the
  61-day rule that trips people up.
tags: [taxes, investing]
reading_time: 7
cover: /assets/images/covers/tax-loss-harvesting.svg
image: /assets/images/covers/tax-loss-harvesting.png
cover_alt: "A losing stock position being sold and its loss flowing to offset a gain elsewhere, with a 61-day calendar band blocking a too-soon repurchase of the identical position and a side path showing a similar-but-different fund allowed through immediately"
related: [capital-gains-tax-explained, what-is-a-robo-advisor, what-is-cost-basis, asset-location-explained, rsu-espp-taxes-explained]
---

I called tax-loss harvesting "the basic idea" in one sentence while explaining [capital gains tax]({{ '/capital-gains-tax-explained/' | relative_url }}), and then moved on. The [robo-advisor post]({{ '/what-is-a-robo-advisor/' | relative_url }}) called it "a real technique touched on" there, as if the full explanation lived somewhere else. It didn't, until now - and the part that actually trips people up, the wash sale rule, never got mentioned at all.

## The one-sentence version

Tax-loss harvesting is selling an investment that's down on purpose, so the loss can offset a gain elsewhere and lower your tax bill - but sell it and buy the same thing back too soon, and the IRS disallows the loss entirely.

## How the offset actually works

Capital losses offset capital gains first, dollar for dollar, no limit. If you sold one position for a $4,000 gain this year and harvest an $11,000 loss on another, the two net to a $7,000 loss - not a $4,000 gain you owe tax on.

From there, a net loss can offset up to **$3,000 of ordinary income** per year ($1,500 if married filing separately) - your paycheck, not just other investment gains. Anything left over doesn't expire; it carries forward to next year, and the year after, for as long as it takes to use up.

Running the $7,000 net loss from above through that sequence:

- $3,000 used against ordinary income this year
- $4,000 carried forward to next year

That carryforward keeps working the same way every future year until it's exhausted - it isn't a one-time, use-it-or-lose-it deduction.

## The rule that erases the whole benefit

The catch is the **wash sale rule**: if you sell an investment at a loss and buy the same or a "substantially identical" security within 30 days before or after the sale, the IRS disallows the loss. That's a **61-day window** total - 30 days on each side plus the sale date itself - not just 30 days after.

Say you bought a fund for $8,000, it's now worth $5,000, and you sell it to harvest the $3,000 loss. If you buy the identical fund back 15 days later:

- The $3,000 loss is disallowed for this year's taxes
- It isn't gone, though - it gets added to the cost basis of the new shares: $5,000 repurchase price + $3,000 disallowed loss = **$8,000 adjusted basis**

So in a regular taxable account, a wash sale mostly just delays the benefit until you eventually sell the replacement shares for good - annoying, but not catastrophic.

**It's worse inside an IRA.** If you sell at a loss in a taxable account and buy the same security back inside an IRA or Roth IRA within the window, the loss is disallowed the same way - but IRA basis doesn't work like taxable-account basis, so there's no cost-basis adjustment to carry the loss forward into. The loss is just gone, permanently, under IRS Revenue Ruling 2008-5. The wash sale rule also reaches a spouse's account and any entity you control, so "I bought it back in a different account" doesn't get around it unless that account is a genuinely separate household.

## The practical workaround

The point of harvesting a loss is usually to realize the tax benefit without actually leaving the market - and the wash sale rule only blocks buying back something "substantially identical," not buying something similar. Sell an S&P 500 index fund at a loss and immediately buy a different total-market or large-cap fund from another provider, and you've stayed invested in roughly the same thing the entire time while the loss still counts, because the two funds aren't the same security. This - automatically pairing a sale with a similar-but-not-identical replacement - is exactly what the tax-loss harvesting feature in a robo-advisor is doing behind the scenes.

One more scope note: the wash sale rule currently does not apply to cryptocurrency, which the IRS treats as property rather than a security - though that's a narrower, more-litigated corner of tax law than the rest of this, worth double-checking against current guidance if it matters to you specifically.

## Where this doesn't apply

Harvesting a loss only means something in a taxable brokerage account. Inside a 401(k) or IRA, nothing you sell triggers a capital gains tax in the first place, so there's no loss to harvest and no benefit to chase. And as the capital gains post already put it: this only makes sense as a side effect of a sale you'd make anyway, not a reason to invent one - selling a fund you still believe in purely to generate a tax loss, then immediately trying to replicate your old exposure, is a lot of mechanism for a benefit that caps at $3,000 a year against ordinary income.

## The takeaway

Tax-loss harvesting is a real, legal way to turn a bad year in part of your portfolio into a smaller tax bill - losses offset gains without limit, then up to $3,000 a year against ordinary income, with the rest carried forward indefinitely. The wash sale rule is the one mechanic that can quietly erase that benefit: wait outside the 61-day window, or replace the position with something similar instead of identical, and the loss does what it's supposed to do.
