# Case 09: Fake OKX wallet extension

| | |
|---|---|
| Sample | sample-10 |
| Date in header | 8 Jul 2026 |
| Lure | OKX Web3 extension, 4.7/5 rating on the Chrome Web Store |
| **Verdict** | **Phishing** |
| Confidence | Medium |

## What I saw
- Display name: OKX Extension. Subject mentions the OKX Web3 extension and a rating on the Chrome Web Store
- Actual sender domain: `handpay[.]com[.]cn`, which has no connection to OKX
- Oldest hop is a `fastvps-server[.]com` host at `5.188[.]28[.]177`
- SPF: none. DKIM: fail (no key found), and the DKIM domain in the header is odd. Composite check passed, which is a reminder that a pass is not proof of trust
- My script found no links in the body

## Why phishing, but only medium
A crypto-wallet brand impersonation sent from an unrelated domain through a VPS host. The lure is clear from the subject and sender. I did not find a link or attachment, so I could not confirm where the victim would be sent. The sending domain may be a compromised or abused mailer, which I cannot confirm.

## Actions
Block the sender domain and IP. If a link turns up in the full body, scan it.
