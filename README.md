# Dealer invoice reconciliation

**Milan Minott · Collision repair operations**

[**Explore the interactive dealer statement**](https://milanminott.github.io/dealer-invoice-reconciliation/)

A shop returns five parts from two different repairs. The dealer posts one credit the following month. How does the person closing the books know the dealer credited every part?

This example shows how to trace each return back to a repair order, check the total against the dealer’s statement and decide which items need a phone call. All records and dollar amounts in the example are fictional.

[Read the three-page case study](./dealer-reconciliation.pdf)

To try the demo offline, download the raw `index.html` file and open it in a browser. It includes the case study and works without a sign-in.

## What changed for the shop

The shop reported that its AI-assisted workflow reduced monthly reconciliation from about three hours to 15 minutes per account across roughly 20 parts accounts. That leaves staff more time to follow up on missing credits and track down invoices while the paperwork is still close at hand. The timing comes from the shop’s experience with its own records.

## Walk through one monthly review

1. Open **Nov credits** and select **C-425**. Five parts returned in October add up to the single $248.70 credit posted in November.
2. Compare **By date** and **By activity**. The dealer’s “Current” figure includes an October 31 invoice for $162.35. Both checks put November activity at $13,135.74. Staff still need to check prior payments to determine the outstanding balance.
3. Open **Review queue**. Each of the four items gives someone in the office a specific follow-up.

| Reference | What the records show | Next step |
| --- | --- | --- |
| D-8220 | The purchase order and job note list different repair orders. | Confirm which job received the part. |
| D-8242 | The statement lists $648.50 for a bumper cover and the invoice lists $612.50. | Ask the dealer to explain the $36 difference. |
| D-8263 | A $184.60 charge has no invoice on file. | Request the invoice and match it to the repair. |
| D-8289 | The shop has a return slip for $96.25. The statement has no corresponding credit. | Follow up and count the credit only when it posts. |

Marking an item reviewed leaves the statement totals unchanged. The reviewer can track a question without treating it as a billing adjustment.

## How the example works

This offline simulation uses 22 fictional entries with the matching records and review flags already supplied. JavaScript calculates the totals in cents. The demo runs locally, accepts no uploads and makes no calls to an AI service or accounting system.

## How AI was used

In the shop, AI helps match dealer statements to invoices, return slips and credits. Staff review discrepancies and follow up with the dealer. ChatGPT helped create the fictional records, interactive demo and case study. The demo uses the supplied records to show how five returns can appear as a single credit.
