---
name: supplier-quote-comparison
description: Gets comparable quotes from several suppliers with one written request for quote, works out the true landed cost per usable unit including freight, duties, currency and payment terms, and scores suppliers on quality, reliability and risk as well as price. Use when someone asks "which supplier should I use", "how to compare supplier quotes", "request for quote template", "how to calculate landed cost", "is the cheaper supplier really cheaper", or is sourcing a new product or replacing a supplier.
license: MIT
---

# Supplier Quote Comparison and Landed Cost

The lowest unit price on a quote is rarely the lowest cost. Freight, minimum orders, payment terms, rejected batches and late deliveries all land on the owner later. This skill gets quotes that can be compared line for line, converts them to a landed cost per usable unit, and weighs the things price does not show. The agent prepares and compares. The owner chooses and signs.

## Write one request for every supplier

Suppliers quote what they are asked. A vague request gets answers that cannot be compared. Agree the specification with the owner first, then send the same request to each supplier.

```text
Request for quote: [product name]

Specification:  [size, material, grade, finish, colour, tolerance,
                 certifications needed, packaging per unit and per carton]
Quantities:     please quote at [500], [1,000] and [2,500] units
Delivery:       to [town, country]; please state the delivery term you quote on
Needed by:      [date]; please state your lead time from order
Please include: unit price, tooling or setup costs, sample cost and time,
                minimum order quantity, payment terms, price validity,
                warranty or defect policy, and the currency of the quote
Reply by:       [date]
Contact:        [owner name, email, phone]
```

Three to five suppliers is usually enough. Ask before sending the request to anyone.

## Convert every quote to landed cost

```text
unit price
+ setup or tooling cost / units in the first order
+ freight to the owner's door / units in the shipment
+ import duty, customs and broker fees / units (if importing)
+ payment and currency costs (bank transfer fees, exchange margin)
+ allowance for defects the supplier will not replace
= landed cost per usable unit
```

Duty rates depend on the product's tariff code and the countries involved. Tell the owner to check with their customs authority or a customs broker; do not quote rates from memory. Convert foreign currency at a rate the owner can actually get, not the mid-market rate on a news site.

The delivery term matters. A quote "at the factory" leaves all freight and risk to the buyer; a quote "delivered" includes them. Make sure every quote is converted to the same point before comparing.

## Hypothetical example

Supplier A: unit 3.10, no setup, freight 0.15 per unit, local, so no duty. Landed 3.25. Minimum order 500. Lead time 2 weeks. Pays on 30 days.

Supplier B: unit 2.40, tooling 600 on a 2,000-unit first order (0.30), sea freight and broker 0.45 per unit, duty say 0.20 per unit. Landed 3.35. Minimum 2,000. Lead time 10 weeks. 50% deposit with order.

B looks 23% cheaper on the quote and is more expensive landed on the first order. It also ties up cash for months. On later orders without tooling, B lands at 3.05, so the choice depends on volume, cash and how long the product will sell.

## Score what price does not show

Agree weights with the owner before reading the quotes, so the scores are not bent toward a favourite.

```text
Factor                   Weight  Supplier A  Supplier B  Supplier C
Landed cost                 30%        8           7           6
Quality (samples)           25%        8           7           9
Lead time and reliability   20%        9           5           7
Minimum order and cash      15%        9           4           7
Communication               10%        8           6           8
Weighted score                        8.35        6.05        7.30
```

Scores out of 10, hypothetical. Score landed cost at the volume the owner will really order: on the first order A is cheaper than B, so it scores higher. Recheck every weighted score by hand before showing it. Always test samples from the production line, not a hand-made showpiece. Ask for references from current customers of a similar size and call them.

## Risks to check

- Single supplier for a product that makes up most of sales. A second approved source, even at a higher price, protects the business.
- Price validity. Many quotes hold only for a short time or move with raw material prices.
- Who owns the tooling or moulds the owner pays for.
- Defect policy in writing: what counts as a defect, how it is proven, and whether the supplier credits, replaces or refunds.
- Product safety, labelling and import rules for the owner's market. The owner is often responsible as the importer. They should check the official requirements.

## Before committing

Show the owner the landed cost table, the scores and the risks. The agent does not accept quotes, place orders, pay deposits or share the owner's data with suppliers without explicit approval. Recommend that large or long-term orders go on a written purchase agreement.
