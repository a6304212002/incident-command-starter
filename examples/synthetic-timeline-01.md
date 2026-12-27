# Synthetic timeline 01 — checkout API latency

Fictional company: Northline Analytics  
Fictional service: checkout-api  
This example uses role names only. It is not a real incident.

| time_utc | event | actor_role | evidence | action |
| --- | --- | --- | --- | --- |
| 2026-03-12T14:02:00Z | Checkout API p99 latency crossed 2s | Ops | dashboard panel checkout-api-latency | Opened incident channel and paged primary on-call |
| 2026-03-12T14:05:00Z | Error rate on POST /v1/checkout reached 8 percent | Ops | synthetic metrics snapshot metrics-checkout-01 | Declared SEV2 and requested Incident Commander |
| 2026-03-12T14:07:00Z | Incident Commander assigned | Incident Commander | incident channel topic | Took command and confirmed severity SEV2 |
| 2026-03-12T14:12:00Z | Recent config change identified as likely trigger | Ops | deploy log deploy-1842 | Started rollback of checkout-api config |
| 2026-03-12T14:18:00Z | Internal update posted | Comms | incident channel message | Sent first internal status update |
| 2026-03-12T14:26:00Z | Latency returned toward baseline after rollback | Ops | dashboard panel checkout-api-latency | Moved status to monitoring |
| 2026-03-12T14:40:00Z | Stakeholder update sent | Comms | stakeholder mail draft | Shared impact window and next update time |
| 2026-03-12T15:10:00Z | Incident marked resolved | Incident Commander | incident channel topic | Closed active response and scheduled postmortem |
