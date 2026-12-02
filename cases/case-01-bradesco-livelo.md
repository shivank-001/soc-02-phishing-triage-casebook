# Case 01: Bank points "expiring today"

| | |
|---|---|
| Sample | sample-1 |
| Date in header | 19 Sep 2023 |
| Lure | Bradesco / Livelo card points |
| **Verdict** | **Phishing** |
| Confidence | High |

## What I saw
- Display name: Banco do Bradesco Livelo. Real sender domain: `atendimento[.]com[.]br`, which has nothing to do with the brand
- `Return-Path` is `root@` on a server named `ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06`, a default cloud VPS hostname. The `Message-Id` uses the same server
- Sending IP: `137.184[.]34[.]4`
- DKIM: none. Microsoft's composite check: fail. SPF and DMARC showed `temperror`, which is a timeout, so I did not count them against the sender
- Subject creates urgency: points expiring today
- The body (base64, decoded in PowerShell) says the images cannot be shown and asks the reader to click a link. The images are not hosted anywhere, so the link is the only way forward
- Link: `hxxps://blog1seguimentmydomaine2bra[.]me/`. A random `.me` domain with no link to the brand

## Link check
VirusTotal showed no detections. The sample is from 2023, so the page is probably offline. I treated the link as unverified, not safe.

## Why phishing
Brand impersonation, a sender that does not match the brand, mail sent from root on a default VPS, no signature, and a click-here bait with an unrelated domain.

## Actions
Block the sender domain, the link domain and the IP. Delete from mailboxes.
