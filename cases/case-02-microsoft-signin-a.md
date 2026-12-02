# Case 02: Microsoft unusual sign-in activity

| | |
|---|---|
| Sample | sample-2 |
| Date in header | 8 Sep 2023 |
| Lure | Fake Microsoft account alert |
| **Verdict** | **Phishing** |
| Confidence | High |

## What I saw
- Display name: Microsoft account team. Sender domain: `access-accsecurity[.]com`, a lookalike
- `Reply-To` is a free Gmail address, which Microsoft would never use
- `Return-Path` is a different domain again (`thcultarfdes[.]co[.]uk`)
- Sending IP: `89.144[.]44[.]2`
- SPF: none. DKIM: none. DMARC: permerror
- One link, a tracking URL on `thebandalisty[.]com`

## Link check
VirusTotal: **10/93**, flagged as phishing and malicious by vendors including BitDefender, Fortinet, G-Data and Sophos.

## Why phishing
Three different domains in one message (From, Reply-To, Return-Path), a Microsoft impersonation with a lookalike domain, no signature and a flagged link.

## Related
Same campaign as [case 03](case-03-microsoft-signin-b.md).

## Actions
Block `access-accsecurity[.]com` and `thebandalisty[.]com`. Search for the same subject in other mailboxes.
