# n8n Healthcare Agents

Three n8n GPT 4o agents automating patient discharge prior authorization and clinical trial recruitment.

**Status:** Workflow summaries | **Stack:** n8n, GPT 4o, Gmail

[Core Capabilities](#core-capabilities) · [Agents](#agents) · [Setup](#setup) · [Project Structure](#project-structure)

## Core Capabilities

* **Discharge routing**: Scores each discharge event for readmission risk and routes alerts by risk level.
* **Prior authorization**: Checks clinical notes against payer criteria and submits complete requests to the payer.
* **Trial screening**: Screens active patients against trial criteria each day and sends outreach to eligible candidates.
* **Recorded workflow links**: Each summary file records the trigger, node list, required credentials, and the n8n workflow link.

## Agents

### HC 1 patient discharge and care continuity

A webhook receives the discharge event from the EHR. GPT 4o assesses readmission risk, then the router alerts the physician and care team for high risk patients, emails follow up reminders to medium risk patients, and logs a routine care plan for the rest.

### HC 2 insurance prior authorization

A webhook receives the authorization request. The flow normalizes the payload, checks eligibility, and asks GPT 4o to assess medical necessity against payer criteria. Requests that meet the criteria are submitted to the payer. Requests with gaps return a missing documentation list to the provider.

### HC 3 clinical trial recruitment and screening

A daily schedule fetches active patients and batches them for screening. GPT 4o checks each patient against trial inclusion and exclusion criteria. Eligible candidates receive outreach email and a CRM entry. Ineligible results are logged.

## Setup

The JSON files in this repo are workflow summaries. They list triggers, nodes, and required credentials, but they are not importable n8n exports, so each flow must be rebuilt in n8n from the node list.

* **Accounts**: An n8n instance, an OpenAI key for GPT 4o, and Gmail OAuth2 credentials. HC 1 also uses Slack.
* **Service access**: Care system access for HC 1, payer access for HC 2, and EHR plus trial CRM access for HC 3.
* **Placeholders**: Point each webhook and service node at your own endpoints before accepting live patient events.

## Project Structure

```text
HC-1_patient-discharge-care-continuity.json    Discharge summary
HC-2_insurance-prior-authorization.json        Prior authorization summary
HC-3_clinical-trial-recruitment.json           Trial screening summary
README.md                                      This file
```

## Limits And Next Steps

* **Summaries only**: No node parameters, prompts, or connections ship in this repo, and no clinical outcome results are recorded here.
* **Next step**: Commit full n8n exports with placeholder credentials and test each flow on synthetic patient records first.

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
