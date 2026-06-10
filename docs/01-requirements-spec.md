# Instant Trolleys — Requirements Specification

**Version:** 0.1 (DRAFT)
**Status:** Discovery phase — living document, expected to grow
**Last updated:** 8 June 2026

---

## 1. One-line summary

Instant Trolleys is a local services marketplace that connects customers
who need handyman / repair work with nearby service providers who can do it.

## 2. The problem & who we serve

People with a small repair job (a leaking tap, a broken shelf, a faulty
socket) struggle to quickly find a trustworthy local handyman at a fair price.
Existing platforms charge providers high fees or annual memberships.

- **Target customer:** someone in London with a small home repair need.
- **Target provider:** an independent handyman looking for local jobs without
  paying high upfront fees.

## 3. First market

London, UK. (Other markets — rest of UK, US, Nigeria — are explicitly later,
not now.)

## 4. Actors

The system has exactly three roles. Defining them early stops us from letting
the wrong role do the wrong thing.

| Actor | Who they are | What they fundamentally do |
|-------|--------------|----------------------------|
| Customer | Person needing a repair | Find a provider, request a booking, pay, review |
| Provider | Independent handyman | List services, accept bookings, get paid |
| Admin | The platform owner (you) | Approve providers, handle disputes, oversee the platform |

**Note:** There is deliberately NO "Driver" actor. The original Instant Trolleys
had a full delivery layer; removing it eliminates a large share of the
complexity and cost.

## 5. Core user journey (the happy path)

The single most important flow, assuming everything goes right. Error cases
(rejections, cancellations, payment failures, disputes) branch off this spine
and will be specified later.

1. **Customer posts a job** — selects a service category and their location.
2. **Browse providers** — sees nearby providers with ratings and rates.
3. **Request a booking** — picks one provider, gives job details and a time.
4. **Provider accepts** — confirms the job.
5. **Job completed** — the handyman does the work.
6. **Pay and rate** — customer pays and leaves a review.

## 6. Step 1 detail — how a customer posts a job

We use a "search-first" model (the customer browses providers, then describes
the job to the one they choose), NOT a "post-and-broadcast" model. Search-first
is the smaller, simpler build and matches the happy path above.

In step 1 the customer provides only:

- **Service category** — so we show relevant providers (a plumber, not an electrician)
- **Location** — so we only show providers who cover their area

The detailed job description happens later, at step 3 (request a booking).

## 7. Business model

- Free to use at launch for everyone, to build supply and demand.
- A low monthly subscription for providers introduced later (target: a few
  pounds / month).
- No commission-per-job at launch (keep it simple).

## 8. Out of scope (the parking lot)

Things deliberately NOT in the first build. Recording them here means they're
remembered, not forgotten — and not allowed to creep into the MVP.

- Driver / physical delivery layer (removed entirely)
- Post-and-broadcast job model
- Other markets (rest of UK, US, Nigeria)
- Branding review of the name "Instant Trolleys" (revisit before launch)
- Live chat, call masking, in-app messaging
- Advanced error handling (to be specified after the happy path is built)
- AI agent features (e.g. natural-language job triage at step 1, smart
  customer-provider matching, support chatbot) — strong future addition,
  revisit once the MVP works

## 9. Technology direction

To be detailed in the System Design phase. Current intent:

- Backend: Java + Spring Boot (the learning goal)
- Database: relational (PostgreSQL or MySQL — to be decided)
- Frontend: web first

---

*This document will be revised throughout the project. Each major decision we
make gets recorded here so the repo always reflects current thinking.*
