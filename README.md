# Small Business Skills: 17 agent skills for running a small business: product pricing, cash flow, bookkeeping, unpaid invoices, suppliers and stock

**Small Business Skills is a free, open-source collection of 17 agent skills for small business owners and freelancers: product pricing, hourly rates, break-even, a 13-week cash flow forecast, overdue invoices, bookkeeping, supplier quotes and negotiation, inventory reorder points, hiring costs, owner pay and a weekly KPI scorecard. Each skill is a SKILL.md file that teaches an agent the questions to ask, the formulas, the traps and the checks for one business task, with worked examples. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/small-business-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/small-business-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/small-business-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills are for education and planning. They are not financial, tax or legal advice. Tax rates, payroll rules, filing dates and consumer and employment law differ by country and change over time; check official sources and confirm important decisions with a qualified accountant or adviser.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/small-business-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/small-business-skills --skill product-pricing-calculator
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/small-business-skills
/plugin install small-business-skills@small-business-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 17 skills

| Skill | What it does |
| --- | --- |
| [bookkeeping-routine](skills/bookkeeping-routine/SKILL.md) | Sets up a simple daily, weekly and monthly bookkeeping routine for a small business: a separate bank account, receipt capture, a short chart of accounts, bank reconciliation, a month-end close checklist and which records to keep, so the books are ready for decisions and the accountant. |
| [break-even-calculator](skills/break-even-calculator/SKILL.md) | Works out the sales a small business needs each month to cover all its costs, using fixed costs and contribution margin, then shows break-even per day, the margin of safety and the sales needed for a target profit or a new cost. |
| [cash-flow-forecast](skills/cash-flow-forecast/SKILL.md) | Builds a rolling 13-week cash flow forecast for a small business from the bank balance, expected customer receipts and planned payments, finds the weeks where cash drops below a safe minimum, and lists the actions to take before it does. |
| [compliance-deadline-calendar](skills/compliance-deadline-calendar/SKILL.md) | Builds a yearly calendar of every filing, tax payment, licence renewal, insurance renewal and inspection a small business must not miss, with each date taken from the official source, a preparation lead time, a named owner and reminders. |
| [cost-cutting-review](skills/cost-cutting-review/SKILL.md) | Reviews every recurring business cost from bank and card statements, sorts each into keep, reduce, renegotiate, replace or cancel, checks contract terms, auto-renewals and notice periods, and protects the spending that brings in sales. |
| [first-hire-cost-check](skills/first-hire-cost-check/SKILL.md) | Works out the full first-year and normal-year cost of a first or next employee beyond the wage, checks whether the business can carry it from profit and cash, and shows how much extra sales or freed owner time the hire must produce to pay for itself. |
| [monthly-profit-review](skills/monthly-profit-review/SKILL.md) | Walks a small business owner through their monthly profit and loss statement in a fixed order (revenue, gross margin, overheads, one-off items) against last month, last year and plan, and turns what moved into a few questions and actions. |
| [operating-procedure-writer](skills/operating-procedure-writer/SKILL.md) | Writes short, testable standard operating procedures (SOPs), checklists and decision tables for the tasks a small business repeats, such as opening and closing, packing orders, invoicing or onboarding a client, so the work gets done the same way without the owner. |
| [overdue-invoice-follow-up](skills/overdue-invoice-follow-up/SKILL.md) | Runs a calm, firm process for getting unpaid invoices paid: a check of the invoice itself, an aged debtors list, a reminder schedule, polite payment reminder emails, phone call notes, disputes and the last-resort options. |
| [owner-pay-planner](skills/owner-pay-planner/SKILL.md) | Works out how much a small business owner can safely pay themselves each month from real profit, after a tax reserve, loan repayments and a cash buffer, and sets up separate accounts so tax money and operating money are not spent by mistake. |
| [price-increase-plan](skills/price-increase-plan/SKILL.md) | Plans a price rise for existing customers: how big, for which products and customers, when, how much customer loss the business can absorb and still earn the same gross profit, plus the price increase letter and a staff script. |
| [product-pricing-calculator](skills/product-pricing-calculator/SKILL.md) | Sets a selling price for a physical product from its full unit cost, a target gross margin and the fees that grow with the price, then checks the price against the market, discounts and other sales channels. |
| [service-rate-calculator](skills/service-rate-calculator/SKILL.md) | Works out an hourly, day or project rate for a freelancer or service business from the pay the owner needs, business overheads, a tax reserve, a profit margin and an honest count of billable hours. |
| [stock-reorder-planner](skills/stock-reorder-planner/SKILL.md) | Sets a reorder point, safety stock and order quantity for each stock item from its sales rate and supplier lead time, ranks items with ABC analysis so attention goes where the money is, and finds slow and dead stock that ties up cash. |
| [supplier-quote-comparison](skills/supplier-quote-comparison/SKILL.md) | Gets comparable quotes from several suppliers with one written request for quote, works out the true landed cost per usable unit including freight, duties, currency and payment terms, and scores suppliers on quality, reliability and risk as well as price. |
| [supplier-terms-negotiation](skills/supplier-terms-negotiation/SKILL.md) | Prepares a small business owner to negotiate price, payment terms, minimum orders or delivery with an existing supplier, using their spend history, real alternatives and things they can offer in return, and works out whether an early payment discount is worth taking. |
| [weekly-numbers-scorecard](skills/weekly-numbers-scorecard/SKILL.md) | Sets up a one-page weekly scorecard of 5 to 10 numbers that show how a small business is really doing, with a written definition, an owner and a target for each, a 13-week trend and a short weekly review meeting. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| I don't know what to charge for my product. | [product-pricing-calculator](skills/product-pricing-calculator/SKILL.md) |
| How much should I charge per hour as a freelancer? | [service-rate-calculator](skills/service-rate-calculator/SKILL.md) |
| I'm making a profit but I'm always short of cash. | [cash-flow-forecast](skills/cash-flow-forecast/SKILL.md) |
| A client is 45 days late paying and I don't want to lose them. | [overdue-invoice-follow-up](skills/overdue-invoice-follow-up/SKILL.md) |
| My costs went up and I need to raise prices without losing everyone. | [price-increase-plan](skills/price-increase-plan/SKILL.md) |
| Which supplier is really cheaper once shipping and duties are in? | [supplier-quote-comparison](skills/supplier-quote-comparison/SKILL.md) |

## Who it is for

For owners of shops, cafes, trades, studios, online stores and one-person service businesses who do their own numbers, and for the people who help them. You get skills that price a product or an hour from real costs, show when cash will run short and what to do first, turn late invoices into a calm follow-up process, compare suppliers on landed cost instead of quote price, set reorder points, and build simple routines for books, procedures and deadlines. The skills explain and calculate; they never move money, send messages or sign anything without your OK.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the product-pricing-calculator skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is the difference between margin and markup?

Markup is profit as a share of cost; margin is profit as a share of the selling price. An item that costs 10 and sells for 15 has a 50% markup but only a 33% margin, so mixing them up leads to prices that are lower than intended.

### How do I calculate my break-even point?

Divide monthly fixed costs by the contribution each sale leaves after its variable costs. Include the owner's own pay in fixed costs, then convert the answer to a daily or weekly figure so it can be checked against real trading.

### Why does my business show a profit but have no cash?

Profit counts sales when they are made, while cash arrives when customers pay. Late payers, stock bought ahead of sales, loan repayments, tax bills and owner drawings all take cash without showing as a loss, which a week-by-week cash flow forecast makes visible.

### How much should I pay myself as a small business owner?

Start from average monthly profit, take off a tax reserve your accountant confirms, loan repayments and a top-up to a cash buffer, and pay yourself a steady amount from what is left. How owner pay is taxed depends on your country and business structure, so confirm the method with an accountant.

### What numbers should a small business track every week?

Five to ten numbers are enough: cash in the bank, money owed to you, sales, gross margin and a few leading numbers such as enquiries, quotes sent or bookings for next week. Write a clear definition for each so it is counted the same way every week.

### How much should I charge per hour as a freelancer?

Add up the yearly pay you need, business overheads, a tax reserve your accountant confirms and a profit margin, then divide by the hours you will really bill, not 52 weeks of 40 hours. Admin, sales calls, travel, holidays and sick days all take hours you cannot bill, so track your time for two weeks before trusting the figure.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/small-business-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
