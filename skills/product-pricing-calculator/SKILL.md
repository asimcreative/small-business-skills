---
name: product-pricing-calculator
description: Sets a selling price for a physical product from its full unit cost, a target gross margin and the fees that grow with the price, then checks the price against the market, discounts and other sales channels. Use when someone asks "what should I sell this for", "how do I price my product", "product pricing formula", "margin vs markup", "how to price handmade products", "is my price too low", "how much profit per item", or gives a cost and wants a price.
license: MIT
---

# Product Pricing Calculator with Margin and Markup

Most small sellers underprice because they price from the cost they can see on the supplier invoice and forget everything else that leaves the till with each sale. This skill builds the true cost of one unit, sets a price that hits a target margin after percentage fees, and then tests that price against the market and against the discounts the owner tends to give. The agent calculates and explains. The owner sets the price.

## Build the full unit cost first

Ask for each line. Write "0" only when the owner confirms it really is zero.

- Purchase price per unit from the supplier, at the quantity they actually buy.
- Inbound freight, duties and customs fees, spread over the units in the shipment.
- Packaging, labels, inserts and the shipping box if the seller pays for it.
- Outbound shipping the seller absorbs, if delivery is "free" to the customer.
- Payment processing fee, often a percent plus a fixed amount per transaction. Read it from the provider's fee page.
- Marketplace or platform commission, if sold through one.
- Allowance for returns, breakage, spoilage or theft. Use the owner's own history; if they have none, ask them to estimate and mark it as a guess.

Split the costs into two groups: fixed money per unit (purchase price, freight, packaging) and percentages of the selling price (card fees, commission). The split matters for the formula.

## Margin and markup are different numbers

Gross margin is profit as a share of the selling price. Markup is profit as a share of the cost. Owners mix them up all the time and end up with a lower margin than they meant.

```text
markup  = (price - cost) / cost
margin  = (price - cost) / price
cost 10, price 15  -> markup 50%, margin 33%
cost 10, price 20  -> markup 100%, margin 50%
```

If the owner says "I add 50%", confirm whether they mean markup or margin before going on.

## The pricing formula

```text
fixed_cost_per_unit = purchase + freight + packaging + absorbed shipping + returns allowance
price = fixed_cost_per_unit / (1 - target_margin - percent_fees)
check:  price - fixed_cost_per_unit - price x percent_fees = profit per unit
        profit per unit / price = target_margin
```

The percentage fees go in the denominator because they grow with the price. Adding them to the cost as a fixed number undercounts them.

Sales tax or VAT is not revenue. Ask whether the business must charge it, and whether shelf prices in their country must include it. Calculate the net price first, then add the tax at the rate the user reads from their tax authority. Do not quote a rate from memory.

## Worked example

All numbers are hypothetical. A candle maker buys wax, wick and jar for 4.20 per candle. Freight on the last shipment was 60 for 300 candles, so 0.20 each. Box and label cost 0.60. Returns and breakage run at about 0.30 per candle. Fixed cost per unit = 5.30. Card fees are about 3% and the online shop takes 5%, so percent fees = 8%. Target margin 55%.

Price = 5.30 / (1 - 0.55 - 0.08) = 5.30 / 0.37 = 14.32. Check: fees = 14.32 x 0.08 = 1.15. Profit = 14.32 - 5.30 - 1.15 = 7.87. Margin = 7.87 / 14.32 = 55%. The owner may round to 14.50 or 15.00; recompute the margin at the rounded price and show it.

## Test the price before using it

- **Market range.** Ask for three to five comparable products and their prices, including shipping. A price far above the range needs a reason the customer can see (quality, size, service, story). A price far below it often signals lower quality.
- **Discount pressure.** A discount comes straight out of margin. The sales volume needed to earn the same gross profit after a discount is `margin / (margin - discount)` times the old volume. At a 40% margin, a 20% discount needs twice the units to stand still. This ignores percentage fees, which shrink a little with the lower price, so treat it as a close estimate. Show this to any owner who runs frequent sales.
- **Channel differences.** Wholesale, market stall and online prices often need separate calculations because fees and shipping differ. A wholesale price must leave the retailer their own margin, so ask what margin the retailer expects.
- **Price floor.** The lowest acceptable price is where margin still covers the business's overheads at realistic volume. Point the owner to the break-even skill if they do not know their monthly fixed costs.

## Traps

- Using the cost from a small trial order when real orders will be bigger, or the reverse.
- Forgetting that a currency change moves the purchase price. Recheck the cost when the exchange rate or supplier price list changes.
- Pricing every product at the same markup. Low-cost items often need a higher markup to cover handling that does not shrink with the price.
- Copying a competitor's price without knowing their costs. They may be losing money.

## What to hand back

Give a table per product: fixed cost per unit, percent fees, suggested price, profit per unit, margin, and the market range. List every input that was a guess. Ask the owner before changing any price in a shop, listing or price list, and remind them that existing quotes or contracts may fix the old price for a time.
