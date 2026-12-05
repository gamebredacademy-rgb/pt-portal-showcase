# PT Portal

Public showcase. The product source stays private. Written 6 December 2026, Australia/Brisbane.

## What it does
PT Portal is a coaching platform for personal trainers and nutrition coaches. It takes the data people already have (check-ins, DEXA scans, blood tests, food and activity logs) and turns it into plain English and one to three small daily actions. Coaches get a dashboard of their clients, weekly check-ins with feedback section by section, a macro calculator, and messaging.

The rule that governs it: raise understanding and route to a human. It never adjudicates and never blocks. On results like bloods and DEXA, the only advice it gives is "see a GP" if something looks dangerous. Screening gates only the riskier prescriptions, never the front door.

## Who uses it
- Built for coaches and personal trainers, and their clients. There are no live coaches or clients yet.
- It is meant to run the UFE and HYROX corporate challenges at Gamebred Academy. The goal is to onboard both by 15 February 2027.
- Later: solo users with no coach, and a marketplace for programming (built last).

## Current stage
- **In active build, demo stage.** Not in production, and no live coaches or clients. Confirmed 6 December 2026, 5:51am Australia/Brisbane.
- **Being built now:** coach goal picker, bloods and DEXA route-out to a GP, a check-all test harness, and challenge onboarding for UFE and HYROX. Nothing ships to a live site until each change is signed off.
- **Decided, not built:** coaches set their own prices and collect through their own Stripe. Billing code is not built.

## Stack
Python and FastAPI, SQLite, server-rendered templates with Chart.js, bcrypt with HttpOnly session cookies, an OAuth provider module, a Turnstile bot check, and a DEXA parser. Specs written with Spec Kit. Source lives in a private repo.

## Why Grok
- The hard part of PT Portal is wording: every client-facing health line must trace to a peer-reviewed paper, and the system must say "see a GP" rather than guess. A strong reasoning model that follows narrow rules and cites its sources is the core need.
- I already plan and check the work in Grok Bot, and run heavy builds on my own machines.
