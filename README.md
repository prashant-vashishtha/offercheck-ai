# OfferCheck AI — Fake Internship & Job Offer Detector

Students lose money to fake internships every day. **OfferCheck AI** lets any student paste an offer message and instantly see the red flags — in simple Hindi-English — before paying a fee or sharing documents.

Built for the **Gemini 4 Sprints (Delhi NCR Edition)** by Prashant Kumar Vashishtha, GL Bajaj Group of Institutions, Mathura.

## Problem
Fake internship offers flood student WhatsApp groups: "Work from home, ₹30,000/month, pay ₹999 registration fee, send Aadhaar on WhatsApp." First-generation students, with nobody at home to verify, pay the fee and share documents that can be misused. The scam works because the message *looks* professional and creates urgency.

## Solution
Paste the message → Gemini analyses money demands, document requests, urgency pressure, sender identity and unrealistic promises → a clear **risk score (0–100)** with plain-language reasons → direct advice: apply, verify first, or stay away.

## This prototype
`index.html` is a working demo: paste any offer (or try the built-in fake/genuine samples) and get an instant risk score, red-flag explanations and senior-style advice. The full version uses the Gemini API for deep contextual analysis and screenshot reading.

## Run it
Open `index.html` in any browser. No build step, no dependencies.

## Roadmap
- Gemini API integration with screenshot/image input
- Company verification against official domains and LinkedIn
- Hindi voice explanation for every verdict
- College-wise scam alert board so one student's report protects everyone
