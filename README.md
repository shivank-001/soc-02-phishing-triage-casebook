# Phishing Triage Casebook

I took 9 real phishing emails from a public honeypot collection and worked each one the way an L1/L2 analyst would: read the headers, decode the body, check the links and attachments, and write a verdict with a confidence level. Every case has its own note in the `cases` folder.

The goal was a method I can repeat, not just a list of bad emails. The checklist I ended up using is in [triage-checklist.md](triage-checklist.md).

## How I handled the samples safely

- Worked inside my isolated Windows lab VM, never on my main machine
- Never double-clicked an `.eml` file, only opened them as text in Notepad
- Never opened a link from an email. Links were checked by pasting them into VirusTotal
- Did not open or run the one malicious attachment. I hashed it in memory and looked the hash up
- All links and domains in these notes are written defanged (`hxxp`, `[.]`)

## Method

1. Read the headers: From, Return-Path, Reply-To, Authentication-Results and the oldest Received line
2. Decode the body (most were base64) with PowerShell and read the links
3. Run a PowerShell script over all 9 emails to pull out the same fields side by side
4. Look up suspicious links and file hashes on VirusTotal
5. Pick a verdict and a confidence level, and write down why

![Script output](screenshots/01-script-summary.png)

## Results

| Case | Sample | Lure | Verdict | Confidence |
|---|---|---|---|---|
| [01](cases/case-01-bradesco-livelo.md) | sample-1 | Bank points "expiring today" | Phishing | High |
| [02](cases/case-02-microsoft-signin-a.md) | sample-2 | Microsoft unusual sign-in | Phishing | High |
| [03](cases/case-03-microsoft-signin-b.md) | sample-15 | Microsoft unusual sign-in | Phishing | High |
| [04](cases/case-04-irpf-malicious-pdf.md) | sample-4 | Tax refund with PDF | Phishing, malicious attachment | High |
| [05](cases/case-05-dutch-solar-ad.md) | sample-3 | Dutch solar panel ad | Spam | Medium |
| [06](cases/case-06-casino-free-gift.md) | sample-5 | Casino "free gift" | Scam / phishing | Medium-high |
| [07](cases/case-07-casino-money-waiting.md) | sample-7 | Casino "your money is waiting" | Scam / phishing | Medium-high |
| [08](cases/case-08-casino-promo-winner.md) | sample-12 | Casino "promo code winner" | Scam / phishing | Medium-high |
| [09](cases/case-09-okx-extension.md) | sample-10 | Fake OKX wallet extension | Phishing | Medium |

## What I noticed

**The 9 emails are really 4 campaigns.**
- Cases 02 and 03 are the same Microsoft campaign: same sender domain, same link domain, same IP range
- Cases 06, 07 and 08 are one casino campaign: throwaway `onmicrosoft` sender domains, sent through Google's mail API, tracking links on two linked domains
- Case 01 and case 04 are separate Brazilian bank/tax lures
- Grouping them is how you would find more of the same campaign in a real mailbox

**Passing authentication does not make an email safe.** Case 04 passed SPF, DKIM and DMARC because it was sent from a real Gmail account. It still carried a malware PDF that Windows Defender blocked and 18 of 54 VirusTotal vendors flagged.

**`temperror` is not a failure.** Case 01 showed SPF and DMARC `temperror`, which only means the check timed out. I did not count it against the sender. The sender mismatch and the VPS hostname were the real evidence.

**A clean scan is not a clean email.** Several of these samples are years old, so the pages may be offline. Where a link showed nothing, I wrote "unverified", not "safe".

![Malicious attachment on VirusTotal](screenshots/07-case04-attachment-vt.png)
![Defender blocking the attachment](screenshots/08-case04-defender-block.png)

## Reading one case in detail

Case 01 is the one I walked through step by step. The display name says Bradesco and Livelo, but the sender domain is unrelated and the mail came from a root account on a VPS with a default hostname.

![Case 01 header](screenshots/02-case01-header.png)
![Case 01 decoded body](screenshots/03-case01-decoded-body.png)

## Link checks

![thebandalisty on VirusTotal](screenshots/04-vt-thebandalisty.png)
![woondsplay on VirusTotal](screenshots/05-vt-woondsplay.png)
![wizardstriker on VirusTotal](screenshots/06-vt-wizardstriker.png)

## Limitations

- Samples come from a public collection and are old, so some links are probably dead
- I judged mostly from headers, links and attachments. I did not detonate anything
- I used 9 emails, not 10, because one file was not copied into my working folder
- The link scores are from one day of checking and will change

## Files

- `cases/` one note per email
- `triage-checklist.md` the method I would reuse
- `iocs.md` all indicators from the casebook, defanged
- `screenshots/` evidence

## Tools

Windows 10 VM, Notepad, PowerShell, VirusTotal, Windows Defender

## Source

Samples are from the public Phishing Pot collection by rf-peixoto. I did not write or modify them.
