# PT Portal: architecture (high level)

Two front doors (coach and client) on one web app and one database. A translation layer turns raw results into plain-English actions, always backed by a sources list, and routes dangerous signals to a human.

Current stage: in active build, demo stage. Not in production, and no live coaches or clients (confirmed 6 December 2026, 5:51am Australia/Brisbane).

```mermaid
flowchart LR
    C[Coach portal<br/>dashboard, check-in feedback,<br/>macros, messaging] --> A[PT Portal app<br/>FastAPI]
    K[Client portal<br/>check-ins, progress, messaging] --> A
    A --> D[(Database<br/>SQLite)]
    I[Imports<br/>DEXA scans, blood results,<br/>check-ins] --> A
    A --> T[Translation layer<br/>data to pattern to<br/>plain-English action]
    S[Sources list<br/>peer-reviewed papers] --> T
    T --> X[1 to 3 daily actions]
    T -- danger signal --> G[Route out:<br/>see a GP]
    A --> E[Challenge onboarding<br/>UFE and HYROX]
    A -.planned.-> P[Coach's own Stripe<br/>for coach pricing]
    A -.planned.-> H[Health Sync<br/>free tier]
```

Dotted lines are decided but not built.

## Key design points
- **Raise understanding, route to a human.** The system never says "you're cleared" or "you're blocked".
- **Tier the actions, not the person.** Safe basics are open to everyone from day one.
- **Evidence rule.** Every client-facing claim needs a paper in the sources list, or it is cut.
- **Demo before production.** A full demo is reviewed in a browser before anything goes to production.

Sources: private product vision and planning docs, read 6 December 2026.
