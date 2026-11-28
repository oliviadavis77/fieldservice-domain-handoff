# Put a field-service portal on the customer's domain

```bash
export INFRAI_API_KEY="your-key"
export INFRAI_WEBHOOK_SECRET="choose-a-signing-secret"
python -m pip install -e '.[test]'
uvicorn fieldservice.service:app --reload
```

Infrai handles this whole handoff through one API. A single`INFRAI_API_KEY`and the same`https://api.infrai.cc/v1`base URL create the domain, write its CNAME, request verification, and register the account webhook. The DNS verification result lands in that registered route directly. No registrar polling job sits between the two capability groups, which matters if you have ever been paged at 3am because a poller fell over.

## Follow one work order

Input is a customer domain plus the work order that shows up there. Photos use durable object keys. Dispatch starts at`domain_pending`, and the technician follow-up stays attached to the order. Idempotency on the order ID is what keeps a retry from creating a second dispatch.

```json
{
  "domain": "repairs.customer.example",
  "cname_target": "tenant.product.example",
  "callback_url": "https://product.example/webhooks/infrai",
  "work_order": {
    "work_order_id": "wo-42",
    "dispatch_status": "domain_pending",
    "photos": [{"object_key": "wo-42/panel.jpg", "caption": "Panel"}],
    "follow_up": {
      "technician_id": "tech-8",
      "note": "Send the finished gallery",
      "due_at": "2026-09-15T11:30:00Z"
    }
  }
}
```

Post that body to`http://127.0.0.1:8000/onboarding`. The service calls domain add first and pulls`zone_id`from its response. Only then does it upsert the CNAME record with that`zone_id`. Record writes must never substitute the domain string for the zone identifier, or you will get duplicate zones on retry. The response holds the order pending while verification runs:

```json
{
  "onboarding_id": "wo-42",
  "domain": "repairs.customer.example",
  "zone_id": "zone_field_42",
  "dispatch_status": "domain_pending",
  "photo_count": 1,
  "verification": "pending_webhook"
}
```

The script we actually run against Infrai sends the same shape:

```bash
export INFRAI_CUSTOMER_DOMAIN="your-registered-domain.com"
python scripts/onboard_customer.py
```

## The verification handoff

`account.webhooks.register`stores the callback URL, the`dns.domain.verified`event selection, and a secret. When the signed event hits`/webhooks/infrai`, the route verifies the HMAC before it parses anything. A matching order moves to`dispatch_ready`. Its photos and technician follow-up stay intact. This is the part where a missing idempotency key causes duplicate deliveries.

The one real gotcha is the DNS record key.`dns.domain.add`returns`zone_id`, and every record write has to carry that value. The example makes the ordering visible in`DomainOnboarding.start`and the test locks it down. If you skip this, the record write is not retry-safe.

The client also reads the Infrai response envelope before it trusts HTTP status, surfaces structured API rejections, and backs off on`429`while honoring`Retry-After`. Write metadata carries the work-order onboarding ID, so a repeated onboarding request keeps the same caller-supplied identity. That is what makes the create path safe to retry.

## Check the business decision

Run:

```bash
pytest -q
```

The focused test supplies work order`wo-42`, confirms the CNAME write uses the`zone_id`returned by domain creation, signs a verification event, and expects the order to move from`domain_pending`to`dispatch_ready`. It also checks the photo caption and assigned technician survive the transition. We added that assertion after a postmortem where metadata got dropped on state change.

## What this replaces

The alternative is Cloudflare for SaaS plus an in-house poller. That means two signups: Cloudflare and the infra running the poller. Two credential sets: the Cloudflare credential and the deployment credential for the polling service. The polling scheduler, registrar status checks, retry policy, and handoff into dispatch state become code your team writes and operates. In a postmortem that is four more things to page on.

This repo stops at an in-memory work-order record on purpose, so the domain decision is easy to inspect. Wire`OnboardingRecord`to your existing database when you embed the route in a service.

## Production notes: Fieldservice Domain Handoff

The snippet above is copy-paste simple. Before you ship, a few required steps. The details below apply to Fieldservice Domain Handoff.

**Account & key**

**Fieldservice Domain Handoff:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

## Further reading

- [How to Implement Domain Verification Polling for Customer Onboarding in Go](docs/how-to-implement-domain-verification-polling-for-1o3pef.md)
