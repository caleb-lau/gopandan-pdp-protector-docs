# 4. Assumptions and open questions

## Assumptions

These fill gaps in the original brief. Each needs confirming or correcting.

| ID | Assumption |
| --- | --- |
| A1 | Every lookup, allowed or refused, is recorded with who, what, when and why. |
| A2 | Personal data means anything that identifies, locates or contacts an individual. |
| A3 | Tokens are meaningless on their own; no personal data can be derived from them. |
| A4 | Portal tokens are short-lived and not stored. |
| A5 | The sending platform requests the transfer token from the PDP platform, naming the receiver. |
| A6 | Transfer tokens work once and expire quickly. |
| A7 | Lookup rights are tied to a task and end when it does, for example after delivery. |
| A8 | Customers can opt out of non-essential messages, and the PDP platform enforces it. |
| A9 | During support calls, customers respond to the PDP platform directly, not through the agent. |
| A10 | Customers enter personal data directly with the PDP platform, never through a connected platform. |

## Open questions

The four marked **Priority** affect the most other decisions.

### Data and scope

- **Q1. Priority: Who is the PDP platform's customer relationship with?** Do individuals have their own account with the PDP platform and know about it, or does it work invisibly behind each shop? UC-5, UC-7 and UC-8 assume individuals deal with it directly.
- **Q2. Which laws apply?** The countries of operation determine rules on consent, deletion, record keeping and breach notification. Some may require a shop to keep a customer's name on invoices, which conflicts with P1.
- **Q3. How is personal data in free text handled?** Gift messages, delivery notes, support chats and uploaded photos can all contain it.
- **Q4. Can platforms receive derived facts?** Examples are "delivery zone 4" or "over 18". This avoids many lookups, but combined facts can still identify someone.

### Delivery

- **Q5. Priority: How do labels, routing and sorting work without storing the address?** Options include labels with only a scannable code, routing performed by the PDP platform, or a time-limited exception to P5. Also, does an address change apply to a delivery already under way?

### Portal and browser

- **Q6. Priority: Who may reveal data on a portal?** Only customers viewing their own data, or also staff viewing a customer's? Staff access carries much greater risk and would need its own controls.
- **Q7. What happens when a device has no usable secure enclave?** Options are refusing, a weaker fallback, or sending the user to the PDP platform. How is a new browser enrolled and tied to the right person?
- **Q8. Should revealed data be isolated from the portal's page?** If the portal's own code can read what is displayed, it could send it back to its backend, defeating P6. Displaying the data in an area controlled by the PDP platform would prevent this.

### Communication and support

- **Q9. How are message content and replies handled?** Are messages free-form or approved templates? Are replies relayed through the PDP platform?
- **Q10. How is a caller found when they have no order number?** The agent cannot search by name or phone number because the shop does not hold them. The PDP platform could identify the caller and return the shop's token.

### Operations and governance

- **Q11. Priority: What happens when the PDP platform is unavailable?** Deliveries, messages and support would all stop. Temporary copies would help, but weaken P5.
- **Q12. How are platforms approved?** Who decides which platforms may join, which fields they may look up and for what purpose, and how is "look up, don't store" enforced?
- **Q13. How do other parties that need personal data fit in?** Payment, fraud checking, tax and customs often need a name or address. Are they connected platforms like any other?
