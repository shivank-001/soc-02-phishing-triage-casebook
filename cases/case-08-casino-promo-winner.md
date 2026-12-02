# Case 08: Casino "promo code winner"

| | |
|---|---|
| Sample | sample-12 |
| Date in header | 31 Jul 2026 |
| Lure | Casino promo bait |
| **Verdict** | **Scam / phishing** |
| Confidence | Medium-high |

## What I saw
- Subject: *Final update - Promo code winner : UNJ1 !* Display name: Online Casino Promotions
- Throwaway sender tenant: `iklgasionfas04[.]onmicrosoft[.]com`
- Sent through `gmailapi.google.com`. SPF: fail. DKIM: pass for the throwaway domain. DMARC: none
- Links go to a different domain from cases 06 and 07: `wizardstriker[.]com`. Images load from a SendGrid host

## Link check
`wizardstriker[.]com` scored **4/93**, flagged by vendors including Sophos (malware), Fortinet (phishing) and CRDF.

## Why scam
Same sender pattern as cases 06 and 07, with a second flagged link domain. This tells me the operator uses more than one landing domain.

## Actions
Block `wizardstriker[.]com`. Treat 06, 07 and 08 as one campaign when searching mailboxes.
