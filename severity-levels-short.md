# Severity levels (short)

Use the same SEV1–SEV4 definitions in every incident note.

| Level | Name | Meaning | First response |
| --- | --- | --- | --- |
| SEV1 | Critical | Complete outage of a customer-facing service, data loss or corruption in progress, or a security incident with active exposure. | Assign an Incident Commander within 5 minutes. |
| SEV2 | Major | Significant degradation: a major feature is unavailable, or error rate or latency is well above SLO for a large share of users. | Assign an Incident Commander within 15 minutes. |
| SEV3 | Moderate | Partial degradation, limited user impact, or an internal-only failure with a workaround. | On-call engineer leads. Incident Commander is optional. |
| SEV4 | Low | Minor or cosmetic issue, or a single-customer problem with a workaround and no SLO breach. | Handle in business hours unless the issue escalates. |

If two levels both seem plausible, start at the higher severity and downgrade only after impact is confirmed.
