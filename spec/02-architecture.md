# 2. Architecture

## Main idea

The system is split into zones by one question: **can this part read personal data?**

| Zone | Can read personal data? | Contains |
| --- | --- | --- |
| **Shop** | No | The shop's website, servers and plug-in |
| **Customer's browser** | Yes, their own | Checkout form and PDP website |
| **Core** | **No** | Tokens, orders, prices, templates, shops, billing |
| **Vault** | **Yes** | Personal data, and the only code that uses it |
| **Providers** | Only what each needs | Courier, email, SMS |

Everything that needs real details, such as filling in an email or booking a courier, runs inside the Vault zone. Core sends it instructions containing tokens.

```mermaid
flowchart LR
    subgraph Browser[Customer's browser]
        SP[Shop page]
        CF[Checkout form]
        WS[PDP website]
    end
    subgraph Shop[Shop zone]
        SS[Shop server and plug-in]
    end
    subgraph Core[Core zone: no personal data]
        API[Platform API]
        CC[Shop console]
        CDB[(Core database)]
    end
    subgraph Vault[Vault zone: personal data]
        VS[Vault service]
        AD[Provider adapters]
        SC[Support console]
        VDB[(Vault database)]
        KDB[(Key store)]
        KMS[[Key management, HSM]]
    end
    AUD[(Audit log, separate account)]
    PR[Courier, email, SMS]

    SP --- CF
    SS <-->|tokens| API
    CF -->|locked details| VS
    WS <-->|own details| VS
    API <-->|instructions with tokens| VS
    API --- CDB
    CC --- API
    SC --- VS
    VS --- VDB
    VS --- KDB
    VS --- KMS
    VS --> AD --> PR
    API --> AUD
    VS --> AUD
```

## Parts

| Part | Does | Must not |
| --- | --- | --- |
| **Checkout form** | Collects details in a frame served from a PDP address, locks them, and sends them to the Vault | Pass any typed value to the shop's page |
| **PDP website** | Account, saved details, access list, messages, recovery, "is this genuine?" | Load any third-party script |
| **Platform API (Core)** | Authenticates shops, manages orders and tokens, applies access rules, sends webhooks | Receive or store personal data |
| **Shop console** | Settings, templates, support checks, records | Show personal data |
| **Support console** (Vault zone) | Shows one verified customer, for one request | Allow searching or browsing |
| **Vault service** | Stores, reveals, masks and deletes details; checks the access decision again; matches contacts | Accept calls from anything except Core, the form and the website |
| **Provider adapters** | Fill in messages and invoices, book couriers, and pass customer replies straight to the shop without going through Core | Keep content after it is sent |
| **Audit log** | Permanent record of every request, decision and lookup | Contain the personal data itself |

Core and Vault are each one deployable service with internal modules (SD-3). Splitting them further can wait until there is a measured need.

## Release 1 checkout

A summary. [Flows](09-flows.md) shows each part in full, with what happens when something fails.

```mermaid
sequenceDiagram
    participant S as Shop server
    participant B as Customer's browser
    participant C as Core
    participant V as Vault zone
    participant K as Courier
    S->>C: Create checkout session (order reference, parcel, amount)
    C-->>S: Session ID and one-time client secret
    S-->>B: Page with checkout form
    B->>B: Customer types details, form locks them
    B->>V: Send locked details
    V->>K: Ask price for delivery area
    K-->>V: Price
    V->>C: Delivery options and prices
    C-->>B: Show options in form
    B->>V: Customer confirms delivery and address
    V->>C: Delivery confirmed
    C-->>S: Webhook: customer token, delivery ID, price
    B->>S: Customer pays through the shop's payment provider
    S->>C: Book delivery
    C->>V: Book (delivery ID)
    V->>K: Name, address, phone if required
    K-->>V: Tracking number
    V->>C: Booked, tracking number
    C-->>S: Webhook: booked, tracking number
```

If payment fails, the shop does not book. An unbooked delivery expires, and its details are deleted.

## The label in Release 1

The concept says that in the pilot the address is visible on the parcel but not to the shop's systems. A label file sent to the shop would break that. Options, in order of preference:

1. **The courier prints it** at collection or drop-off. The shop gets only a booking number or code. This is a condition when choosing the courier (SD-2).
2. **A PDP print page** opened by a named staff member, once per parcel, and recorded. The address reaches that computer and printer, so the shop must not claim that it never sees addresses.

In both cases, staff handling the parcel may see a printed address. Only the QR label in Release 2 removes this.

## When the service is down

The form is served as static files, separately from Core and Vault, so that it still loads during an outage.

1. The form cannot reach the PDP platform, so it offers "order now, delivery confirmed later".
2. The customer confirms. The form locks the details, the order reference, the shop's ID and the confirmation together, using the Vault's public key.
3. The shop stores the locked package, which it cannot open, and takes payment using an agreed fallback delivery price.
4. When service returns, the shop sends the package. The PDP platform checks that it matches the shop and order, and has not been used before.
5. If the address cannot be served, the customer is contacted and can correct it or have the order cancelled.

Packages are accepted for 72 hours *(proposed)*. After that the shop deletes them, and the customer must order again. If the static files are also unavailable, checkout stops.

## Saved accounts at checkout

Browsers often prevent a frame in one site from recognising a sign-in at another. For customers with an account, the form therefore opens a PDP window at the top level, where the customer signs in and chooses an address. The window then closes and the form shows only the masked choice, such as "Home, ending 123".

## Technology (SD-5)

| Need | Choice | Why |
| --- | --- | --- |
| Services | Kotlin on a current long-term Java release | Strong typing and mature security libraries |
| Web | TypeScript, with few dependencies in the form | Less code that can be attacked |
| Database | PostgreSQL, separate instances for Core and Vault | Well understood and portable |
| Keys | Cloud key management backed by hardware (HSM) | Master keys never leave the hardware |
| Background work | Queue table in PostgreSQL | Enough for the pilot, with one less system to protect |
| Hosting | Containers on AWS, Singapore region, three zones, with separate accounts for Core, Vault and audit | Separation between teams and zones |
| Set-up | Everything defined in code and reviewed | Repeatable, and moves to Malaysia later |

Key management, the queue, email, SMS and the courier each sit behind an internal interface, so that they can be replaced (NFR-10).

## Preparing for later releases

| Later need | What Release 1 does now |
| --- | --- |
| Delivery companies | Deliveries, access rules and the audit log already support platforms of type `courier` |
| QR labels | Delivery confirmation is already separate from booking |
| App with device keys | Customer sign-in supports several credentials for each person |
| Second country | Every person, shop and policy has a country, and each country can have its own Vault |
| Higher identity levels | Verification results are stored as level, date and method |
| More than one cloud | Portable parts only, and tested restores outside the main account |
