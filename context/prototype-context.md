# SimplePractice Context Page

**Purpose:** Add this to your Mintlify prototype to show you understand SimplePractice's current situation and why this API matters.

---

## Suggested Page Content

### Page Title: "Why This Matters"

---

#### The Problem Today

Health and wellness practitioners using SimplePractice serve **250,000+ clinicians** who scheduled **105 million appointments** in 2024 alone. For many of these practitioners, insurance billing is a critical revenue stream—but it's also a source of friction.

Today, insurance workflows involve:

- **Multiple clearinghouses** — SimplePractice routes claims through Eligible as the primary clearinghouse, with additional clearinghouses used for specific payers or regions
- **Payer fragmentation** — Each payer has unique enrollment requirements, claim formats, and response timelines
- **Manual intervention** — When claims fail or new payers need to be added, practitioners often wait on support tickets and manual processes

For EHR platforms integrating insurance workflows, the complexity multiplies. Each clearinghouse has its own API, authentication model, and EDI translation quirks.

---

#### The Opportunity

A **unified Insurance Platform API** abstracts this complexity:

| Without unified API | With unified API |
|---------------------|------------------|
| Integrate with each clearinghouse separately | Single integration handles all routing |
| Manage EDI 837/835/270/271 formats directly | Work with clean JSON; EDI handled internally |
| Build payer-specific logic | Payer routing handled by the platform |
| Monitor multiple dashboards | Single view of claim lifecycle |

For SimplePractice, this means:
- **Faster payer expansion** — Adding new clearinghouses or payers doesn't require partner-by-partner integration work
- **Better practitioner experience** — Fewer failed claims, faster eligibility checks, clearer status visibility
- **Platform leverage** — The same integration layer can power B2B/enterprise offerings (Health Plans Connect, Enterprise API)

---

#### How This Prototype Demonstrates the Approach

This documentation shows:

1. **Unified resource model** — Claims, eligibility, and ERA as first-class API resources, regardless of which clearinghouse handles the transaction
2. **EDI abstraction** — Partners submit JSON; the platform handles 837P/835/270/271 translation
3. **Webhook-driven lifecycle** — Real-time notifications as claims move through adjudication, reducing polling and manual status checks
4. **Clear integration patterns** — Authentication, error handling, and idempotency designed for reliability at scale

---

#### Built With SimplePractice's Scale in Mind

- **250,000+ practitioners** — API design assumes high throughput and multi-tenant isolation
- **Multi-clearinghouse routing** — Architecture supports adding clearinghouses without API changes
- **Enterprise-ready** — Patterns align with Health Plans Connect and Enterprise API use cases

---

## Alternative: Shorter "Context" Callout

If you want something lighter, add this as a callout box on the Introduction page:

```
> **Why this example?**
>
> SimplePractice serves 250,000+ practitioners and processes insurance claims through multiple clearinghouses. This prototype shows how a unified API layer could abstract that complexity—clean JSON in, EDI handled internally, real-time status via webhooks.
```

---

*Copy whichever version fits your Mintlify structure. The full page works as a standalone; the callout works as an addition to your existing Introduction.*
