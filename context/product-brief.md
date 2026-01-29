# Product Brief: Insurance Platform API Documentation Prototype

**Author:** John Koht  
**Date:** January 28, 2026  
**Status:** Draft  
**Type:** Prototype / Portfolio piece

---

## Context

### SimplePractice & the Role

**SimplePractice** is a practice management and EHR platform for 250,000+ health & wellness practitioners (therapists, psychiatrists, etc.). They're PE-backed (Vista Equity / EngageSmart) and based in Santa Monica.

I applied for **Senior Product Manager, Insurance Platform** — a technical PM role focused on:
- Integration infrastructure and partner ecosystem (clearinghouses, payers, 3rd parties)
- API standards, documentation, and integration patterns
- Build/buy decisions for the integration layer
- Metrics and KPIs for integration success

SimplePractice currently uses **Eligible** as their primary clearinghouse, plus "additional clearinghouses" in some cases. New payer connections are request-based and clearinghouse-dependent. They have no public API docs — Enterprise/Health Plans API is B2B only (scheduling/availability), not insurance.

### What I'm Trying to Accomplish

**Goal:** Differentiate from 180+ applicants by demonstrating — not just describing — the skill.

The JD says: *"Define and maintain API standards, documentation, and integration patterns."*

Instead of a one-pager that *talks about* how I'd approach this, I'll build a prototype that *shows* it.

**This is a portfolio piece**, not a production system. It should:
- Look polished and professional (Stripe-esque)
- Demonstrate technical depth and documentation skill
- Be clearly hypothetical ("Sample Insurance Platform API")
- Be shareable via link in outreach

### Relevant Experience

| Project | What I did |
|---------|-----------|
| **InsureOnline** | Led auto insurance platform + public API; authored full technical API documentation for B2B partners; onboarded third parties |
| **Select Home Warranty** | Designed and owned central API platform (claims, pricing, CRM, lead capture); built extensible architecture + docs for partner integrations |
| **NextLot** | Designed developer-focused API platform; wrote SDK documentation for enterprise integration |
| **Heroku Elements** | Led discovery for add-on marketplace; authored strategic priorities, KPIs, pricing model, partner experience improvements |

---

## Prototype Scope

### What This Is

A **sample API documentation site** that demonstrates how I'd approach documentation for an insurance integration platform — specifically the clearinghouse/payer layer.

**Not:**
- A working API (no backend)
- Production-ready (prototype quality)
- SimplePractice-branded (generic / hypothetical)

**Is:**
- A polished, Stripe-style docs site
- Shows one integration flow end-to-end
- Demonstrates API design, documentation patterns, and technical communication

### Content Focus

**One flow: Claim Submission via Clearinghouse**

This mirrors what SimplePractice's insurance platform does via Eligible. It shows I understand the domain and can document it clearly.

---

## Sitemap / Sections

```
/
├── Introduction
│   ├── Overview (what this API does, high-level architecture)
│   └── Authentication (API keys, OAuth, HIPAA/BAA note)
├── Guides
│   ├── Submitting a Claim (step-by-step flow)
│   └── Handling Webhooks (how partners receive updates)
├── API Reference
│   ├── Eligibility
│   │   └── POST /eligibility/check
│   ├── Claims
│   │   ├── POST /claims
│   │   ├── GET /claims/{id}
│   │   └── GET /claims/{id}/status
│   └── Remittance (ERA)
│       └── GET /claims/{id}/era
├── Webhooks
│   ├── claim.submitted
│   ├── claim.accepted
│   ├── claim.rejected
│   └── era.received
└── Errors
    └── Error codes & handling
```

---

## Content Spec

### 1. Introduction / Overview

**Purpose:** Set context for what this API does.

**Content:**
- One paragraph: "The Insurance Platform API enables healthcare software to submit claims, check eligibility, and receive remittance advice (ERA) via clearinghouse integrations."
- High-level architecture diagram (text or simple visual):
  ```
  Your App → Insurance Platform API → Clearinghouse → Payer
  ```
- What you can do: eligibility checks, claim submission, status tracking, ERA retrieval
- Who it's for: EHR vendors, practice management systems, billing platforms

### 2. Authentication

**Content:**
- API key auth (header: `Authorization: Bearer sk_live_...`)
- Environment: sandbox vs. production
- HIPAA note: "All requests must be made over HTTPS. PHI is encrypted in transit and at rest."
- Rate limits (e.g., 100 req/min)

### 3. Guide: Submitting a Claim

**Purpose:** Walk through the happy path.

**Steps:**
1. (Optional) Check eligibility — `POST /eligibility/check`
2. Submit claim — `POST /claims`
3. Receive webhook — `claim.accepted` or `claim.rejected`
4. Retrieve ERA — `GET /claims/{id}/era`

**Include:**
- Code examples (curl + Python or Ruby)
- Sample request/response JSON
- What to do if claim is rejected (error handling, resubmit)

### 4. API Reference: Endpoints

For each endpoint:
- Method + path
- Description
- Request parameters (body, query, path)
- Response schema
- Code example (curl)
- Error codes specific to this endpoint

**Endpoints:**

| Endpoint | Description |
|----------|-------------|
| `POST /eligibility/check` | Real-time eligibility and benefits check |
| `POST /claims` | Submit a new claim to the clearinghouse |
| `GET /claims/{id}` | Retrieve claim details |
| `GET /claims/{id}/status` | Get current claim status |
| `GET /claims/{id}/era` | Retrieve ERA (Payment Report) for a claim |

### 5. Webhooks

**Content:**
- How to register a webhook URL
- Signature verification (HMAC)
- Event types:
  - `claim.submitted` — claim received
  - `claim.accepted` — clearinghouse accepted
  - `claim.rejected` — clearinghouse rejected (include reason)
  - `era.received` — ERA available
- Retry policy (exponential backoff, 3 attempts)
- Sample webhook payload

### 6. Errors

**Content:**
- Standard error response format:
  ```json
  {
    "error": {
      "code": "invalid_payer_id",
      "message": "The payer ID provided is not valid.",
      "documentation_url": "https://docs.example.com/errors#invalid_payer_id"
    }
  }
  ```
- Error code table:
  - `invalid_request` — malformed request
  - `authentication_failed` — bad API key
  - `invalid_payer_id` — payer not found
  - `claim_validation_error` — missing required fields
  - `clearinghouse_error` — upstream error from clearinghouse
  - `rate_limit_exceeded` — slow down

---

## Sample Data

Use realistic-looking but clearly fake data:

- **Payer:** "Blue Cross Blue Shield of Illinois" (payer_id: `BCBSIL`)
- **Provider:** "Jane Smith, LCSW" (NPI: `1234567890`)
- **Patient:** "John Doe" (member_id: `XYZ123456`)
- **Claim:** CPT code `90834` (Psychotherapy, 45 min), $150

---

## Design & UX

### Look & Feel

- **Stripe-esque:** Clean, three-column layout (nav | content | code examples)
- **Dark mode code blocks**
- **Tabs for language examples** (curl, Python, Ruby)
- **Copy button** on code blocks
- **Sidebar navigation** with sections and anchors

### Branding

- **Name:** "Insurance Platform API" (generic, not SimplePractice)
- **No company logo** — clearly hypothetical
- **Subdued colors** — professional, not flashy
- **Footer:** "This is a sample API documentation site created by John Koht to demonstrate documentation patterns for insurance platform integrations."

---

## Tech / Tooling

**Recommended:** Mintlify

- Purpose-built for Stripe-style docs
- Markdown content + built-in API ref components
- Fast to set up, beautiful out of the box
- Free tier, deploy to Vercel or Mintlify hosting

**Alternative:** Redocly (if starting from OpenAPI spec)

**Alternative:** Lovable / v0 (if you want fully custom design)

---

## Success Criteria

| Criteria | Target |
|----------|--------|
| Polished appearance | Looks like real docs (Stripe, Twilio, etc.) |
| Technical depth | Shows understanding of clearinghouse/payer flow |
| Documentation quality | Clear, scannable, good code examples |
| Shareable | Deployed URL I can include in outreach |
| Time to complete | 4–6 hours max |

---

## Out of Scope (for prototype)

- Working backend / actual API
- Multiple clearinghouse adapters (show concept, don't build)
- Full error code coverage
- Production deployment (Vercel/Netlify free tier is fine)
- Real PHI or real payer data

---

## Next Steps

1. [ ] Set up Mintlify project (or alternative)
2. [ ] Write Introduction + Authentication
3. [ ] Write Guide: Submitting a Claim
4. [ ] Write API Reference (5 endpoints)
5. [ ] Write Webhooks + Errors
6. [ ] Review and polish
7. [ ] Deploy to Vercel / Mintlify hosting
8. [ ] Add link to SimplePractice outreach

---

## Outreach Hook

Once deployed, use in LinkedIn message:

> "I put together a sample API documentation site to show how I'd approach docs for an insurance platform integration layer — happy to share the link if it's useful."

Or:

> "I built a prototype of what clearinghouse API docs might look like — based on my experience at InsureOnline and Select Home Warranty. Here's the link: [URL]. Would love to discuss how the team thinks about the integration layer."

---

*This is a prototype / portfolio piece. It should look professional but is explicitly hypothetical — not a production system or a proposal for SimplePractice's actual architecture.*
