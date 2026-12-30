# 5. Research notes

Background for several of the [open questions](04-open-questions.md). Checked on 30 December 2026. Each section separates what the sources say from what is recommended here.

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

## What do Singapore and Malaysia require? (Q2, Q23, Q25)

This is a first look to guide the design, not legal advice. The last column shows how far each point was checked.

| Topic | Singapore | Malaysia | Checked against |
| --- | --- | --- | --- |
| How long data may be kept | No fixed period found; understood to be only as long as needed for the purpose or by law | No longer than needed; no fixed period ([regulator](https://www.pdp.gov.my/prinsip-perlindungan-data-peribadi/)) | Malaysia: regulator. Singapore: the Act could not be opened, so confirm |
| Telling the regulator about a breach | Within 3 calendar days of deciding it must be reported ([PDPC](https://www.pdpc.gov.sg/Report-Data-Breach/Before-You-Report-A-Data-Breach-3/Info)) | Within 72 hours. The circular says from the breach; the [reporting form](https://www.pdp.gov.my/wp-content/uploads/2025/03/PDPC_DBN_Form_BI_07032025.pdf) says after becoming aware ([circular, in Malay](https://www.pdp.gov.my/wp-content/uploads/2025/02/Pekeliling-DBN.pdf)) | Malaysia: circular. Singapore: search summary |
| What counts as large scale | 500 people or more | More than 1,000 people | As above |
| Telling the people affected | If significant harm is likely | If significant harm is likely, within 7 days of telling the regulator | As above |
| Customer's name on a sales document | Not listed for a simplified invoice (up to S$1,000). A receipt is enough if the customer is not GST-registered ([IRAS](https://www.iras.gov.sg/taxes/goods-services-tax-(gst)/basics-of-gst/invoicing-price-display-and-record-keeping/invoicing-customers)) | Not needed when sales are combined into a monthly e-invoice. Needed for a single sale above RM10,000, or if the customer asks ([vendor guide](https://envoice.my/en/learn/consolidated-e-invoice-b2c-malaysia)) | Singapore: tax authority, by summary. Malaysia: vendor guide only |
| How long GST or tax records are kept | At least 5 years ([IRAS](https://www.iras.gov.sg/taxes/goods-services-tax-(gst)/basics-of-gst/invoicing-price-display-and-record-keeping/keeping-records)) | Not confirmed | Singapore: tax authority, by summary |
| Must data stay in the country? | No such rule found; data sent abroad, including to cloud providers, needs comparable protection ([regulator](https://www.pdpc.gov.sg/assets/34058be5-ae13-4c40-89e6-1c945d19f65c)) | No such rule found; transfers abroad have conditions ([law firm](https://www.mayerbrown.com/en/insights/publications/2025/07/from-legislative-reform-to-practical-guidance-key-amendments-to-malaysias-pdpa-and-the-launch-of-cross-border-transfer-guidelines)) | Secondary sources |

**What this means for the design**

- **Configurable retention fits both countries, but the period still needs a reason.** Neither appears to give a number to copy. Keeping data for a short time so that a customer can return is a purpose that should be written down and shown to the customer.
- **Most online sales do not need the customer's name on the sales document.** This supports UC-21.
- **Tax records are kept for years, but they need not contain personal data.** The shop keeps the version with placeholders.
- **Breach alerts must work to the shortest deadline.** It is unclear whether Malaysia's 72 hours start at the breach or when it is discovered, so plan for the earlier.

**Recommendation:** launch in Singapore first, and design for Malaysia from the start. A receipt is enough for most Singapore consumer sales, while Malaysia adds e-invoicing and a second set of rules. Starting with one country also avoids transfers abroad, but only if hosting, support staff and suppliers are all in that country.

**Suggested starting settings** (to be confirmed by a lawyer)

| Setting | Singapore | Malaysia |
| --- | --- | --- |
| Retention after closing an account, if the customer chooses to keep it | 30 days | 30 days |
| One-time checkout details | Until the return period ends | Until the return period ends |
| Hosting | In Singapore | In Malaysia, or Singapore if transfer conditions are met |

## What else could a shop use instead? (R26)

From the entrepreneur's review. Sources were cited by that reviewer and not checked separately. The last column is judgement.

| Alternative | What it does | What the PDP platform adds |
| --- | --- | --- |
| [Apple private email](https://support.apple.com/en-ng/105078) | Gives each app a different relay email address | Delivery, phone and support as well as email, on any device |
| [Myinfo, Singapore](https://docs.developer.singpass.gov.sg/docs/products/singpass-myinfo/faq) | Gives businesses government-verified data, with consent | The business does not receive the data. Myinfo could also be a source for levels 2 and 3, instead of building identity checks |
| Marketplaces, such as [Lazada](https://www.bigseller.pro/blog/articleDetails/4218/lazada-privacy-update-2026.htm) | Hide buyer details from sellers on their own platform | The same for independent shops |
| Privacy vault providers, such as [Skyflow](https://siliconangle.com/2024/03/28/cloud-data-privacy-solutions-provider-skyflow-raises-30m-enhance-data-privacy-vaults/) | Give large companies a vault to use themselves | Delivery, messages and support without revealing data |
| Collecting less and deleting sooner | Costs little | Protection for data that is still needed |

The vault itself is not unique. The part that is harder to copy is getting deliveries, messages and support done without revealing the data.
