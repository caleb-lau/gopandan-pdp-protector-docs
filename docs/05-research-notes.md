# 5. Research notes

Background for three of the [open questions](04-open-questions.md). Checked on 30 December 2026. Each section separates what the sources say from what is recommended here.

## Which sectors are most affected by breaches? (Q17)

US figures for the first half of 2026, from the [Identity Theft Resource Center (ITRC) report](https://www.idtheftcenter.org/wp-content/uploads/2026/07/ITRC-H1-2026-Data-Breach-Report.pdf). Selected sectors, ordered by number of incidents:

| Sector | Incidents | Victim notices |
| --- | --- | --- |
| Financial services | 387 | 13.0 million |
| Healthcare | 281 | 11.7 million |
| Professional services | 269 | 0.9 million |
| Manufacturing | 189 | 74.0 million |
| Technology | 99 | 314.4 million |
| Retail | 51 | 13.2 million |
| Hospitality | 43 | 15.5 million |
| All sectors | 1,803 | 471.2 million |

What this shows:

- **By number of incidents,** financial services and healthcare are hit most often.
- **By people affected per incident,** retail and hospitality are far worse. Retail had about one-eighth of the incidents of financial services, but a similar number of victims.
- **Retail is probably understated.** The report's top-10 list describes Under Armour (72.7 million) as "Retail/Consumer", yet the Retail row totals only 13.2 million. It appears to be counted under Manufacturing.
- **Suppliers multiply the damage.** Supply chain attacks began with 38 events, but affected 206 organisations and caused 280.6 million notices. This supports the core idea of not passing personal data between platforms.
- **Membership is not reported as a sector.**

**Singapore and Malaysia:** no official breakdown by sector was found. Unofficial Singapore trackers list many retail and loyalty programme cases, including [Marina Bay Sands' rewards programme (about 665,000 members)](https://foxwood.sg/data-breaches-in-singapore-what-businesses-need-to-know-with-recent-examples/). No Malaysian data was found. US figures should not be assumed to match the region.

**Recommended order**

| Order | Sector | Reason |
| --- | --- | --- |
| 1 | E-commerce and delivery | Many people affected per incident, data shared with suppliers, usually only level 1 needed |
| 2 | Membership and loyalty | Similar data and rules to e-commerce, so little extra work |
| 3 | Banking | Most incidents, but needs levels 2 and 3, and legal clearance |
| 4 (set aside for now) | Healthcare | Second most incidents, but has the strictest safety needs |

Ranked by number of incidents alone, banking and healthcare would come first. They are placed later because they are harder to serve, not because they need it less.

## How should platforms identify a customer? (Q12)

The proposal is that a customer creates an account on a platform through the PDP platform, which gives that platform a unique ID usable only by it.

**What existing services do**

- The sign-in standard, OpenID Connect, defines two kinds of ID. A *public* ID is the same for every platform. A *pairwise* ID differs for each, "so as not to enable Clients to correlate the End-User's activities without permission". It must not be reversible by anyone except the issuer ([OpenID Connect Core, section 8](https://openid.net/specs/openid-connect-core-1_0.html)).
- Google uses only public IDs ([Google's published configuration](https://accounts.google.com/.well-known/openid-configuration)). It also gives the platform the customer's email, name and picture when requested ([Google's documentation](https://developers.google.com/identity/openid-connect/openid-connect)).

**Assessment (adopted):** the proposal is sound. It is the pairwise approach, and matches the local token already in this design. Copy Google's *experience*, but not its *data sharing*:

| | Sign in with Google | PDP platform |
| --- | --- | --- |
| Customer experience | One button, sign in, agree | The same |
| ID given to the platform | Same for every platform | Different for every platform |
| Name and email | Given to the platform if requested | Never given; the platform gets a token |
| Contacting the customer | The platform emails directly | Through the PDP platform |

**One change recommended:** do not make the ID by simply hashing an email or identity number. Anyone could hash a list of known emails and look for matches. Use a random ID that the PDP platform links to the customer. A random ID can also be replaced after a breach (UC-9).

## How do people prove they can act for someone else? (Q16)

**What existing services do**

| Service | Proof | Consent of the person | Limits |
| --- | --- | --- | --- |
| [NHS, child under 16](https://www.nhs.uk/nhs-services/gps/health-services-for-someone-else-family-carer-access/how-to-get-family-carer-access-children-under-16/) | Legal parental responsibility; may ask for ID for both and a birth certificate | Needed from age 11 if the child can understand | Checks with others who share responsibility and for risk of harm. Usually ends at 16, and many surgeries cut off between 11 and 14 |
| [NHS, adult](https://www.nhs.uk/nhs-services/gps/health-services-for-someone-else-family-carer-access/how-to-get-family-carer-access-adults/) | Both may need photo ID; no proof of a family relationship mentioned | Usually requested or agreed by the person | The surgery decides what access is appropriate, and can refuse |
| [Google Family Link](https://support.google.com/families/answer/9499456) (existing child account) | Parent is an adult with their own account in the same country | Child agrees to supervision | Child can tell if the parent changes their password |
| [HealthHub, Singapore](https://support.healthhub.sg/hc/en-us/articles/48671338826265-How-do-I-add-my-loved-ones-as-my-care-recipient-on-HealthHub) (from search summaries; pages could not be opened) | National ID numbers; for lost mental capacity, a Lasting Power of Attorney or court-appointed deputy | Care recipient confirms by email | Not confirmed |

US children's privacy guidance also lists ways to confirm a parent's consent, including a signed form, a card payment, a call with trained staff, or a check of government ID that is then deleted ([FTC](https://www.ftc.gov/business-guidance/resources/complying-coppa-frequently-asked-questions)). These show that an adult consented. They do not all prove that the adult is the parent.

**Recommended practice (adopted, see [UC-17](03-use-cases.md#uc-17-act-for-someone-else))**

1. **Everyone has their own account.** Never share a login. A separate link lets one person act for another.
2. **Verify the representative first,** to level 2.
3. **Use the proof that fits the situation:**

| Situation | How the link is created | Proof |
| --- | --- | --- |
| Young child | Parent or guardian creates the child's account | Birth certificate, guardianship order, or a government record where available |
| Older child | As above, and the child also agrees | As above |
| Adult who can decide | The adult invites their carer | The adult's own approval; no proof of relationship needed |
| Adult who cannot decide | Representative applies | Power of attorney or court order, checked by a person |

4. **Limit it.** Choose what the representative may do, such as arranging deliveries but not seeing health data.
5. **Show it.** Record who acted for whom, and let the person see it and end it.
6. **End it.** Review it at set ages, end it at adulthood, and expire it with the legal document.
7. **Plan for conflict,** such as separated parents, disputes or abuse. Allow a link to be suspended quickly.

A "family unit" can then be a convenient way to view several links, but should not give everyone in it access to each other's data. Age limits and accepted documents differ by country and need legal advice.
