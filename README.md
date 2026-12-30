# PDP Protector: Documentation

PDP Protector (the "PDP platform") keeps individuals' personal data in one secure vault. Other systems hold **tokens** instead of the data, and personal data is revealed only when a specific task needs it.

It is meant for any platform that uses personal information, including banks, hospitals and other healthcare providers, membership organisations and e-commerce sites.

**Status:** Draft for review. The concept and use cases are in `docs/`. The software specification, based on them, is in [`spec/`](spec/README.md).

## Concept documents

| Document | Contents |
| --- | --- |
| [1. Overview](docs/01-overview.md) | Problem, core idea, participants, principles, scope |
| [2. Token model](docs/02-token-model.md) | Token types, how a token moves between platforms, lookup rules |
| [3. Use cases](docs/03-use-cases.md) | Step-by-step scenarios, common to all sectors and sector-specific |
| [4. Assumptions and open questions](docs/04-open-questions.md) | Gaps filled in while drafting, and decisions needed |
| [5. Research notes](docs/05-research-notes.md) | Breaches by sector, sign-in methods, acting for someone else, and rules in Singapore and Malaysia |
| [6. Review findings](docs/06-review-findings.md) | Outcome of the CISO, entrepreneur, customer and regulator reviews, and what was done |

## Software specification

Start with the [specification overview](spec/README.md). It lists the releases, and the decisions that need confirming.

## How to review

Anything not in the project brief is marked with an assumption number, such as **(A1)**, or labelled as a derived use case. Assumptions are listed in [document 4](docs/04-open-questions.md), so each can be confirmed or corrected by number.
