# 3. Use cases

| ID | Use case | Source |
| --- | --- | --- |
| [UC-1](#uc-1-deliver-an-order) | Deliver an order | Brief |
| [UC-2](#uc-2-reveal-personal-data-on-a-portal) | Reveal personal data on a portal | Brief |
| [UC-3](#uc-3-send-a-message-to-a-customer) | Send a message to a customer | Brief |
| [UC-4](#uc-4-identify-a-customer-who-calls-support) | Identify a customer who calls support | Brief |
| [UC-5](#uc-5-provide-personal-data-for-the-first-time) | Provide personal data for the first time | Derived |
| [UC-6](#uc-6-courier-contacts-the-customer) | Courier contacts the customer | Derived |
| [UC-7](#uc-7-customer-changes-their-details) | Customer changes their details | Derived |
| [UC-8](#uc-8-customer-withdraws-access) | Customer withdraws access | Derived |
| [UC-9](#uc-9-a-platforms-tokens-are-stolen) | A platform's tokens are stolen | Derived |

*Brief* means the scenario was in the original description. *Derived* means it was added because the concept seems to need it; confirm whether each belongs in scope.

---

## UC-1: Deliver an order

**Goal:** A parcel reaches the customer without the shop knowing the address, or the delivery platform storing it.

**Before:** The shop holds its local token for the customer. The delivery platform has lookup rights for delivery details.

```mermaid
sequenceDiagram
    participant S as Shop
    participant PDP as PDP platform
    participant D as Delivery platform
    participant C as Courier
    S->>PDP: Request transfer token for Delivery platform
    PDP-->>S: Transfer token
    S->>D: Delivery request (transfer token, parcel details)
    D->>PDP: Exchange transfer token
    PDP-->>D: Delivery platform's local token
    D->>D: Store local token with the delivery job
    C->>D: Open delivery job
    D->>PDP: Look up name and address (local token)
    PDP-->>D: Name and address
    D-->>C: Show details, do not store
    C->>D: Mark as delivered
    D->>S: Delivery status, no personal data
```

**After:** The shop knows the parcel arrived. The delivery platform keeps its job record and local token, but no address.

**Exceptions**
- *Another platform presents the transfer token:* the exchange is refused.
- *The delivery platform looks up the address after completion:* refused, once access has ended **(A7)**.
- *The PDP platform is unavailable:* the address cannot be looked up (see [Q11](04-open-questions.md#operations-and-governance)).

**To resolve:** Delivery normally relies on printed labels, route planning and delivery areas, all of which use the address. See [Q5](04-open-questions.md#delivery).

---

## UC-2: Reveal personal data on a portal

**Goal:** Someone using a portal sees personal data on screen without the portal's backend receiving it.

**Example:** A customer checks the delivery address on their order in the shop's portal.

**Before:** The user is signed in to the portal, and their browser has an identity protected by a secure enclave that the PDP platform recognises.

```mermaid
sequenceDiagram
    participant B as Browser
    participant P as Portal backend
    participant PDP as PDP platform
    B->>P: Open order page
    P->>PDP: Request portal token for this browser
    PDP-->>P: Portal token
    P-->>B: Page with portal token, no personal data
    B->>PDP: Look up (portal token, proof from secure enclave)
    PDP->>PDP: Check token, browser and permitted fields
    PDP-->>B: Requested personal data
    B->>B: Display
```

**After:** The data has been shown in that browser only. The portal backend never held it.

**Exceptions**
- *The token is used in another browser:* refused.
- *The device has no secure enclave:* to be decided (see [Q7](04-open-questions.md#portal-and-browser)).

**To resolve:** The brief refers to the customer's browser. Whether staff can also reveal customer data this way is open (see [Q6](04-open-questions.md#portal-and-browser)).

---

## UC-3: Send a message to a customer

**Goal:** A platform contacts a customer without knowing their email address or phone number.

**Example:** The shop sends an order confirmation.

```mermaid
sequenceDiagram
    participant S as Shop
    participant PDP as PDP platform
    participant C as Customer
    S->>PDP: Send message (shop's local token, content)
    PDP->>PDP: Check shop may send this type of message
    PDP->>PDP: Find contact details, fill in name
    PDP->>C: Deliver message
    PDP-->>S: Status, no contact details
```

**After:** The customer has the message. The shop knows only whether it was sent.

**Exceptions**
- *The customer has opted out of this type of message:* it is not sent **(A8)**.
- *Delivery fails:* the shop is told it failed, without seeing the address.

**To resolve:** A customer's direct reply would reveal their address to the shop unless the PDP platform relays it (see [Q9](04-open-questions.md#communication-and-support)).

---

## UC-4: Identify a customer who calls support

**Goal:** A support agent knows they are speaking to the right customer without asking for, or seeing, personal data.

**Example:** A customer calls the shop about a late order and gives the order number.

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as Support agent
    participant PDP as PDP platform
    C->>A: Calls, gives order number
    A->>A: Find order and shop's local token
    A->>PDP: Verify this customer (local token)
    PDP->>C: Send OTP or identity challenge
    C->>PDP: Respond directly to the PDP platform
    PDP-->>A: Verified or not verified
    A->>C: Continue with the request
```

**After:** The agent has a yes-or-no result. The OTP, challenge answers and contact details stay with the PDP platform. The customer responds directly to the PDP platform, not through the agent **(A9)**.

**Exceptions**
- *Verification fails:* the agent does not discuss the account. Repeated failures are limited and recorded.
- *The customer has no order number:* the agent has no token to start from (see [Q10](04-open-questions.md#communication-and-support)).
- *The customer has lost access to their phone or email:* the PDP platform needs another way to verify them.

---

## UC-5: Provide personal data for the first time

**Derived.** The other use cases assume the data is already in the vault.

**Goal:** A customer supplies their details without the shop receiving them.

**Main flow (A10)**
1. The customer reaches the address step at the shop's checkout.
2. The shop hands this step to the PDP platform.
3. The customer enters their details, or confirms those already held, directly with the PDP platform.
4. The PDP platform shows which platforms will use the data and why, and the customer agrees.
5. The PDP platform gives the shop a local token.
6. The shop completes the order using the token.

**After:** The vault holds the details; the shop holds only a token.

**Exceptions**
- *The customer already uses the PDP platform through another shop:* they verify themselves and reuse their details. The new shop gets its own token and is not told about the other shop.
- *The shop needs a fact that depends on the address, such as delivery cost:* the PDP platform could return only a derived answer, such as a delivery zone (see [Q4](04-open-questions.md#data-and-scope)).

---

## UC-6: Courier contacts the customer

**Derived.** Extends UC-1 and UC-3 to live contact.

**Goal:** A courier at the door reaches the customer without seeing their phone number.

**Main flow**
1. The courier selects "Contact customer" on the delivery job.
2. The delivery platform sends the request to the PDP platform with its local token.
3. The PDP platform connects the call or relays the message, hiding each party's number from the other.
4. The delivery platform records that contact was made, not the number.

**Exception:** *The delivery is already complete:* contact is refused.

---

## UC-7: Customer changes their details

**Derived.** A direct benefit of storing data once.

**Goal:** A customer updates their details in one place and every platform uses the new version.

**Main flow**
1. The customer verifies themselves with the PDP platform and changes their address.
2. Existing tokens stay valid, so connected platforms change nothing.
3. The next lookup returns the new address.

**Exception:** *A delivery is already under way:* it must be decided whether it follows the old or new address (see [Q5](04-open-questions.md#delivery)).

---

## UC-8: Customer withdraws access

**Derived.** Gives the individual control over their data.

**Goal:** A customer stops a platform from using their personal data.

**Main flow**
1. The customer verifies themselves and sees which platforms have access and what each has looked up.
2. The customer withdraws a platform's access.
3. The PDP platform disables that platform's token. Lookups, transfers and messages using it are refused.
4. Other platforms are unaffected.

**Exceptions**
- *An order is still in progress:* the customer is warned that it may fail.
- *The law requires records to be kept, such as invoices:* see [Q2](04-open-questions.md#data-and-scope).

---

## UC-9: A platform's tokens are stolen

**Derived.** Tests the central promise of the design.

**Goal:** A breach at a connected platform exposes no personal data.

**Main flow**
1. An attacker copies the shop's database, including its local tokens.
2. The attacker tries to use the tokens. The PDP platform refuses because the caller is not the shop.
3. The refusals are recorded and raise an alert.
4. The PDP platform disables the affected tokens and issues the shop with replacements.

**After:** Orders were exposed, but no names, addresses or contact details.

**Exception:** *The attacker controls the shop's live systems, not just a copy of its data:* they can do whatever the shop is permitted to do. Limited rights, unusual-activity detection and rapid suspension reduce the damage. A platform with lookup rights, such as the delivery platform, is a more serious target than one without.
