# Case 05: Dutch solar panel ad

| | |
|---|---|
| Sample | sample-3 |
| Date in header | 3 Nov 2022 |
| Lure | Solar panels for a good price, in Dutch |
| **Verdict** | **Spam** |
| Confidence | Medium |

## What I saw
- Subject: *Zonnepanelen voor een goede prijs* (solar panels for a good price)
- From, Reply-To and Return-Path are three unrelated domains (`serenitepure[.]fr`, `aichakandisha[.]com`, `dturm[.]de`)
- Sending IP: `57.128[.]69[.]202`. SPF: none. DKIM: none. Composite check: fail
- Links: a tracking redirect on `go[.]nltrck[.]com` and two images on imgur
- No brand impersonation, no login form, no attachment found

## Link check
The tracking domain showed 0/96 with a 200 response. The report was a year old, so I did not treat it as proof of anything.

## Why spam, not phishing
It is unsolicited and sent in a sloppy way with mismatched domains, but I found no credential theft or malware. I based this on headers and links, not a full read of the body, so confidence is medium.

## Actions
Block the sending domain and IP as spam.
