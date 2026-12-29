---
name: service-rate-calculator
description: Works out an hourly, day or project rate for a freelancer or service business from the pay the owner needs, business overheads, a tax reserve, a profit margin and an honest count of billable hours. Use when someone asks "how much should I charge per hour", "freelance rate calculator", "what day rate should I charge", "am I charging enough", "how to price a project", "how to quote a fixed price", or says they are busy but never have money.
license: MIT
---

# Freelance Hourly and Day Rate Calculator

A service business sells hours, and only some of the owner's hours can be sold. The usual mistake is to take a salary figure, divide by a full working year, and charge that. This skill starts from what the business must earn in a year and divides by the hours that will really be billed. The agent does the arithmetic and explains it. The owner chooses the rate.

## Questions to ask

- What yearly pay does the owner need to take home, before personal income tax? Let them name it. Do not suggest a figure.
- What are the business overheads for a year: software, insurance, phone, travel, equipment, rent or co-working, accounting, training, marketing, bank fees?
- Will they pay staff or subcontractors whose time is not billed to clients?
- How much should they set aside for income tax and any social contributions? This depends on country and business structure. Ask them to get the share from their accountant or tax authority; do not assume a rate.
- What profit should the business keep on top of pay, for slow months and growth? A business with zero profit has no cushion.
- How many weeks a year will they work, after holidays, public holidays and likely sick days?
- Of the hours they work each week, how many are billable? Admin, sales calls, quotes, invoicing, learning and travel are usually not.

If the owner has never tracked time, ask them to log every hour for two normal weeks before trusting the billable figure. A guess here moves the rate more than any other input.

## The calculation

```text
yearly_need     = owner_pay + overheads + unbilled_staff + tax_reserve + profit
billable_hours  = working_weeks x billable_hours_per_week
hourly_floor    = yearly_need / billable_hours
day_rate        = hourly_floor x billable hours in a billed day
```

The result is a floor, not the answer. It is the lowest rate at which the plan works if every billable hour is sold. Real calendars have gaps between clients, so many owners add a buffer for unsold time and test whether the market will bear it.

## Worked example

All numbers are hypothetical. A bookkeeper wants 40,000 a year in pay. Overheads are 6,000. Their accountant says to set aside about 9,000 for tax on that income. They want 5,000 profit. Yearly need = 60,000.

They will work 44 weeks. Of 40 hours a week, a two-week time log showed 24 billable. Billable hours = 44 x 24 = 1,056. Hourly floor = 60,000 / 1,056 = 56.82. If they expect to fill only 80% of those billable hours across the year, the rate becomes 56.82 / 0.80 = 71.02.

Show the sensitivity: at 20 billable hours a week the floor rises to 68.18 before any buffer. Owners are often surprised by how much that one input matters.

## Turning an hourly rate into a project price

Clients often prefer a fixed price. To quote one:

1. List the tasks and estimate the hours for each, using past jobs where possible.
2. Add hours for things people forget: kickoff, calls, revisions, handover, invoicing, and chasing feedback.
3. Multiply by the rate.
4. Add a contingency for risk. A job with a vague brief or a new type of client deserves more than a repeat job.
5. Write the scope, the number of revision rounds included, and the rate for extra work into the quote.

After the job, compare estimated hours to actual hours. Feed the gap into the next estimate.

## Checks against the market

Ask for rates the owner has seen for similar work in their area and niche. If the floor is well above the market, the options are: raise billable hours, cut overheads, pick a niche where clients pay more, or package the service so value, not hours, sets the price. If the floor is well below the market, the owner is probably undercharging and can test a higher rate with new clients first.

## Mistakes to point out

- Dividing by 52 weeks of 40 hours. Nobody bills that.
- Leaving out the tax reserve, then finding a tax bill with no money set aside.
- Treating a retainer as fully booked hours when the client uses only part of them, or the reverse, giving unlimited hours for a fixed fee.
- Charging the same rate for rush work, evenings or very small jobs that carry the same admin as large ones. A minimum charge often fixes this.
- Discounting for a "big future client" with no written commitment.

## Output

Give the yearly need broken into its parts, the billable hours, the hourly floor, the rate with the buffer, a day rate, and a one-line sensitivity on billable hours. Mark any input that was a guess. If the owner wants to raise rates for existing clients, point to the price increase skill and ask before drafting or sending anything to clients.
