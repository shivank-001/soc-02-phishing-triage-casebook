# Case 03: Microsoft unusual sign-in activity (second copy)

| | |
|---|---|
| Sample | sample-15 |
| Date in header | 27 Jul 2023 |
| Lure | Fake Microsoft account alert |
| **Verdict** | **Phishing** |
| Confidence | High |

## What I saw
- Same subject and same lookalike sender domain as case 02: `access-accsecurity[.]com`
- `Reply-To` is a different Gmail address from case 02
- `Return-Path`: `nonkfrgr[.]co[.]uk`. Sending IP: `89.144[.]9[.]87`, the same range as case 02
- SPF: none. DKIM: none. DMARC: permerror
- Link goes to the same domain as case 02, `thebandalisty[.]com`, with a different tracking path

## Link check
Same domain as case 02: 10/93.

## Why phishing
It is the same campaign as case 02. Only the throwaway sending domain, IP and Reply-To changed. That is a normal way for one operator to spread sending across several servers.

## Actions
Same as case 02. Block the sender range as well as the domains.
