# phishing-email-investigation
Investigation of a phishing email: header analysis, infrastructure lookups and incident report.

A beginner-friendly investigation of a real phishing email (casino-winnings lure) received in my inbox. I analyzed the headers and infrastructure without opening any links, and documented the findings in an incident report.

## Goal
Work out whether the email was phishing, how it was sent, and what a SOC analyst would do next.

## Tools used
Gmail "Show original", VirusTotal, AbuseIPDB, ICANN RDAP lookup, MXToolbox, urlscan.io

## What I did
1. Reviewed the email for red flags (urgency, fake trust signals, forged sender)
2. Analyzed the headers: SPF passed, but DMARC failed because the visible From domain did not match the sending domain
3. Checked both domains and the sending IP for reputation, registration and DNS
4. Tried to analyze the landing page safely with urlscan.io and VirusTotal
5. Wrote an incident report: detection, analysis, containment, recovery, lessons learned

## Key findings
- The From domain (kaga0t[.]us) appears forged: no registration or DNS records
- The mail was relayed through a separate registered domain (listgatewaycommercialbrokerage[.]com) and a rented OVH server
- No lookup flagged anything. Zero detections means "no reputation data", not "safe"
- The landing page could not be scanned with urlscan.io, and the VirusTotal data was about five months old, so the page's behavior is unconfirmed
- Next step: re-run the VirusTotal URL analysis and check the two tracking-pixel IPs

## Indicators (defanged)
| Type | Value |
|---|---|
| From domain | kaga0t[.]us |
| Return-Path domain | listgatewaycommercialbrokerage[.]com |
| Sending IP | 51.81.21.3 (OVH, Virginia) |

## What I learned
- SPF pass does not mean safe: compare it against the visible From domain (DMARC)
- A clean reputation score can just mean "unknown", so record inconclusive results too
- Defang indicators (use [.]) so they can't be clicked by accident
- Never open a suspicious link yourself. Let scanning tools do it

## Full report
See [Phishing_Email_Investigation_Notes.pdf](Phishing_Email_Investigation_Notes.pdf)
