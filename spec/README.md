# PDP Protector: Software Specification

**Status:** Draft 1, for review. Based on the concept documents in [`docs/`](../docs/01-overview.md).

This specification says what to build and how the parts fit together. Release 1, the pilot, is specified in detail. Later releases are outlined so that Release 1 does not block them.

## Documents

| Document | Answers |
| --- | --- |
| [1. Requirements](01-requirements.md) | What must it do, and in which release? |
| [2. Architecture](02-architecture.md) | What are the parts, and which of them may see personal data? |
| [3. Data](03-data.md) | What is stored, where, how is it protected, and when is it deleted? |
| [4. Tokens and access rules](04-tokens-and-access.md) | How do tokens work, and who may do what? |
| [5. APIs](05-apis.md) | How do shops and customers' browsers connect? |
| [Platform API contract](openapi.yaml) | OpenAPI 3.1 definition for shops and delivery companies |
| [6. Security](06-security.md) | What could go wrong, and what stops it? |
| [7. Operations](07-operations.md) | How is it run, monitored, recovered and shut down? |
| [8. Delivery plan](08-delivery-plan.md) | In what order is it built, and how is it accepted? |
| [9. Flows](09-flows.md) | How do the parts work together, step by step? Diagrams for each use case |

## Releases

| Release | Purpose | Main content |
| --- | --- | --- |
| **1. Pilot** | Show that shops can sell and deliver without holding personal data | One-time checkout, optional account, courier booking, order messages, support checks, returns, deletion |
| **2. Network** | Remove the address from the parcel, and connect delivery companies | PDP app with device keys, transfer and label tokens, lookups, call relay, delivery helper |
| **3. Later** | More uses and sectors | Marketing broadcasts, identity levels 2 and 3, membership, then banking |

## Decisions made while writing

These fill gaps the concept left open. Each is a recommendation that has been used throughout, and can be changed. Those marked **Confirm** have the most effect on cost, or change something a customer or shop would notice.

| ID | Decision | Why | |
| --- | --- | --- | --- |
| SD-1 | Release 1 has no mobile app. Customers use a website, and see full saved details only there. Inside a shop's page they see a masked version. | An app is a large cost before demand is proven. A browser cannot reliably prove that its key is in a secure enclave. | **Confirm** |
| SD-2 | The pilot courier should print the label itself, at collection or drop-off. | If the shop prints a normal label, the address reaches the shop's computer and printer. | **Confirm** |
| SD-3 | The system is two main services, Core and Vault, not many small ones. Only the Vault zone can read personal data. | One clear boundary is easier to protect and audit. | |
| SD-4 | Details are encrypted in the customer's browser. If the service is down, the shop can hold the locked package and send it later. | Lets a shop keep taking orders without being able to read anything. | |
| SD-5 | Hosted on AWS in Singapore, with PostgreSQL. Kotlin for services, TypeScript for web. Built so that it can move. | Managed key protection, and regions in both Singapore and Malaysia. | **Confirm** |
| SD-6 | The courier, email and SMS providers receive the personal data they need. | They cannot do the job without it. Customers are told. | |
| SD-7 | The courier receives the customer's real phone number if it requires one. Call relay comes in Release 2. | Relay needs telephone numbers and call handling for each country. | **Confirm** |
| SD-8 | Fraud signals use only the same shop's orders. | Using other shops' orders would reveal where a person shops. | |

## Conventions

- **Must** marks a requirement for acceptance. **Should** marks a strong preference. **May** marks an option.
- `FR` = functional requirement, `NFR` = quality requirement, `T` = threat, `AT` = acceptance test, `SD` = specification decision.
- `UC`, `P`, `A`, `Q` and `R` numbers refer to the concept documents: use cases, principles, assumptions, questions and review findings.
- Numbers marked *proposed* are starting points to be confirmed before the pilot.
