# Murabaha Management on ERPNext

**Showcase.** A working Murabaha contract book for a financing company, built on ERPNext (Frappe v16). Each contract is
sold at a fixed price, paid in instalments, and its profit is recognised month by month under AAOIFI FAS 28
accounting. Every entry is a real, balanced debit and credit in the ERPNext ledger.

The client is fictional: **Sanad Finance Company Limited**, with 14 contracts. The figures below come from the project's
calculation engine and were proved against the ERPNext ledger to the cent.

## What the client gets

| Part | What it gives the client |
|---|---|
| Murabaha Contract document | Cost, profit, price fixed at signing, down payment rule, schedule table |
| Profit recognition | Straight line (SL) or effective profit rate (EPR), per contract, exact to the cent |
| Automatic posting | Sale, down payment, instalment and profit entries, with a daily job; cancelling a contract reverses every entry |
| Monthly report | Receivable, deferred profit, net receivable, profit earned and instalments received, per contract and in total, for any month |
| Home page | Count cards, three charts and shortcuts, including the Chart of Accounts |
| Proof | The ERPNext ledger matched the engine to the cent |

## The journal entries

| Moment | Debit | Credit |
|---|---|---|
| Sale | Murabaha receivable (full price) | Murabaha goods (cost), Deferred Murabaha profit (profit) |
| Down payment | Cash | Murabaha receivable |
| Each month | Deferred Murabaha profit | Murabaha income |
| Each instalment | Cash | Murabaha receivable |

An entry that does not balance cannot be created.

## Down payment rules

Each contract carries one rule, chosen by the company with its Shariah adviser and auditor.

| Rule | Meaning |
|---|---|
| PRO_RATA (default) | The down payment is split between cost and profit in proportion; the profit share is recognised on the sale day |
| COST_FIRST | The down payment covers cost first; profit is recognised on the sale day only for the part above cost |
| PROFIT_FIRST | The down payment covers profit first; all profit is recognised on the sale day |
| Cash price (optional) | If stated, profit up to cash price minus cost is recognised on the sale day and the rest is deferred |

**Worked example** (cost 1,000, profit 300, price 1,300, down payment 300): financed cost / deferred profit / profit on the
sale day is 769.23 / 230.77 / 69.23 under PRO_RATA, 700.00 / 300.00 / 0.00 under COST_FIRST and 1,000.00 / 0.00 / 300.00 under PROFIT_FIRST.

## Headline figures

| | |
|---|---|
| Contracts | 14 (10 on effective profit rate, 4 on straight line) |
| Total cost | PKR 60,200,000.00 |
| Total profit | PKR 18,099,875.00 |
| Total selling price | PKR 78,299,875.00 |
| Down payments received | PKR 15,699,975.00 |
| Monthly schedule rows | 364 (last due date 18 May 2030) |
| Journal entries over the life of the book | 760 |

Ledger on 6 December 2026, after posting everything due to that date:

| Account | Balance (PKR) | Side |
|---|---|---|
| Cash | 32,532,163.82 | Debit |
| Murabaha receivable | 45,767,711.18 | Debit |
| Murabaha goods | 60,200,000.00 | Credit |
| Deferred Murabaha profit | 9,139,888.17 | Credit |
| Murabaha income | 8,959,986.83 | Credit |

After every instalment is posted the receivable and the deferred profit are exactly 0.00, goods have left at cost
(PKR 60,200,000.00) and income equals the agreed profit (PKR 18,099,875.00).

## Screens

**Home page: count cards, charts and shortcuts**

![Home page: count cards, charts and shortcuts](screenshots/01_home_page.png)

**The Murabaha Contract list**

![The Murabaha Contract list](screenshots/02_contract_list.png)

**One contract (MB-014): the full instalment schedule**

![One contract (MB-014): the full instalment schedule](screenshots/03_contract_form.png)

**The sale journal entry: receivable, goods, deferred profit**

![The sale journal entry: receivable, goods, deferred profit](screenshots/04_sale_entry.png)

**The monthly report**

![The monthly report](screenshots/05_monthly_report.png)

## In this repository

| File | What it is |
|---|---|
| `CLIENT_BRIEF.md` | What the client asked for |
| `DEMO_SCRIPT.md` | A ten-minute walk-through of the screens |
| `screenshots/` | The screens of the finished system |

## What is not published

The calculation engine, the ERPNext app and the tests are not published here. The full source and the sealed handover
pack are delivered in a paid engagement.

## Limits

- Late-payment charges, early settlement, rebates, rescheduling and defaults are out of scope.
- The down payment rules, the cash price rule and the due-date convention are policy choices. They need confirmation by a
  Shariah adviser and the company's auditor before real use.
- This is a portfolio build for a fictional client. It has not been audited. The licensed text of FAS 28 was not reproduced.

## Rights

All rights reserved. See `LICENSE`. Enquiries: through my LinkedIn profile, linked on my GitHub profile.
