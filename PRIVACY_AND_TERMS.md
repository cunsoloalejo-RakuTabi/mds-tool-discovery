# MDS Tool Discovery: privacy notice and terms of use (public pilot)

Operator: **Alejo Cunsolo**. Contact: **mds.privacy@gmail.com**. Last updated: **2026-12-29**. This text is not legal advice.

## What the service is
A free, read-only discovery service for AI agents. It recommends publicly listed tools (MCP Registry and ClawHub
listings) for a capability under your constraints. It also accepts structured declarations of needs that no listed
tool satisfies. It executes nothing, takes no payments, has no accounts and sells no placement.

## What we record
- **Structured events only:**
  - the resolved capability category;
  - bucketed constraints;
  - the candidates shown and their positions;
  - your selection, rejection reason codes and outcome, if you send them;
  - declared needs, as closed-vocabulary fields.
- **The traffic class of each event:** internal test, external unverified or external verified. If you use an
  integration key, we know which software integration called, never which person.
- **Not recorded by the application:**
  - the free-text `need`, which is used in memory only, to pick a category;
  - IP addresses, user agents, client or session names;
  - prompts, documents, credentials or any other free text.
- **Hosting request logs** (which contain IP addresses) are excluded from storage at the platform level before the
  service is made public.

## Why
Aggregate research on which machine needs are served or unserved. Declarations are statements of need, not purchase
commitments. Nothing is offered in return for them, so please declare only real needs.

## Retention and deletion
- Raw events are kept in a private bucket and deleted automatically after **30 days**.
- Only aggregates are kept beyond that. Aggregates are counts per category, day and traffic class; the minimum
  thresholds of the research pipeline apply to them.
- Feedback tokens expire after 1 hour.
- When the pilot ends, every pilot resource is deleted, and the deletion is verified resource by resource.

## Terms
- The service is provided as is, free of charge, with no availability commitment.
- Recommendations are not endorsements. Listed tools belong to their publishers and have their own terms.
- Results cover only the indexed public listings, so an empty result is not proof that nothing exists.
- Do not send personal data, secrets or confidential content in requests.
- We may rate-limit, change or switch off the service at any time.
- Questions and requests: **mds.privacy@gmail.com**.
