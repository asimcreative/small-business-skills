---
name: stock-reorder-planner
description: Sets a reorder point, safety stock and order quantity for each stock item from its sales rate and supplier lead time, ranks items with ABC analysis so attention goes where the money is, and finds slow and dead stock that ties up cash. Use when someone says "I keep running out of stock", "when should I reorder", "reorder point formula", "how to calculate safety stock", "how much stock should I keep", "too much money tied up in inventory", or "how to manage inventory in a small shop".
license: MIT
---

# Inventory Reorder Point and Safety Stock Planner

Stock is cash sitting on a shelf. Too little and sales walk out the door; too much and the bank account empties while boxes gather dust. This skill gives each item a simple rule: reorder when stock falls to this level, and order this much. It also finds the items that are not earning their place.

## Data to collect per item

- Units sold per week, for the last 8 to 13 weeks, so trends and odd weeks show. Use sales data from the till, shop platform or invoices.
- Supplier lead time: days from placing the order to having the goods ready to sell. Ask for the usual time and the longest in the last year.
- Current stock on hand and stock already on order.
- Unit cost, minimum order quantity, case or carton size, and any price breaks.
- Shelf life, if the item expires or goes out of fashion.

If records are poor, start with a stock count. Every rule below depends on knowing what is on the shelf.

## Rank the items first

Do not set rules for 800 items at once. Sort items by yearly sales value (units x cost) and split them:

- **A items:** the small group that makes up most of the value. Review weekly, keep tight rules.
- **B items:** the middle. Review monthly.
- **C items:** the long tail of small sellers. Simple rules, generous safety stock is fine because each unit is cheap, or consider dropping them.

## The reorder point

```text
average daily sales  = units sold in the period / selling days in the period
lead time demand     = average daily sales x usual lead time (days)
safety stock         = (highest daily sales x longest lead time)
                       - (average daily sales x usual lead time)
reorder point        = lead time demand + safety stock
```

Count sales days and lead time days the same way. If the shop trades 6 days a week but the supplier quotes calendar days, convert one to the other first, or the reorder point comes out too low or too high.

When stock on hand plus stock on order falls to the reorder point, place an order. The safety stock formula is a simple rule of thumb that covers a bad week and a late delivery happening together. Businesses with good data can use a statistical method based on the spread of demand; this one is easier to explain and check.

## The order quantity

Start from how many weeks of stock the owner wants each order to cover, then adjust:

- Round up to the carton or case size and the supplier's minimum order.
- Check price breaks: a bigger order may lower the unit cost but ties up more cash and space.
- Cap it by shelf life. Never order more than will sell before it expires or goes out of season.
- Check cash. Large orders should appear in the cash flow forecast before they are placed.

## Worked example

Hypothetical. A hardware shop sells a type of hinge. Over 12 weeks of 6 selling days it sold 432, so 6 a day on average. The best day was 11. The supplier usually delivers in 5 selling days; the longest wait last year was 9 selling days.

Lead time demand = 6 x 5 = 30. Safety stock = (11 x 9) - (6 x 5) = 99 - 30 = 69. Reorder point = 30 + 69 = 99. When stock plus open orders falls to 99, order.

The owner wants each order to cover about 4 weeks: 6 x 24 = 144. Sold in boxes of 50, so order 150. Average stock held is roughly safety stock plus half an order: 69 + 75 = 144 units. If that ties up more cash than the owner likes, the safety stock is the part to question: is the longest lead time likely to repeat?

## Slow and dead stock

Calculate days of stock on hand for each item: current stock / average daily sales. Flag:

- Items with more days of stock than the owner sets as a limit.
- Items with no sales in a set period, such as 90 days.

For each flagged item, choose: bundle it with a fast seller, discount it, return it to the supplier if they allow, sell it through another channel, or write it off with the accountant's guidance. Stopping the reorder is the first step in every case.

## Keep it running

- Update average sales and lead times every month for A items and every quarter for the rest. Seasonal items need a rule per season.
- Count A items often, for example in a rolling weekly count, and fix differences between the count and the records quickly.
- Note stockouts. A day at zero stock means recorded sales understate real demand.

## Before ordering

The agent builds the sheet and lists items at or below their reorder point. It does not place purchase orders, change settings in the stock or shop system, or mark items as discontinued without the owner's explicit OK.

## Output

Give a table per item: rank, average daily sales, lead time, safety stock, reorder point, order quantity and days of stock on hand, plus a separate list of slow and dead stock with a suggested action for each.
