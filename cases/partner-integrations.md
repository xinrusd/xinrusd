# Partner Integration & Technical Troubleshooting

### Helping technology partners implement and verify data integrations

**AppsFlyer · Partner Solutions · Technical consulting**

[← Back to profile](https://github.com/xinrusd)

## Overview

At AppsFlyer, I work with advertising and technology partners on mobile measurement integrations. I clarify technical requirements, configure integration behaviour, investigate discrepancies and communicate findings to partners.

This case study uses a generalised scenario. All events and system boundaries are illustrative.

## The business problem

A technology partner expects to receive conversion events from a measurement platform. After completing an integration, the partner reports that some expected events are missing from its reporting system.

The original event may never have been recorded. The event may fall outside the configured delivery rules. A request may have reached the receiving endpoint but failed during downstream processing.

The partner needs to understand where the discrepancy occurs and what action will resolve it.

## Establish the expected behaviour

I start by agreeing on the event that should trigger delivery, the application and environment involved, the reporting period and the event name the receiving system expects.

I also ask what evidence would confirm successful processing. This gives both sides a common definition of success before we consider configuration changes.

## Separate the stages of investigation

| Stage | Question |
|---|---|
| Event creation | Was the original event recorded? |
| Eligibility | Did the event satisfy the relevant delivery conditions? |
| Mapping | Was the expected partner event selected? |
| Request generation | Was a delivery request generated? |
| Transport | Did the receiving endpoint acknowledge the request? |
| Processing | Did the receiving system accept and process the event? |
| Reporting | Can the event be found using the same reporting definitions? |

A successful HTTP response may confirm transport while leaving downstream processing unresolved.

## Use data to narrow the problem

I use SQL and event-level analysis to compare relevant records, examine patterns and test competing explanations.

| Observation | Next investigation step |
|---|---|
| Source event exists but delivery was not expected | Review eligibility and configuration |
| Event was delivered under an unexpected name | Review mapping |
| A request was generated but no successful response was recorded | Investigate endpoint availability |
| Delivery was acknowledged but reporting is incomplete | Investigate downstream processing and reporting definitions |
| Counts differ across reporting periods | Align time zones and date definitions |

Each explanation remains a hypothesis until the available evidence supports it.

## Recommend and verify the solution

Depending on the evidence, the appropriate action may involve updating an integration setting, correcting an event mapping or requesting additional information from the receiving system.

A typical verification plan involves the following steps.

1. Agree on the expected event and destination.
2. Confirm the relevant configuration.
3. Observe a controlled test or suitable event.
4. Verify the available delivery evidence.
5. Confirm the receiving partner's result.
6. Document any outstanding limitations.

## Communicate the result

I structure my communication around what happened, what evidence supports the conclusion, what action is required and how the partner can verify the result.

When the evidence cannot establish a root cause, I explain what remains unknown and identify the next investigation step.

## My contribution

I translate partner requirements into attribution links and postback configurations. I use SQL to investigate discrepancies, verify the available evidence with partners and coordinate with product and engineering teams when an issue needs further investigation.

## What I learned

Different systems can process the same business event correctly while reporting different results. Successful integration work requires understanding the event lifecycle, the meaning of each field and the evidence available at each boundary.

**Technology and practices** · REST APIs, HTTP, S2S postbacks, SQL, event mapping, attribution, reconciliation and partner communication

[← Back to profile](https://github.com/xinrusd)
