<div align="center">

# LeadSignal AI
### Intelligent Lead Capture, Qualification and CRM Routing Automation

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o--mini-412991)
![JavaScript](https://img.shields.io/badge/JavaScript-Data%20Transformation-F7DF1E?logo=javascript&logoColor=black)
![CRM](https://img.shields.io/badge/GoHighLevel-CRM%20Integration-2F80ED)
![Slack](https://img.shields.io/badge/Slack-Notifications-4A154B?logo=slack&logoColor=white)

</div>

**Project maintainer:** Fatima Ali  
**University:** Middlesex University Dubai  
**Degree:** BSc Artificial Intelligence and Data Science

## Overview

LeadSignal AI is an experimental workflow automation project that demonstrates the integration of incoming webhook events, structured data transformation, rule-based validation, large language model scoring and conditional CRM routing.

Built as an importable n8n workflow, the project accepts a lead-shaped payload, maps alternative field names into a consistent structure, applies a set of example business rules, and requests a structured score from GPT-4o-mini. A conditional routing node then directs the output toward a configured CRM contact endpoint or a Slack notification.

The included workflow was designed around a legal-marketing example. It is a technical demonstration of event-driven data processing, not a validated legal eligibility assessment, compliant outreach system, or production-ready decision engine. Use fabricated records in a test environment; do not use real personal, medical or legal information when exploring this template.

## Features

- **Webhook-based intake:** a POST webhook acts as the entry point for incoming JSON data.
- **Field normalisation:** resolves aliases, standardises campaign and region text, creates a lead identifier and records a submission timestamp.
- **Input checks:** rejects records when both forms of contact are missing, checks a simplified phone length and evaluates example business-rule fields.
- **AI-assisted scoring:** requests a structured 0–100 score, classification, confidence, explanatory factors and a suggested review action.
- **Conditional routing:** illustrates score-based routing to a CRM endpoint or a team-notification endpoint.
- **External integrations:** includes example GoHighLevel and Slack HTTP request nodes.
- **Portable workflow export:** JSON can be inspected and imported into n8n without a separate Python or Node application.
- **Visual reference:** supplied workflow image is included alongside the export.

## Architecture

```mermaid
flowchart LR
    W["POST lead-intake"] --> N["Normalise lead data"]
    N --> G["Example rule checks"]
    G --> A["AI lead scorer"]
    M["GPT-4o-mini"] -. "Language model" .-> A
    A --> I{"Parsed score ≥ 80?"}
    I -->|Yes| C["CRM contact request"]
    I -->|No| S["Slack notification"]
```

This diagram follows the actual eight-node JSON export. In the supplied implementation, the rules node passes its output directly to the scorer. It does **not** contain a separate branch to stop or isolate failed validation results. The routing threshold checks only the score, not the rule outcome or the model's review flag.

## Technology stack

| Component | Technology | Role |
| --- | --- | --- |
| Workflow orchestration | n8n | Event-driven node graph and execution |
| Ingestion | HTTP webhook | Accepts incoming JSON requests |
| Transformation | JavaScript Code nodes | Normalises fields and applies example rules |
| AI agent | n8n LangChain Agent | Sends a scoring prompt to the chat model |
| Language model | OpenAI GPT-4o-mini | Generates requested score and explanation fields |
| Decision node | n8n IF | Routes based on numeric score |
| CRM connector | GoHighLevel HTTP request | Template for creating a CRM contact |
| Notification connector | Slack incoming webhook | Template for posting a lower-score notification |
| Data interchange | JSON | Workflow export, input records and AI output |

## Workflow stages

| Step | Node in the supplied export | Function |
| --- | --- | --- |
| 1 | New Lead Received | POST webhook, path `lead-intake` |
| 2 | Normalize Lead Data | Map aliases, standardise fields and generate an identifier |
| 3 | Compliance Gate | Evaluate example contact-window, phone and campaign-related rules |
| 4 | AI Lead Scorer | Request JSON scoring fields from an LLM |
| 5 | OpenAI Chat Model | Provide the configured GPT-4o-mini model |
| 6 | Hot Lead? | Compare the parsed score with the threshold |
| 7 | Push to CRM | Template HTTP POST for creating a contact |
| 8 | Add to Nurture List | Template HTTP POST to a Slack webhook |

### Input transformation

The normalisation node reads one JSON item and produces a common structure. It recognises several alternate input names:

| Normalised field | Recognised input |
| --- | --- |
| `source` | `source` or `platform` |
| `campaign` | `campaign` or `tort_type` |
| `first_name` | `first_name` or `fname` |
| `last_name` | `last_name` or `lname` |
| `phone` | `phone` or `phone_number` |
| `email` | `email` |
| `state` | `state` or `us_state` |
| `injury_date` | `injury_date` or `date_of_injury` |
| `exposure_confirmed` | Boolean true or the string `yes` in `confirmed` |
| `uuid` | Generated from the timestamp and a random string |
| `submission_time` | Generated ISO-formatted timestamp |

The input node throws an error when both phone and email are absent. The generated identifier is not a standards-compliant UUID or a guarantee of uniqueness or deduplication.

The Code node currently reads fields directly from `$input.first().json`. Actual webhook execution data may store the submitted body under a nested `body` field. Inspect a test execution and map the body correctly before relying on the normaliser.

### Example business rules

The next Code node uses a server-local time window, basic phone-length checking, a predefined campaign list and a region multiplier. It sets fields such as `passed`, `compliance_status` and `campaign_valid`.

These are illustrative configuration rules supplied with the source, not verified regulatory checks. They do not establish consent, jurisdiction, valid contact information or lawful permission to contact anyone. The campaign indicator does not itself stop a record, and the exported graph does not enforce the `passed` flag before routing.

### Model output

The agent prompt requests the following structured fields:

| Field | Intended type |
| --- | --- |
| `lead_score` | Integer, 0–100 |
| `classification` | Hot, warm or cold string |
| `confidence` | Number between 0 and 1 |
| `top_positive_factors` | List of explanatory strings |
| `top_negative_factors` | List of explanatory strings |
| `human_review_required` | Boolean |
| `recommended_action` | Text |

These are requested model-generated values, not measured probabilities or verified assessments. The workflow does not include a structured-output parser or robust schema validation, and the agent may return invalid JSON. The downstream expressions call `JSON.parse` directly. Model output should be treated as untrusted data and never used as an automatic decision about a real person's legal or medical circumstances.

### Routing and integrations

The IF node compares `JSON.parse($json.output).lead_score` with the fixed threshold of 80.

- A score of 80 or more selects the CRM HTTP request template.
- A lower score selects the Slack notification template.

The agent prompt and IF node disagree about whether a score of exactly 80 is hot. The route does not check model confidence or the human-review field. The Slack branch only sends a notification; it does not actually create a nurture-list entry.

The CRM node includes an example contact POST body and an environment-variable reference for a bearer credential. Its endpoint, authentication scheme and custom-field format require verification for the intended account. The Slack URL is a placeholder. No real account credentials or live endpoints have been configured during packaging.

## Repository structure

```text
.
├── README.md
├── LeadSignal-AI-workflow.json
├── NOTICE.txt
└── screenshots/
    └── workflow-reference.jpg
```

| File | Description |
| --- | --- |
| [LeadSignal-AI-workflow.json](LeadSignal-AI-workflow.json) | Importable n8n workflow definition |
| [screenshots/workflow-reference.jpg](screenshots/workflow-reference.jpg) | Original supplied visual reference |
| [NOTICE.txt](NOTICE.txt) | Existing permission and trademark wording retained from the supplied documentation |

The workflow display name has been updated and the original nodes and connections have been preserved. The original image was encoded as JPEG despite its PNG filename; it has been given the correct extension without altering its bytes.

## Workflow visual reference

![Supplied example of lead processing, model output and CRM routing](screenshots/workflow-reference.jpg)

The supplied image shows an example of a completed lead-processing path, an AI score output and a CRM routing step. It uses an older project title and depicts a validation-service node not included in this JSON export. Treat it as a visual reference only: the graph above reflects the included workflow. The execution labels and timings in the image have not been independently reproduced or verified.

## Local test setup

### Prerequisites

- An n8n test environment supporting the included Code, Webhook, IF, HTTP Request and LangChain nodes.
- A compatible OpenAI chat-model credential if performing a synthetic model test.
- A safe test data destination or mocked HTTP endpoints for integration testing.

### Import

1. Open a private n8n test workspace.
2. Import [LeadSignal-AI-workflow.json](LeadSignal-AI-workflow.json) from file.
3. Check the imported node versions and inspect the configuration.
4. **Keep the workflow inactive** while reviewing the following limitations.
5. Disable or disconnect both external HTTP request nodes before executing tests. Use fictional data and manually supplied, simulated model responses to examine the IF branch.

Do not connect a live CRM or messaging destination just to test the workflow. The template contains account-dependent configuration and does not require real contacts for local exploration.

### Configuration reference

| Configuration | Supplied default |
| --- | --- |
| Webhook method | POST |
| Webhook path | `lead-intake` |
| Webhook response mode | Respond to Webhook node |
| Chat model | GPT-4o-mini |
| Model temperature | 0.1 |
| Requested score threshold | 80 |
| CRM credential variable | `GHL_API_KEY` |
| Slack endpoint | Placeholder incoming webhook URL |
| Error workflow | `error-handler-workflow` placeholder reference |

There is no Respond to Webhook node in the supplied export, even though the response mode expects one. Configure a suitable response mechanism in the test workspace before exercising the webhook. The error-workflow reference also needs to be removed or replaced with a valid local error workflow.

Use n8n's credential store rather than committing API keys, private webhook URLs or other secrets to version control. Avoid storing real lead records in execution history.

## Testing status

This packaging pass validates the workflow JSON structure, node references and embedded JavaScript. Local synthetic tests exercise field alias handling, missing-contact rejection, simple rule-check output and the score threshold boundary. They do not contact real people, send notifications or call third-party endpoints.

The full n8n import, model execution and CRM/Slack integrations have not been verified. The following checks remain important in an isolated workspace:

- Resolve the inbound JSON body shape.
- Ensure failed validation cannot progress into external actions.
- Require schema-valid responses and handle invalid JSON.
- Require independent review instead of relying on a model's generated confidence.
- Configure webhook authentication, response handling and error handling.
- Use mocked integration endpoints and inspect their payloads.
- Review data retention, access controls, consent and applicable requirements before considering any real-world use.

## Project limitations

This is an automation prototype rather than a production lead management service. It has no dedicated web frontend or database, no verified third-party account integration, no deduplication guarantees and no validation of model accuracy. The built-in rules do not guarantee compliance, and the current workflow should not be activated for real leads. Any operational use of personal or sensitive information would require a separately designed and reviewed workflow, appropriate safeguards and qualified review.

## Technical learning outcomes

LeadSignal AI demonstrates webhook intake, JSON transformation, modular workflow design, rule-based preprocessing, language-model prompting, conditional graph execution and integration-oriented payload construction. It also illustrates why strict validation, safe handling of personal data, human review and isolated testing matter when connecting an AI component to downstream business systems.
