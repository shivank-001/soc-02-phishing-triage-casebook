# Case 06: Casino "free gift"

| | |
|---|---|
| Sample | sample-5 |
| Date in header | 8 Jul 2026 |
| Lure | Casino reward bait |
| **Verdict** | **Scam / phishing** |
| Confidence | Medium-high |

## What I saw
- Subject: *Surprise! Check Your Account for a Free Gift*. Display name: Casino Rewards
- Sender domain is a throwaway `onmicrosoft[.]com` tenant (`ghjgamerisons03`)
- Sent through Google's mail API (`gmailapi.google.com`), so it looks like a real Google relay
- SPF: fail. DKIM: pass, but only for the throwaway domain. DMARC: none
- Many tracking links on `woondsplay[.]com`, plus images on `imgprom[.]com`

## Link check
`woondsplay[.]com` scored **9/93**, flagged as phishing and malicious by vendors including Fortinet, Seclookup and Webroot. It is still live.

## Why scam
A reward bait, a throwaway sender, and a link domain that vendors flag.

## Related
Same campaign as cases 07 and 08.

## Actions
Block `woondsplay[.]com` and look for the same sender pattern (`*[.]onmicrosoft[.]com` with random names).
