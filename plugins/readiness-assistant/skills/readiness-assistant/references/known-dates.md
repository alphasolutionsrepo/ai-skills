# Known dates

Last verified: December 3, 2026.

These dates were checked on the day above. Rules change, so if you can browse the web, confirm a date at its source before putting it in a plan, and always tell the person when the dates were last verified. Include only the rows that apply to the business in front of you.

## Applies to almost any business with a public website

| Date | What happens | Source | Confidence |
|---|---|---|---|
| March 15, 2027 | The security certificate on a public website can be valid for at most 100 days (down from 200), so it has to be renewed more often. Businesses that renew by hand should switch to automatic renewal before this date. | CA/Browser Forum rule, as summarized by DigiCert: https://www.digicert.com/blog/tls-certificate-lifetimes-will-officially-reduce-to-47-days | From a certificate company's summary, not the rule text |
| March 15, 2029 | The same limit falls to 47 days. | Same as above | Same as above |

What to tell the person: ask whoever hosts the website whether certificate renewal is automatic. If it is, nothing more is needed.

## Sets the direction for everyone, binding mainly on government

| Date | What happens | Who it binds | Source |
|---|---|---|---|
| After 2030 | Today's most common encryption methods are phased out of US standards. | US federal agencies and organizations required to follow NIST standards; a strong signal for everyone else | NIST IR 8547: https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf |
| After 2035 | Those methods are no longer allowed under US standards. | Same as above | Same as above |
| December 31, 2030 and December 31, 2031 | Critical US government systems must use the new encryption for protecting data in transit (2030) and for digital signatures (2031). | US federal agencies; expected to flow down to their suppliers | Executive Order 14412: https://www.govinfo.gov/content/pkg/FR-2026-06-25/pdf/2026-12909.pdf |
| 2028, 2031, 2035 | UK guidance: have a plan by 2028, move the most important systems by 2031, finish by 2035. | Guidance for UK organizations, not law | UK NCSC: https://www.ncsc.gov.uk/guidance/pqc-migration-timelines |
| End of 2030 and end of 2035 | EU roadmap: high-risk systems by 2030, the rest by 2035 where feasible. | A recommendation to EU member states, not yet law | European Commission: https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography |

What to tell the person: for most businesses these dates are not legal deadlines. They matter because software and service providers are working to them, so changes will arrive in the products the business uses. A business that sells to government, or works in finance, health or critical infrastructure, should ask its regulator or customer what is expected.

## Applies only to suppliers of US national security systems

| Date | What happens | Source |
|---|---|---|
| January 1, 2027 | New purchases for US national security systems must support the new encryption standards. | NSA CNSA 2.0 FAQ: https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF |

Mention this only if the business sells to US defense or intelligence customers.
