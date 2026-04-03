# AS/400 Data Extraction API

A backend API system built on IBM i (AS/400) that extracts enterprise data from DB2 and exposes it to modern web services via IBM MQ and JSON.

---

## What it does

This system bridges a legacy IBM i enterprise platform with external REST consumers. It handles:

- **Data extraction** — querying DB2 using optimized SQL to retrieve business-critical records
- **Message queuing** — routing data through IBM MQ for reliable, async delivery
- **JSON serialization** — transforming IBM i data structures into JSON for web service consumption
- **Performance optimization** — structured RPG Free logic and DB2 indexing to minimize I/O and processing time per message

---

## Tech stack

| Layer | Technology |
| Language | RPG Free, RPGLE, CL, CLLE |
| Database | DB2 for IBM i |
| Messaging | IBM MQ |
| Data format | JSON |
| Platform | IBM i (AS/400) |

---

## Architecture overview

DB2 Database
     │
     ▼
RPG Free extraction layer
(optimized SQL queries, data transformation)
     │
     ▼
IBM MQ message queue
(async, reliable delivery)
     │
     ▼
JSON serialization
     │
     ▼
Web service consumers (REST)

---

## Key technical decision

Early in development, I identified a performance bottleneck in the data retrieval layer. The initial approach queried DB2 inline per request, which worked but didn't scale.

I refactored the extraction logic to use DB2-specific indexing strategies and restructured the RPG Free routines to reduce I/O overhead per message. This improved throughput significantly and made the pipeline stable under higher load — a tradeoff of upfront design time for long-term production reliability.

---

## Deployment process

This project follows a certified pass-to-production process:

1. **Development environment** — all changes built and unit tested
2. **Certification** — full testing in a simulated production environment; results documented and signed off
3. **Pass to production** — operator executes a documented deployment plan (montaje) covering every change being promoted
4. **Production verification** — post-deployment checks confirm everything runs correctly in the live environment

No change reaches production without certification. Every release has a full audit trail.

---

## What I learned

- How to design reliable async pipelines using message queuing on enterprise hardware
- How DB2 query optimization at the RPG level directly impacts system throughput
- How to build and operate systems where downtime and data loss are not acceptable outcomes
