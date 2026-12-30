# 9. Flows

How the parts work together, step by step. The concept [use cases](../docs/03-use-cases.md) say *what* happens and why. These flows show *which part does it*, using the calls in the [API contract](openapi.yaml).

All flows are Release 1 unless marked.

## The whole journey

```mermaid
flowchart LR
    ON[Shop joins<br/>F-1] --> CO[Purchase<br/>F-2, F-3]
    CO --> PAY[Payment and booking<br/>F-5]
    PAY --> INV[Invoice<br/>F-6]
    PAY --> DEL[Delivery<br/>F-7]
    DEL --> RET[Return<br/>F-9]
    CO --> ACC[Offer an account<br/>F-4]
    DEL --> END[Return period ends,<br/>details deleted<br/>F-14]
    RET --> END
    MSG[Messages<br/>F-10] -.-> DEL
    SUP[Support<br/>F-11, F-12] -.-> DEL
```

## List of flows

| Flow | Use cases | Requirements |
| --- | --- | --- |
| **Joining** | | |
| [F-1](#f-1-shop-onboarding) Shop onboarding | UC-18, UC-24 | FR-29 |
| **Buying** | | |
| [F-2](#f-2-purchase-without-an-account) Purchase without an account | UC-20, UC-1, UC-19 | FR-1 to FR-5, FR-9 |
| [F-3](#f-3-purchase-with-an-account) Purchase with an account | UC-5 | FR-15 |
| [F-4](#f-4-create-an-account-after-buying) Create an account after buying | UC-5, UC-20 | FR-14 |
| [F-5](#f-5-payment-and-booking) Payment and booking | UC-21, UC-1 | FR-5, FR-8 |
| [F-6](#f-6-invoice-receipt-and-credit-note) Invoice, receipt and credit note | UC-21 | FR-25 |
| **Delivering** | | |
| [F-7](#f-7-delivery) Delivery | UC-1 | FR-6, FR-8 |
| [F-8](#f-8-correct-an-address) Correct an address | UC-1, UC-7 | FR-7 |
| [F-9](#f-9-return-and-refund) Return and refund | UC-22 | FR-11 |
| **Helping** | | |
| [F-10](#f-10-messages-and-replies) Messages and replies | UC-3 | FR-22 to FR-24 |
| [F-11](#f-11-customer-calls-the-shop) Customer calls the shop | UC-4 | FR-26 |
| [F-12](#f-12-customer-contacts-pdp-support) Customer contacts PDP support | UC-27, UC-28 | T-8 |
| **Customer control** | | |
| [F-13](#f-13-withdraw-access-or-close-the-account) Withdraw access or close the account | UC-8, UC-16 | FR-17, FR-18 |
| [F-14](#f-14-automatic-deletion) Automatic deletion | UC-16, UC-20 | FR-35 |
| [F-15](#f-15-recover-an-account) Recover an account | UC-23 | FR-19 |
| [F-16](#f-16-check-a-suspicious-message) Check a suspicious message | UC-27 | FR-20 |
| **When things go wrong** | | |
| [F-17](#f-17-order-during-an-outage) Order during an outage | UC-1 | FR-12 |
| [F-18](#f-18-suspend-a-shop) Suspend a shop | UC-9, UC-18 | FR-31 |
| [F-19](#f-19-respond-to-a-breach) Respond to a breach | UC-9, UC-26 | FR-33 |
| [F-20](#f-20-a-shop-leaves) A shop leaves | UC-25 | FR-32 |
| **Release 2** | | |
| [F-21](#f-21-connected-delivery-with-a-qr-label) Connected delivery with a QR label | UC-1 | FR-13 |

**Too simple to need a diagram:**

- **See, correct or download my details** (FR-16, UC-28): the customer signs in to the PDP website, confirms again with a passkey or code, and the Vault shows their details and access history directly.
- **A shop's own records** (FR-30): the shop calls `GET /access-records`, or opens them in the shop console.
- **Fraud signal** (FR-34): the shop calls `GET /deliveries/{id}/signal` before booking in F-5.

**Names in the diagrams:** *Browser* is the customer's browser. *Form* is the PDP checkout form inside the shop's page. *Core* never holds customers' personal data. *Vault* means the Vault zone, including the parts that talk to providers.

---

# Joining

## F-1: Shop onboarding

**Starts when** a business applies to join.

```mermaid
sequenceDiagram
    actor M as Shop manager
    actor O as PDP onboarding staff
    participant C as Core
    participant S as Shop system
    M->>O: Apply: business details, purpose, return period
    O->>O: Check business is real and who may sign
    alt Cannot be confirmed
        O-->>M: Refused, with reason
    else Confirmed
        O->>M: Contract and compliance declaration
        M-->>O: Signed
        O->>C: Create platform (tier, country, return period)
        C-->>M: Invitation to shop console
        M->>C: Sign in with passkey, add staff
        M->>C: Register web addresses, public key, webhook address
        M->>C: Submit message templates
        O->>C: Approve templates
        S->>C: Run test checklist in test mode
        C-->>O: Checklist passed
        O->>C: Switch on for a small share of orders
        C-->>M: Live
    end
```

**Test checklist:** checkout, outage mode, webhook signature, return, support check.

**Existing customers (UC-24):** in the pilot, only new orders use the PDP platform. The shop's older records stay where they are, and it must not claim that they are protected.

---

# Buying

## F-2: Purchase without an account

**Starts when** the customer goes to checkout. This is the default.

```mermaid
sequenceDiagram
    actor U as Customer
    participant S as Shop server
    participant F as Form in browser
    participant C as Core
    participant V as Vault
    participant K as Courier
    S->>C: POST /checkout-sessions
    C-->>S: Session ID, client secret
    S-->>F: Page with form
    U->>F: Name, address, email or phone
    F->>F: Lock the details
    F->>V: Locked details, client secret
    V->>V: Check address, rate the risk
    opt Medium or high risk
        V->>U: Code by email or SMS
        U->>F: Enter code
        F->>V: Code
    end
    V->>K: Price for postal area
    K-->>V: Options and prices
    V-->>F: Masked address, options, prices
    U->>F: Choose option, confirm delivery
    F->>V: Confirmation
    V->>V: Save copy of address for this delivery
    V->>C: Confirmed, price
    C->>C: Create customer token and delivery
    C->>V: Link token to person
    C-->>S: Webhook checkout.completed (token, delivery ID, price)
    F-->>S: Page moves on to payment (F-5)
```

**If it goes wrong**

| Problem | Result |
| --- | --- |
| Address cannot be found | Customer can correct it, or confirm it is right. The risk rating rises |
| Courier does not serve the area | Customer is told before paying |
| Five wrong codes | Session ends. Customer can start again |
| Customer leaves | Session expires in 60 minutes. Details are deleted within 24 hours |
| PDP platform is down | F-17 |

**Gift (UC-19):** the customer also types the recipient's name, address and contact. The recipient is stored as a separate person, and receives a notice of what is held. Order messages still go to the customer.

## F-3: Purchase with an account

**Starts when** a customer who has an account goes to checkout, at any shop.

```mermaid
sequenceDiagram
    actor U as Customer
    participant F as Form in shop page
    participant W as PDP window
    participant V as Vault
    participant C as Core
    participant S as Shop server
    U->>F: Choose "use my saved details"
    F->>W: Open PDP window
    U->>W: Sign in with passkey
    W->>V: Check passkey
    V-->>W: Saved addresses
    opt First time at this shop
        W-->>U: Show shop name, what it is for
        U->>W: Agree
    end
    U->>W: Choose address
    W->>V: Attach address to this session
    W-->>F: Close window, show "Home, ending 123"
    F->>V: Get delivery options
    V-->>F: Options and prices
    U->>F: Confirm delivery
    F->>V: Confirmation
    V->>C: Confirmed
    C-->>S: Webhook checkout.completed (this shop's own token)
```

- The shop receives the same token each time this customer returns, but a different one from every other shop.
- The shop is not told that the customer has an account, or uses other shops.
- Marketing consent is not part of this flow.

## F-4: Create an account after buying

```mermaid
sequenceDiagram
    actor U as Customer
    participant F as Order confirmation
    participant W as PDP website
    participant V as Vault
    participant C as Core
    F-->>U: Offer: save details for next time
    alt Accepts
        U->>W: Open PDP website
        W->>V: Send code to contact used in the order
        V->>U: Code
        U->>W: Enter code
        U->>W: Create passkey
        W->>V: Create account, move details from the order
        V->>C: Change token from one-time to account
        W-->>U: Suggest adding a second contact
    else Declines
        F-->>U: Show the date the details will be deleted
    end
```

If the contact already belongs to an account, the customer is asked to sign in. This is shown only *after* they have entered the code, so nobody can use it to find out who has an account.

## F-5: Payment and booking

**Starts when** the delivery is confirmed. The shop's payment provider is separate from the PDP platform.

```mermaid
sequenceDiagram
    actor U as Customer
    participant S as Shop server
    participant P as Payment provider
    participant C as Core
    participant V as Vault
    participant K as Courier
    S->>P: Request payment (order reference, amount)
    U->>P: Pay on the provider's own page
    P-->>S: Paid or failed, payment reference
    alt Paid
        S->>C: POST /deliveries/{id}/book
        C->>C: Confirmed by customer? Shop active?
        C->>V: Book (signed decision)
        V->>V: Check decision again, open address
        V->>K: Name, address, phone if required
        K-->>V: Tracking number, collection code
        V->>C: Booked
        C-->>S: Webhook delivery.updated (booked)
    else Failed
        S-->>U: Try again or cancel
        S->>C: POST /deliveries/{id}/cancel (payment_failed)
        Note over V: Details deleted when due
    end
```

| Problem | Result |
| --- | --- |
| Shop books without the customer's confirmation | Refused with `delivery_not_confirmed`, and recorded |
| Courier refuses or is down | Retried for 4 hours *(proposed)*, then the shop is told, and can refund |
| Shop sends the request twice | Same `Idempotency-Key`, so only one booking |

## F-6: Invoice, receipt and credit note

**Starts when** the shop needs to give the customer a sales document. The shop's own system sets the number, lines and tax, because it is the seller.

```mermaid
sequenceDiagram
    actor U as Customer
    participant S as Shop server
    participant C as Core
    participant V as Vault
    participant E as Email provider
    S->>S: Create document with number, lines, tax
    S->>S: Decide if a name is needed
    S->>C: POST /invoices (token, type, lines, show_name, show_address)
    C->>C: Check token and permission, refuse personal data
    C->>V: Complete and send (signed decision)
    V->>V: Add name and address only if asked
    V->>V: Create PDF
    V->>E: Email with PDF
    E-->>U: Invoice
    V->>V: Discard PDF
    V->>C: Sent
    C-->>S: Webhook message.updated (sent)
    S->>S: Keep own copy with placeholders
```

**Is a name needed?** The shop decides, using its country's rules. A first look at these is in the [research notes](../docs/05-research-notes.md#what-do-singapore-and-malaysia-require-q2-q23-q25), and needs confirming by a tax adviser.

```mermaid
flowchart TD
    A[Sale completed] --> B{Did the customer<br/>ask for a named invoice?}
    B -- Yes --> N[Invoice with name,<br/>and address if required]
    B -- No --> D{Does the law need<br/>a name for this sale?}
    D -- Yes --> N
    D -- No --> R[Receipt without a name]
    N --> K{Must the shop itself<br/>keep the named copy?}
    K -- No --> P[Shop keeps the copy<br/>with placeholders]
    K -- Yes --> L[Legal-hold rules apply.<br/>Not in the pilot]
```

| Problem | Result |
| --- | --- |
| Customer gave only a phone number | An SMS says the document can be viewed on the PDP website |
| Customer lost it | The shop sends it again with the same number, while the details are held |
| Refund | Same flow with type `credit_note`, naming the original invoice |
| Buyer is a business that needs its company name or tax number shown | **Not covered in the pilot.** See [gaps](#gaps-found-while-drawing-the-flows) |

---

# Delivering

## F-7: Delivery

**Starts when** the courier is booked. In the pilot the courier prints the label (SD-2).

```mermaid
sequenceDiagram
    actor U as Customer
    actor T as Shop staff
    participant S as Shop server
    participant C as Core
    participant V as Vault
    participant K as Courier
    S-->>T: Pack order, show collection code
    T->>K: Hand over parcel with collection code
    K->>K: Print address label
    K->>V: Status: collected
    V->>C: in_transit
    C-->>S: Webhook delivery.updated
    C->>V: Send "on its way" message
    V->>U: Message with tracking
    K->>U: Deliver
    alt Delivered
        K->>V: Status: delivered
        V->>C: delivered
        C-->>S: Webhook delivery.updated
        C->>C: Start return period
    else Nobody home
        K->>V: Status: attempt failed
        V->>U: Message: next attempt
        K->>U: Try again
    else Cannot be delivered
        K->>S: Parcel sent back
        K->>V: Status: returned
        V->>C: returned
        C-->>S: Webhook delivery.updated
    end
```

- The courier's status updates pass through the Vault zone, because they may contain names or addresses. Only the status goes on to Core.
- The courier's own tracking page may show part of an address. This must be checked when choosing the courier, since the shop also has the tracking number.

## F-8: Correct an address

**Starts when** the customer notices a mistake.

```mermaid
sequenceDiagram
    actor U as Customer
    participant W as PDP website
    participant V as Vault
    participant K as Courier
    participant C as Core
    participant S as Shop server
    U->>W: Open order (order reference and code, or sign in)
    U->>W: Enter correct address
    W->>V: New address
    V->>C: Already collected?
    alt Collected
        W-->>U: Too late. Contact the shop
    else Not collected
        V->>K: Price for new area
        K-->>V: Price
        alt Same price
            V->>K: Update or rebook
            V->>V: Replace address for this delivery
            V->>C: Corrected
            C-->>S: Webhook delivery.address_corrected (no address)
            W-->>U: Done
        else Price differs
            W-->>U: Cancel and order again
        end
    end
```

Changing the saved address in an account does not change orders already placed. The website lists which orders keep the old address.

## F-9: Return and refund

```mermaid
sequenceDiagram
    actor U as Customer
    participant S as Shop server
    participant C as Core
    participant V as Vault
    participant K as Courier
    participant P as Payment provider
    U->>S: Ask to return (order reference)
    S->>S: Within return period and policy?
    S->>C: POST /deliveries/{id}/returns
    C->>V: Ask customer to confirm
    V->>U: Message: open PDP website to confirm
    U->>V: Confirm collection address, or drop-off
    V->>K: Book collection or drop-off
    K-->>V: Collection code
    V-->>U: Show code
    V->>C: Booked
    U->>K: Hand over parcel
    K->>S: Parcel delivered to shop
    K->>V: Status: delivered
    V->>C: delivered
    C-->>S: Webhook delivery.updated
    S->>S: Check goods
    S->>P: Refund using payment reference
    S->>C: POST /invoices (credit_note)
```

The customer's details are kept until the return is finished, even if the return period ends meanwhile. If the customer does not confirm within 7 days, the return expires.

---

# Helping

## F-10: Messages and replies

```mermaid
sequenceDiagram
    actor U as Customer
    participant S as Shop server
    participant C as Core
    participant V as Vault
    participant E as Email or SMS provider
    S->>C: POST /messages (token, template, values)
    C->>C: Template approved? Token active? Personal data?
    alt Refused
        C-->>S: Error with reason
    else Allowed
        C->>V: Send (signed decision)
        V->>V: Fill in name, choose channel
        V->>E: Message from a relay address
        E-->>U: Message
        V->>V: Discard content
        V->>C: Sent
        C-->>S: Webhook message.updated
    end
    opt Customer replies by email
        U->>E: Reply
        E->>V: Reply to relay address
        V->>V: Remove address and obvious contact details
        V-->>S: Webhook message.reply_received
        S->>C: POST /messages/{id}/replies
        C->>V: Send answer
        V->>U: Answer
    end
```

Customer replies go straight from the Vault zone to the shop, so Core never holds what the customer wrote.

## F-11: Customer calls the shop

**Starts when** a customer phones or chats with the shop and gives an order number.

```mermaid
sequenceDiagram
    actor U as Customer
    actor A as Shop agent
    participant C as Core
    participant V as Vault
    participant W as PDP website
    U->>A: "My order is late", order number
    A->>A: Find order in shop system
    A->>C: Check customer (POST /verifications)
    C->>V: Send code to contact for this order
    V->>U: Code. "Never read this to anyone"
    A->>U: Please enter it on the PDP website
    U->>W: Order number and code
    W->>V: Check
    V->>C: Verified or not
    C-->>A: Result
    alt Verified
        A->>U: Help with the order
        opt Delivery problem
            A->>C: GET /deliveries/{id}
            C-->>A: Status and tracking
        end
    else Not verified, or no answer in 10 minutes
        A->>U: General help only
    end
```

| Situation | What the agent does |
| --- | --- |
| Asks only a general question | No check needed |
| No order number | In the pilot, the customer finds it in a message or on the PDP website. Caller ID comes in Release 2 |
| Wants to change the address | Sends them to F-8. The agent never takes an address |
| Has lost the phone and email used | F-15 for account customers. A one-time customer cannot be verified |
| Problem is about their personal data | Passes them to PDP support (F-12) |

## F-12: Customer contacts PDP support

**Starts when** the problem is about personal data, the account or a suspicious message.

```mermaid
sequenceDiagram
    actor U as Customer
    actor A as PDP support agent
    participant X as Support console
    participant V as Vault
    participant L as Audit log
    U->>A: Asks for help
    A->>X: Open request (reason)
    X->>V: Start check
    V->>U: Code
    U->>V: Enters code on PDP website
    alt Verified
        V->>L: Record access opened
        X-->>A: Only what this request needs, for 30 minutes
        A->>U: Help
        A->>X: Close request
        X->>V: End access
        V->>L: Record access closed
        V->>U: Notice: your details were viewed, and why
    else Not verified
        X-->>A: Nothing shown
        A->>U: Recovery steps (F-15)
    end
```

The agent cannot search for people. Without a verified customer, the console shows nothing.

---

# Customer control

## F-13: Withdraw access or close the account

```mermaid
flowchart TD
    A[Customer signs in<br/>and confirms again] --> B{What do they want?}
    B -- Stop one shop --> C[Show open orders and returns]
    C --> D[Suspend that shop's token]
    D --> E[Shop told: token disabled]
    E --> F{Restored within<br/>retention period?}
    F -- Yes --> G[Token works again]
    F -- No --> H[Delete data only that shop needed]
    B -- Close account --> I[Show open orders, and what<br/>a law requires to be kept]
    I --> J{Choice}
    J -- Delete now --> K[Disable all tokens,<br/>delete within 24 hours]
    J -- Keep for a while --> L[Disable all tokens,<br/>show deletion date]
    L --> M{Reopened in time?}
    M -- Yes --> N[Tokens work again for shops<br/>still within their period]
    M -- No --> O[Delete]
    K --> P[Confirm to customer]
    O --> P
```

If an order is still on its way, the customer is warned. The delivery address copy is kept until that delivery ends, and then deleted. Shops are told only that the token is disabled, not why.

## F-14: Automatic deletion

**Starts** every day, and whenever a customer chooses "delete now".

```mermaid
sequenceDiagram
    participant J as Daily job in Vault
    participant C as Core
    participant V as Vault database
    participant Y as Key store
    participant K as Providers
    participant L as Audit log
    J->>C: Which tokens and deliveries are closed?
    C-->>J: List of tokens and deliveries
    J->>V: Which values does nothing else need?
    V-->>J: Values that are due
    J->>J: Leave out anything a law requires
    J->>V: Delete values
    J->>Y: Delete keys of closed deliveries and removed people
    J->>K: Ask providers to delete, where possible
    J->>L: Record what kind of data was deleted, not the values
    J->>J: Check again, and alert if anything is late
```

## F-15: Recover an account

```mermaid
sequenceDiagram
    actor U as Person asking
    actor R as Real owner's contacts
    participant W as PDP website
    participant V as Vault
    U->>W: I cannot sign in
    U->>W: Enter email or phone
    W-->>U: "If there is an account, we sent a code"
    V->>U: Code, only if there is one
    U->>W: Enter code
    V->>R: Notice to every contact and device, with how to stop it
    V->>V: Start waiting period of 48 hours (proposed)
    Note over W,V: Details stay hidden
    alt Owner stops it
        R->>V: Stop, lock account
        V-->>W: Recovery ended
    else Nobody objects
        U->>W: Return after waiting period, new code
        U->>W: Create new passkey
        V->>V: Remove old passkeys
        W-->>U: Account open
    end
```

A customer who controls neither their email nor phone cannot recover a level 1 account. They can create a new one.

## F-16: Check a suspicious message

```mermaid
flowchart TD
    A[Customer receives a message or call] --> B[Opens the PDP website<br/>by typing the address]
    B --> C{Signed in?}
    C -- Yes --> D[See all genuine requests,<br/>with shop and reason]
    C -- No --> E[Enter the reference<br/>from the message]
    D --> F{Is it listed?}
    E --> F
    F -- Yes --> G[Genuine. Continue there]
    F -- No --> H[Report it]
    H --> I{Already gave a code<br/>or details?}
    I -- Yes --> J[Lock account now,<br/>then PDP support F-12]
    I -- No --> K[Thank them.<br/>Nothing more to do]
    H --> L[PDP checks report, warns others,<br/>and suspends a shop if needed F-18]
```

A reference being genuine does not prove that the message is, because a scammer could copy one. The page therefore shows what the real request asked for, so that the customer can compare.

---

# When things go wrong

## F-17: Order during an outage

```mermaid
sequenceDiagram
    actor U as Customer
    participant S as Shop server
    participant F as Form in browser
    participant X as Core and Vault
    F-xX: No answer
    F-->>U: Order now, delivery confirmed later
    U->>F: Details, confirm
    F->>F: Lock details with shop ID and order reference
    F-->>S: Locked package
    S->>S: Store package, take payment at fallback price
    Note over X: Service returns
    S->>X: POST /sealed-orders
    X->>X: Open, check shop, order, time and first use
    alt Valid and address served
        X-->>S: Webhook checkout.completed
        S->>X: Book (F-5)
        S->>S: Delete package
    else Address not served
        X->>U: Please correct your address
        U->>X: Correct, or cancel
    else Altered, reused or older than 72 hours
        X-->>S: Webhook checkout.expired
        S->>U: Refund, and ask to order again
    end
```

Each package can be used once. The shop has no way to contact the customer about an expired package except on its own site, so it must show the order's status there.

## F-18: Suspend a shop

```mermaid
sequenceDiagram
    participant D as Alerts, reports or audit
    actor O as PDP duty lead
    participant C as Core
    participant V as Vault
    actor M as Shop manager
    D->>O: Unusual activity
    O->>O: Are customers being harmed?
    alt Yes
        O->>C: Suspend now (whole shop or one user)
        C->>V: Stop accepting this shop's decisions
        C-->>M: Webhook platform.notice, and a call
    else No
        O->>M: Explain problem, agree a date to fix it
        M-->>O: Fixed, or not
    end
    Note over C,V: Booked parcels still arrive. Customers can still get help
    M->>O: Fix or appeal
    O->>O: A different person reviews
    O->>C: Restore, or end the contract (F-20)
```

## F-19: Respond to a breach

**Example:** a shop finds that its database was copied.

```mermaid
sequenceDiagram
    actor M as Shop
    actor O as PDP incident lead
    participant C as Core
    participant V as Vault
    actor U as Affected customers
    actor G as Regulator
    M->>O: Report possible breach
    Note over O: Clock starts at first suspicion
    O->>C: Suspend affected access, protect records
    M->>O: List of affected tokens
    O->>V: Count people by shop and country
    V-->>O: Numbers only
    O->>M: Numbers and countries
    M->>M: Assess harm, with a lawyer
    O->>O: Assess its own part
    opt Must be notified
        M->>G: Notify within the legal time
        M->>O: Approve message to customers
        O->>V: Send in the shop's name
        V->>U: What happened, what to do
    end
    O->>C: Replace all affected tokens
    C-->>M: File matching old tokens to new
    O->>O: Review what went wrong, record lessons
```

If the breach is at the PDP platform, it notifies the regulator, customers and every affected shop itself.

## F-20: A shop leaves

```mermaid
sequenceDiagram
    actor M as Shop manager
    actor O as PDP staff
    participant C as Core
    participant V as Vault
    actor U as Customer
    M->>O: Notice to leave
    O->>C: Set end date
    Note over C: Service continues during notice
    C->>V: Ask customers
    V->>U: May this shop keep your details?
    alt Agrees
        U->>V: Yes
    else Says no or does not answer
        Note over V: Details are not released
    end
    M->>C: Stop new checkouts
    C->>C: Wait for open orders and returns
    V->>M: Encrypted file of those who agreed, to a named person
    C->>C: Disable all tokens
    Note over V: Deletion follows F-14
```

This is the only flow in Release 1 in which a shop receives customers' personal data, and only for customers who agree.

---

# Release 2

## F-21: Connected delivery with a QR label

**Outline only.** It replaces F-7 once a delivery company is connected.

```mermaid
sequenceDiagram
    participant S as Shop server
    participant C as Core
    participant V as Vault
    participant D as Delivery company
    actor R as Courier
    actor U as Customer
    S->>C: POST /deliveries/{id}/label
    C->>C: Confirmed by customer?
    C-->>S: Label token
    S->>S: Print QR code, no address
    S->>D: Hand over parcel
    R->>D: Scan QR code
    D->>V: POST /lookups (label token, courier, route)
    V->>V: Check Core's decision, limits and time
    V-->>D: Name and address
    D-->>R: Show, do not store
    opt Needs to call
        R->>D: Contact customer
        D->>V: Connect call
        V->>U: Relayed call, numbers hidden
    end
    R->>D: Delivered
    D->>C: Delivery complete
    C->>V: End label token
    C-->>S: Webhook delivery.updated
```

---

# Gaps found while drawing the flows

Drawing each step showed some points that are not settled. The suggestion is used until decided.

| ID | Gap | Suggestion |
| --- | --- | --- |
| G-1 | **Business buyers** may need a company name and tax number on the invoice (F-6). | Leave out of the pilot. Later, treat company details as an optional field in the form |
| G-2 | **Courier tracking pages** may show part of an address to anyone with the tracking number, including the shop (F-7). | Make this a condition when choosing the courier. Otherwise, do not give the shop the number |
| G-3 | **Customers with only a phone** cannot receive a PDF (F-6). | View it on the PDP website, using a code |
| G-4 | **Payment provider** may pass the payer's name or email to the shop (F-5). | Check during onboarding, and switch it off if possible |
| G-5 | **One-time customer who loses their phone and email** cannot be verified or helped with a return (F-11). | Accept in the pilot. The shop can use its own proof, such as the payment reference |
| G-6 | **Payment disputes** need proof of delivery, which contains personal data (R21). | The PDP platform sends the proof directly to the payment provider when asked. Needs its own flow before launch |
| G-7 | **Goods with an age limit**, such as alcohol, need proof of age, which is above level 1. | Exclude from the pilot |
