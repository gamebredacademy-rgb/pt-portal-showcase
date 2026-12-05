# PT Portal: cutting the confusion out of health and wellbeing

Public showcase. Written 6 December 2026, Australia/Brisbane. PT Portal is in active build, demo stage. It is not in production. It has no live coaches or clients.

Status words used below:

- **Built**: the code exists and has its own tests. All of it sits on an integration branch (35 pull requests, 34 merged into that branch). The join into the main branch is one open pull request, so it is not on main yet.
- **In progress**: a scaffold or partial build.
- **Planned**: written in the vision or a spec only. There is no code.

## Why I am building this

> "Its whole ethos is to get rid of the confusion about health and wellbeing, empower people to move forward." (Jason, 6 December 2026)

The in-depth why is the "Why we exist" section of the product vision, written from my own words on 16 November 2026:

- Ordinary people are drowning in data. Getting active and eating well are among the most powerful things a person can do for their health, and almost nobody is told how in a way they can act on.
- The villain is not ignorance. It is noise. People chase the latest trend while the truth is dull: small daily disciplines, compounding.
- An earlier north star, from July 2026: take all of a client's health data and turn confusing noise into one to three clear priorities, in plain English.

Everyone already owns the data: watches, blood tests, DEXA scans, food logs. It arrives as numbers, and numbers alone produce analysis paralysis.

I am a coach. I still run my consults myself, start to finish.

## Who it is for, and the problem

It is for solo users, coached clients, the isolated athlete, and the person who is overweight and too scared to walk into a gym. It is also for the coach who delivers the programming. The idea is access, not just remoteness.

The problem is confusion. A client holds a blood panel, a DEXA scan and a week of steps, and cannot tell what matters. A coach spends hours turning the same data into advice by hand.

## The one rule that governs everything

Raise understanding and route to a human. Never adjudicate. Never block.

- The system never says a person is "cleared" or "blocked".
- It does not diagnose. The only advice it gives from test results is "see a GP" when something looks dangerous.
- The basics (steps, protein, fibre, sleep, general activity) need no clearance. Nobody is locked out at sign up.
- Coaches set their own prices and collect through their own Stripe. PT Portal does not sit between a coach and a client.

## The scope in one table

Every row is about the same thing: take the confusion out and give a person the next small step.

| Confusion | What PT Portal does | Status |
|---|---|---|
| "What do these numbers mean?" | The translator turns results into plain English and one small action | Built |
| Blood tests and DEXA scans | Upload, read, compare two scans, show a results history in plain words, route out to a GP when needed | Built |
| "What should I do today?" | Forward pacing: "to still hit your weekly target you need X today" | Built |
| A coach buried in admin | Check-ins, review queue, trends, alerts, weekly digest, roster export | Built |
| "What is my goal?" | A coach picks a structured goal from a list, not free text | Built |
| Getting a group started | Challenge onboarding for UFE and HYROX cohorts | Built |
| Selling coaching | Product catalogue, billing ledger, Stripe Connect | Catalogue and ledger built. Stripe Connect is a scaffold. |
| Data from watches and phones | A free Health Sync app that pushes data in | Planned |
| Getting into the gym | Bluetooth or QR check-in, class timetable | Planned |
| Selling programming | A programming marketplace, built last | Planned |

## The full feature list

| Feature | What it does for the person | Status |
|---|---|---|
| Translator (rule based) | Templates plus the person's own numbers. Protein, steps, fibre, sleep and recovery, each with why the target is set, the benefit and how it serves the goal. It calls no AI model, by design. | Built |
| Forward pacing | Tells a client what they need today to hit the week. It never says "behind" when nothing has been logged. | Built |
| Coach mirror | The same engine tells the coach: "Client X needs to do this." | Built |
| Wording gates | A banned-terms gate and a wording gate keep the output to guidance, not diagnosis | Built |
| Coach goal picker | A structured goal, so nothing is guessed from free text | Built |
| DEXA | Upload, parse, two-scan comparison and plain-English summaries | Built |
| Bloods | Upload, analyse, summarise, progress over time. Lab-printed route-out to a GP. | Built |
| Client results history | Past labs and DEXA in plain English | Built |
| Health screen | A screening step that only gates the riskier prescriptions | Built |
| Longevity score | A rule-based score. It invents no reference ranges when none are stored. | Built |
| Coach portal | Roster, client deep dive (dashboard, check-ins, macros, progress, messages), macro calculator | Built |
| Client portal | Dashboard, a five-section weekly check-in, progress charts, messaging | Built |
| Weekly check-ins and review queue | Per-section feedback side by side | Built |
| Check-in trends and CSV export | For the coach | Built |
| Adherence alerts | A "Needs attention" panel | Built |
| Weekly digest and nudge drafts | Copy-ready messages for the coach | Built |
| Milestones, shared notes, progress summary | Printable | Built |
| Client summary report | Print or PDF ready | Built |
| Programming | Class and personal tracks, weekly grids, month view, templates, benchmarks, leaderboard, daily logging | Built |
| Community | Groups, threads, comments, reactions, cadence | Built |
| Challenge onboarding | Bulk enrol, goal screening, cohort status and weekly progress, for UFE and HYROX | Built |
| Coach invites and sign up | Invite links, self-service sign up, Google and Apple sign in, an email fallback behind a bot check | Built |
| Coach products and billing | Custom pricing catalogue, billing ledger, CSV export | Built |
| Roster export and welcome checklist | Formula-safe CSV | Built |
| Demo mode | A guided walkthrough and one-command demo data | Built |
| Security work | Ground-up hardening audits, access audit, login lockout, CSRF, rate limits, a release-readiness preflight | Built |
| Tests and CI | The repo's own tracker records 490 passing Python and browser tests on the integration branch. That count has not been re-run. | Built |
| Stripe Connect | Coach accounts and idempotent webhooks, scaffold only | In progress |
| Client PWA | An installable shell that caches static files only. The full client PWA is specified, not built. | In progress |
| Health Sync | A free native app that reads Apple Health and Health Connect, with the user's approval, and pushes into PT Portal | Planned |
| Gym access | Bluetooth reader, QR check-in, sign up by QR at the counter | Planned |
| Class timetable and attendance | Timetable display and a kiosk check-in | Planned |
| Coach lifecycle | A 30-day cancellation timer, and on-hold by picking dates (3 to 8 weeks). Decided, no code found. | Planned |
| Programming marketplace | People publish, sell, buy and run programming. Built last. | Planned |
| Gym tier | Tied to a gym system that has not been started | Planned |
| "Stop, don't coach" rule | For signals like disordered eating: stop giving numbers and point to a professional. Not yet specified. | Planned |

## How it works

1. **A coach invites a client**, or a solo user signs up. Everyone starts with the safe basics at once.
2. **Data comes in.** The client logs daily numbers. Results from bloods and DEXA are uploaded or entered.
3. **The translator reads it.** It turns the pattern into one to three plain-English actions, using the client's own numbers.
4. **The client acts.** "Tap protein" explains why the target is where it is and how it serves their goal. If they fall behind mid-week, it says what today needs.
5. **The coach sees the same thing as an action.** The check-in queue, trends and alerts show who needs attention.
6. **Anything risky routes out.** A flag on a result sends the person to a GP. PT Portal does not diagnose.

## Tech stack and architecture

- **Backend:** Python and FastAPI, with server-rendered pages. Two sides: a coach portal and a client portal.
- **Translator:** a pure Python module. There is no database access, no network call and no AI model inside it. It costs nothing per use.
- **Data:** a relational database, with all client data scoped to the coach and the client.
- **Auth:** Google and Apple sign in, an email fallback behind a bot check, login lockout, CSRF protection.
- **Billing:** coach products and a ledger. Stripe Connect for each coach's own account, as a scaffold.
- **Tests and checks:** pytest, Playwright, a release-readiness preflight, a written list of things the system must never do.
- **Specs:** twelve written specs cover DEXA comparison, the longevity coach, community groups, programming, the client PWA, weekly grids, timetable, attendance, sign up and SugarWOD-style parity.

```mermaid
flowchart TD
    C[Client portal<br/>logs, check-ins, results] --> T[Translator<br/>rules, no AI, no diagnosis]
    D[DEXA and bloods<br/>upload and parse] --> T
    T --> A[One to three plain actions]
    T --> M[Coach mirror<br/>who needs what]
    M --> P[Coach portal<br/>queue, trends, alerts]
    T -- risky result --> G[Route out: see a GP]
    P --> B[Coach products and billing<br/>coach's own Stripe]
```

## What makes it different

- The engine is rules and templates, not a chatbot. It cannot make up advice.
- It tiers the actions, not the person. Nobody is locked out of the basics.
- It always routes to a human when something looks dangerous.
- Coaches keep their own pricing and their own Stripe. There is no per-client bracket fee, no sign-up fee and no cancellation fee.
- The same engine speaks to the client as a plain action and to the coach as a task, so the coach does less by hand.
- It was written to take in data people already own (labs, scans, wearables) instead of asking them to log everything again.

## Roadmap

1. **Now:** review and merge the join into main. One open pull request.
2. **Next:** a written regulatory classification check before any public solo sign up. Open.
3. **Then:** the Health Sync app, the client PWA, gym access and timetable.
4. **After:** the coach cancellation and hold lifecycle.
5. **Last:** the programming marketplace.

Dates are not committed. The target is to onboard the UFE and HYROX challenges by 15 February 2027.

## Where Grok fits

- **Today:** I recently moved my building to Cursor cloud agents. Heavy production jobs still run as headless Grok Build on my always-on OmarchyDesktop machine. The product itself calls no AI model. That is a deliberate rule.
- **The constraint:** I have to balance building against running the gym day to day, because of weekly usage limits. Builder credits would let me build faster without that trade-off.
- **Open question:** whether any model should sit behind the coach-facing summaries later. Not decided.

Profile: https://github.com/gamebredacademy-rgb
