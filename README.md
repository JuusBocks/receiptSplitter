# Receipt Splitter

**Project brief · No runnable app yet**

When one person pays for dinner, an even split can be unfair. The goal is to turn an itemized receipt into a list of shares that the payer can enter in Splitwise.

## A dinner for three

Alex paid for the table. Alex and Casey shared an appetizer, and everyone ordered a different entrée.

| Receipt line | Alex | Blair | Casey | Total |
| --- | ---: | ---: | ---: | ---: |
| Shared appetizer | $4.00 | | $4.00 | $8.00 |
| Noodles | $12.00 | | | $12.00 |
| Curry | | $16.00 | | $16.00 |
| Rice bowl | | | $14.00 | $14.00 |
| Tax and tip | $4.00 | $4.00 | $4.50 | $12.50 |
| **Share** | **$20.00** | **$20.00** | **$22.50** | **$62.50** |

Alex would enter **$62.50 paid by Alex** with those three shares. Blair owes Alex $20.00 and Casey owes Alex $22.50. The payer’s own share is not another debt.

## Proposed first version

1. Upload one receipt and review the item names, quantities and charges before splitting.
2. Assign each line to one or more people. Divide shared lines equally among the selected people.
3. Allocate tax and tip in proportion to each person’s subtotal. Calculate in cents and distribute leftover cents by largest fractional remainder, breaking ties by participant order.
4. Show an editable summary with the payer, total and individual shares. Start with manual entry into Splitwise, not an account connection.

## Acceptance checks

- The example above reconciles exactly. No one pays for an unassigned item.
- A $10.00 item split three ways produces $3.34, $3.33 and $3.33, not $9.99 in total.
- An unassigned line, unreadable price or mismatched total blocks the final summary and identifies what needs review.
- An example receipt uses fictional details and contains no real card numbers, addresses or transaction identifiers.

This repository currently contains the specification only. Receipt recognition, a user interface and Splitwise integration have not been implemented.
