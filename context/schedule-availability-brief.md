# Epic: Provider Availability API for Health Plans & EAPs

## Summary

Enable health plans, EAPs, and MCOs to search SimplePractice provider networks and access real-time availability through a B2B API, allowing them to match members with in-network providers and request appointments directly.

## Problem Statement

Health plans and EAPs struggle to connect members with behavioral health providers quickly. Static provider directories lead to:
- Members calling multiple providers to find availability
- High no-show rates due to long wait times between request and appointment
- Care coordinators spending hours on manual outreach
- Members giving up and not receiving care

SimplePractice has 250k+ providers with real-time calendar data. Exposing this through an API creates value for partners and drives patient volume to SP practitioners.

## Goals

1. Reduce time-to-appointment for members seeking behavioral health care
2. Increase patient volume for SimplePractice practitioners
3. Create sticky B2B relationships with health plans and EAPs
4. Generate new revenue stream (API access fees / per-transaction pricing)

## User Stories

**As a health plan care coordinator**, I want to search for in-network providers by location, specialty, and availability so that I can match members with a provider who has openings this week.

**As an EAP platform**, I want to query provider availability in real-time so that I can show employees therapists with immediate openings instead of a static directory.

**As a health plan member portal**, I want to display available appointment slots so that members can self-serve and book without calling the provider.

**As a SimplePractice practitioner**, I want health plans to see my availability so that I receive qualified patients without marketing effort.

**As an API consumer**, I want to request an appointment on behalf of a member so that booking happens in one flow without the member needing to call.

## Key Features

| Feature | Description |
|---------|-------------|
| Provider Search | Query providers by geo (zip/radius), specialty, credentials, telehealth support, accepting new patients |
| Availability Lookup | Get open appointment slots for a provider within a date range |
| Appointment Request | Submit appointment request on behalf of a member (provider confirms or auto-accepts based on settings) |
| Webhook Notifications | Notify API consumer when appointment is confirmed, cancelled, or rescheduled |
| Provider Opt-in Controls | Practitioners control whether they appear in API results and which partners can see availability |

## API Endpoints (Draft)

```
GET  /v1/providers?zip=60601&radius=25mi&specialty=anxiety&telehealth=true
GET  /v1/providers/{id}
GET  /v1/providers/{id}/availability?start=2026-02-01&end=2026-02-14
POST /v1/appointments/request
GET  /v1/appointments/{id}
```

## Success Metrics

| Metric | Target |
|--------|--------|
| API partners onboarded | 10 in Year 1 |
| Appointments booked via API | 50k/month by Month 12 |
| Time-to-appointment (API-booked vs organic) | 40% reduction |
| Provider opt-in rate | 60% of eligible practitioners |
| API uptime | 99.9% |

## Dependencies

- Provider consent/opt-in infrastructure
- Rate limiting and authentication (OAuth 2.0 / API keys)
- Partner onboarding and credentialing process
- Legal/BAA agreements for PHI access
- Calendar sync reliability (availability must be accurate)

## Open Questions

1. Pricing model: per-API-call, per-appointment, or flat subscription?
2. Should providers be able to set different availability for API vs direct booking?
3. How do we handle appointment requests that aren't confirmed within X hours?
4. Do we expose insurance/payer acceptance data through the API?

## Out of Scope (v1)

- Claims or billing data
- Patient records or clinical notes
- Provider credentialing status
- Direct calendar write access (appointment requests only, not direct booking)
