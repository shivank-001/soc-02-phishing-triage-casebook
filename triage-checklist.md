# Phishing Triage Checklist

The routine I used for every email. About 5 minutes each.

## Before you start
- [ ] Work in an isolated VM
- [ ] Open the email as text only. Never double-click an `.eml`
- [ ] Never click a link or open an attachment

## 1. Sender
- [ ] Does the display name match the sending domain?
- [ ] Does `Return-Path` match `From`? A different domain, or `root@` on a server, is a red flag
- [ ] Is there a `Reply-To` pointing somewhere else, such as a free mail account?
- [ ] What does the oldest `Received` line show? Cloud VPS hostnames and unrelated countries are suspicious

## 2. Authentication
- [ ] SPF, DKIM, DMARC results
- [ ] `fail` or `none` is a signal. `temperror` and `permerror` are not proof of anything
- [ ] A full pass only proves the mail came from the claimed account. It does not prove the mail is safe

## 3. Content
- [ ] Does it pressure me? ("expiring today", "account suspended", "money waiting")
- [ ] Does it impersonate a brand?
- [ ] Decode the body if it is base64 and read the real links

## 4. Links and attachments
- [ ] List every link and ignore harmless ones like font hosts
- [ ] Check each suspicious link on VirusTotal without opening it
- [ ] For attachments, note the name and type, hash it, and look up the hash. Do not open it
- [ ] Dangerous types: `.html`, `.zip`, `.iso`, `.exe`, double extensions, unexpected PDFs

## 5. Verdict
- [ ] Phishing, Suspicious, Spam, or Legitimate
- [ ] Confidence: High, Medium, or Low
- [ ] Two lines on why
- [ ] If the evidence is thin, say what is missing

## 6. Actions
- [ ] Block the sender domain and sending IP
- [ ] Block the link domains
- [ ] Search other mailboxes for the same sender, subject or link
- [ ] Delete from mailboxes and note who received it
- [ ] Record the indicators
