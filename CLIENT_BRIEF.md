# Client brief: Sanad Finance Company Limited (fictional)

## The client

Sanad Finance is a Shariah-compliant financing company in Karachi. It finances small
businesses by buying an asset and selling it to the customer on deferred payment (Murabaha),
repaid in monthly instalments. It has 14 live contracts and manages them in spreadsheets.

## What the client asks for

1. A Murabaha contract record: asset cost, agreed profit, selling price, down payment,
   instalments and start date. The price is fixed at signing and cannot change later.
2. An instalment schedule produced by the system, not typed by hand.
3. Deferred profit recognised as income period by period, not at the sale date. The method
   is a setting on each contract: straight-line (SL) or effective profit rate (EPR).
4. Journal entries posted automatically for sale, instalment received and monthly profit.
5. A monthly report: receivables, deferred profit and profit earned for the month.

## What the client does not ask for

- Late-payment charges. Any such amount is handled outside the books as charity, not income.
  This is recorded here as a scope decision, to be checked with the Shariah adviser.
- Rescheduling, early settlement rebates and defaults. These are listed for a later stage.

## Standard

AAOIFI FAS 28 (Murabaha and other deferred payment sales). The wording of the standard is
checked against its source before delivery; no paragraph is quoted from memory.

## Files received

- `data/input/contracts.csv`: 14 contracts, as held in the client's spreadsheet.

## Addendum (Stage 2b)

Two points came up after the first brief. Some customers pay the profit amount in cash on the day and take the goods, with the cost repaid in instalments (MB-013). One contract states a cash price as well as the deferred price (MB-014). The down payment treatment is therefore a setting on each contract, and the cash price is an optional field. Both are policy choices for the Shariah adviser to confirm.
