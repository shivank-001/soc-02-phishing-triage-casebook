# Case 04: Tax refund with malicious PDF

| | |
|---|---|
| Sample | sample-4 |
| Date in header | 26 Jul 2023 |
| Lure | Brazilian income-tax refund (IRPF) and Banco do Brasil |
| **Verdict** | **Phishing with malicious attachment** |
| Confidence | High |

## What I saw
- Display name starts with `[BB]` and says a balance has been released. Subject mentions the income-tax refund. Both point at Banco do Brasil
- Actual sender: a Gmail address
- **SPF, DKIM and DMARC all passed**, because the message really was sent from Gmail
- No links in the body
- One attachment: `csWuYjyqO2IR.pdf`, 95.28 KB, a random-looking name

## The attachment
- I decoded it to a `.bin` file so it could not be opened by mistake
- **Windows Defender blocked it** the moment it was written to disk
- I hashed it from memory: `cfc5fbc759dcc599c8329dd94f9364394c7b1e875d6ff515c7337e00fb1f30cf`
- VirusTotal: **18/54**, popular label `trojan.abphisher/atmn`, categories trojan and phishing
- I did not open or run it

## Why phishing
A government and bank lure, a random PDF attachment, and independent confirmation from Defender and 18 vendors.

## Lesson
Authentication passing only means the mail came from the account it claims. A criminal can use a real Gmail account and pass every check.

## Actions
Block the sender address, add the hash to blocklists, and search mailboxes for the same attachment name or hash.
