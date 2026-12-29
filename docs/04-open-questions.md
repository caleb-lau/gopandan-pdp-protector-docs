# 4. Assumptions and open questions

## Assumptions

These fill gaps in the project brief. Each needs confirming or correcting.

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
| A11 | Platforms keep their own business records, such as transactions or medical records, linked to a token. The vault holds only personal data. |
| A12 | The PDP platform can run or arrange checks, such as identity verification, and return only the result. |
| A13 | Emergency access exists for situations such as urgent medical care, with every use recorded and reviewed. |

## Open questions

The six marked **Priority** affect the most other decisions.

### Data and scope

- **Q1. Priority: Who is the PDP platform's customer relationship with?** Do individuals have their own account with the PDP platform and know about it, or does it work invisibly behind each connected platform? UC-5, UC-7 and UC-8 assume individuals deal with it directly.
- **Q2. Which laws apply?** The countries of operation determine rules on consent, deletion, record keeping and breach notification. Some may require a customer's name to be kept on invoices, which conflicts with P1. Sector-specific rules are covered in Q14.
- **Q3. How is personal data in free text handled?** Gift messages, clinical notes, payment references, support chats and uploaded photos can all contain it.
- **Q4. Can platforms receive derived facts?** Examples are "delivery zone 4" or "over 18". This avoids many lookups, but combined facts can still identify someone.

### Delivery

- **Q5. Priority: How do labels, routing and sorting work without storing the address?** Options include labels with only a scannable code, routing performed by the PDP platform, or a time-limited exception to P5. Also, does an address change apply to a delivery already under way?

### Portal and browser

- **Q6. Priority: Who may reveal data on a portal?** Only customers viewing their own data, or also staff viewing a customer's? Staff access carries much greater risk and would need its own controls.
- **Q7. What happens when a device has no usable secure enclave?** Options are refusing, a weaker fallback, or sending the user to the PDP platform. How is a new browser enrolled and tied to the right person?
- **Q8. Should revealed data be isolated from the portal's page?** If the portal's own code can read what is displayed, it could send it back to its backend, defeating P6. Displaying the data in an area controlled by the PDP platform would prevent this.

### Communication and support

- **Q9. How are message content and replies handled?** Are messages free-form or approved templates? Are replies relayed through the PDP platform?
- **Q10. How is a caller found when they have no reference number?** The agent cannot search by name or phone number because the platform does not hold them. The PDP platform could identify the caller and return that platform's token.

### Operations and governance

- **Q11. Priority: What happens when the PDP platform is unavailable?** Deliveries, messages and support would all stop, and hospitals could not confirm who a patient is. Temporary copies would help, but weaken P5.
- **Q12. How are platforms approved?** Who decides which platforms may join, which fields they may look up and for what purpose, and how is "look up, don't store" enforced?
- **Q13. How do other parties that need personal data fit in?** Payment networks, other banks, insurers, tax and customs often need a name or address. What happens when they are not connected to the PDP platform?

### Sectors and regulation

- **Q14. Priority: What happens when a sector's rules require a platform to hold personal data itself?** Banks and healthcare providers commonly have identity and record-keeping duties. Options are guaranteed long-term lookup rights, the PDP platform keeping records on the platform's behalf, or a defined exception to P1. This needs legal advice for each country.
- **Q15. Is sector-specific sensitive data in scope?** A11 leaves medical records and transactions with each platform. Should the vault also protect any of them, such as allergies, account numbers or insurance numbers?
- **Q16. How do people act for someone else?** Parents, guardians, carers and holders of legal authority may need to provide data, verify identity or give consent for another person.
- **Q17. Priority: Which sector comes first?** The concept suits all of them, but the requirements differ greatly. Membership and e-commerce are simpler starting points; banking and healthcare raise the hardest legal and safety questions.
- **Q18. Can the same person be linked across sectors?** The PDP platform can see that one person uses a particular bank, clinic and club, which is sensitive in itself. Should it be designed so that even its operators cannot easily see this?
