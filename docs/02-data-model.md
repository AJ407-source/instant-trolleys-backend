# Instant Trolleys — Data Model

**Version:** 0.1 (DRAFT)
**Status:** System Design phase — living document
**Last updated:** 8 June 2026

This document describes *what information the system stores and how it connects*.
It pairs with the requirements spec (`01-requirements-spec.md`).

---

## 1. Entities

An **entity** is a type of thing we need to remember. Each entity becomes a
table in the database. We found these by underlining the nouns in our
requirements, then deciding which nouns were real entities (vs. synonyms or
mere attributes).

| Entity | What it represents | Notes |
|--------|--------------------|-------|
| Customer | A person who needs a repair | |
| Provider | An independent handyman | |
| Booking | A job request linking a customer to a provider | "Job" folded into this — same concept |
| Review | A rating + comment after a job | |
| Payment | Money for a booking | Own entity once real card payments exist |
| Category | A type of service (plumbing, electrical, etc.) | |

Nouns that turned out NOT to be entities:
- **Job** → a synonym for Booking (merged, not duplicated).
- **Location** → an attribute (a field on Provider/Booking), not its own table.

## 2. Relationships

The three relationship shapes we use:

- **1 : N** (one-to-many) — e.g. one customer, many bookings.
- **1 : 1** (one-to-one) — e.g. one booking, one payment.
- **N : N** (many-to-many) — e.g. one provider offers many categories, and one
  category is offered by many providers.

| Relationship | Shape | Plain English |
|--------------|-------|---------------|
| Customer → Booking | 1 : N | One customer makes many bookings; each booking has one customer |
| Provider → Booking | 1 : N | One provider handles many bookings; each booking has one provider |
| Booking → Review | 1 : 1 | A booking gets one review; a review is about one booking |
| Booking → Payment | 1 : 1 | A booking has one payment; a payment is for one booking |
| Provider ↔ Category | N : N | A provider offers many categories; a category has many providers |

## 3. Entity Relationship Diagram (ERD)

GitHub renders this diagram automatically.

```mermaid
erDiagram
  CUSTOMER ||--o{ BOOKING : makes
  PROVIDER ||--o{ BOOKING : handles
  BOOKING ||--|| REVIEW : gets
  BOOKING ||--|| PAYMENT : has
  PROVIDER }o--o{ CATEGORY : offers
  CUSTOMER {
    uuid id PK
    string name
    string email
  }
  PROVIDER {
    uuid id PK
    string name
    string area
  }
  BOOKING {
    uuid id PK
    string description
    datetime requested_time
    string status
  }
  REVIEW {
    uuid id PK
    int rating
    string comment
  }
  PAYMENT {
    uuid id PK
    decimal amount
    string status
  }
  CATEGORY {
    uuid id PK
    string name
  }
```

`PK` = primary key (the unique ID for each row). Attributes shown are a starting
set and will be refined when we build each entity in code.

---

*This document will be revised as the data model evolves.*
