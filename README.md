# FairFare | Group Trip Ledger

Friends regularly share accommodation, rides and meals, but may not all join every outing. [Metro Credit Union's group-trip guidance](https://advice.metrocu.org/money-management/spending/article/splitting-expenses-on-a-group-trip) recommends tracking each person's payments and deciding whether particular expenses should be equal or handled separately. FairFare gives the group a transparent ledger instead of trying to remember every payment at the end of a trip.

## Features
- Travel journal with a live trip-pass summary and per-traveller paid-vs-allocated-share visualization.
- Add group members with nicknames, log payer/date/description and expense amount.
- Split any expense equally, proportionally with decimal weights (e.g. 2:1), or exclude people with weight 0. Live rounded share previews.
- Calculate total costs, each person's individual paid/share values, net balance and suggested repayment transfers.
- Record completed suggested or custom repayments; remove erroneous entries and recalculate.
- Single-currency ledger (no exchange-rate claims). Changing the currency label does not convert amounts.
- Browser-only saved ledger, fictional sample data and CSV export of shares, balances, settlements and transfer suggestions. Export expense-share rows repeat each expense's total: sum `Allocated share` to avoid double-counting.

## Run
`python3 -m http.server 8000`, then open `http://localhost:8000/`. GitHub Pages serves this static app directly. ES modules need HTTP rather than opening the HTML file from disk. Run `node --test core.test.mjs` (Node 18+) for core tests.

## How rounding and settlement work
Convert entered amounts to integer hundredths of currency (e.g. cents or paisa) and weights to integer thousandths. Allocate shares using exact integer division and the largest remainder method so shares sum precisely to each expense. Ties use the members' existing ordering. Positive balance means a member should receive money; negative means they should repay. The greedy settlement algorithm pairs debts and credits, clearing at least one balance on each transfer. It is deterministic and valid but does not promise the smallest possible number of transfers. Manual repayments adjust net balances; they never initiate a payment.

## Privacy and limits
No external dependencies, accounts, payment processing, bank connectivity, tracking or networking. Supports up to 30 members and amounts up to 10 million per entry (decimal two places). This is a personal single-browser ledger, not synchronized or a multi-currency accounting system. Clearing browser data deletes the local ledger; use CSV export for records. Keep nicknames rather than private details. Samples are fictional. Semantic HTML5, custom CSS and vanilla ES modules.

## Live application

[Open the web app](https://moizwani1.github.io/trip-split-ledger/).

## Interface preview

![Desktop application preview](screenshots/desktop.png)

UI component attribution: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
