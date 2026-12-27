# Kikundi Wazi

**Kila mwanachama ana uthibitisho.** A prototype for keeping clear records in community savings groups (VICOBA-style) in Tanzania.

> **Status:** early prototype with sample data. It is not a live service and should not be used to manage real money.

## The problem

Savings groups handle contributions, loans and fines together. When records are hard to check, mistakes are hard to spot and trust suffers. Kikundi Wazi explores how every entry could be made visible and verifiable.

## What the prototype does

- **Meetings (Mkutano):** mark members as paid, late or absent, set the number of shares and record loan repayments
- **Loans (Mikopo):** issue loans up to a multiple of savings, with flat or reducing-balance interest
- **Rules (Kanuni):** change share price, social fund, fines, interest rate and repayment period
- **Closeout (Funga):** compare counted cash with expected cash, then require the chairperson and treasurer to confirm before the meeting locks
- **Receipts:** preview a text-message style receipt for each member

## Run it

Download the repository and open `index.html` in a web browser. There is nothing to install or build.

## Current limitations

- Nothing is saved. Records reset when the page reloads.
- No messages are actually sent.
- There are no accounts or logins, so the two-person confirmation is only simulated.
- The summary cards, member list and activity feed at the top are fixed sample content and do not update.
- The sidebar buttons are not connected yet.
- Reducing-balance interest is shown as an even average instalment.
- The interface mixes Swahili and English.

## Planned next

- [ ] Save records on the device
- [ ] Work offline on low-cost phones
- [ ] Add tests for loan, interest and cash calculations
- [ ] Complete the Swahili wording
- [ ] Connect the summary and sidebar to real records
- [ ] Pilot with a savings group

## Contributing

Feedback is welcome, especially from people who belong to or run a savings group. Please open an issue.

## Licence

MIT. See the `LICENSE` file.
