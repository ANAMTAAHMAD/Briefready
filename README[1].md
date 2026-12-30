# BriefReady
Turns a messy client request (English, Hinglish or Hindi) into an editable draft brief.
Built by Anamta Ahmad (team TechNova) for HackTheFuture Round 2.

## Try it
Open the site, press a sample button, or paste your own request and press Analyse.

## Features
- Confirmed, Unclear and Missing labels, each with a reason
- Client's words quoted and checked against the original request
- Flags conflicting counts, dates and feature instructions
- Deliverables checklist and prioritised client questions
- Tap a quote to highlight it in the original message
- Brief coverage count and rule-match level on each point
- Reason shown for each question
- Mark client responses (approved, rejected, needs clarification) by hand
- Compare an updated message to spot scope changes (rule-based)
- Client-ready brief layout, progress steps, dark and light mode
- Edit, copy, and print or save as PDF

## How it works
One static file, `index.html` (HTML, CSS, JavaScript). A rule engine splits the request into clauses and matches word patterns. No backend, database, LLM or API. Request text stays in the browser.

## Round 1 plan vs Round 2 build
| Plan | Build |
|---|---|
| React, Vite, Tailwind on Vercel | Plain HTML, CSS, JavaScript; any static host |
| Optional LLM later | Not included |
| 20+ request test with accuracy targets | Developer test: 24/24 after fixes on requests written by the AI assistant; no independent or user test yet. |
| Feedback from 3-5 users | Not collected |

## Known limits
Rules can miss slang, unusual spellings and new phrasing. Implicit conflicts (such as zero budget with a custom system) are not detected. The output is a draft: check it before sending.

## Run or deploy
Open `index.html` in a browser, or host it with GitHub Pages.

AI tools used: Claude, for code and drafting.
