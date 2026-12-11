# AI Inbound Lead Qualification, Enrichment & Follow-up Engine

An **n8n-based, AI-assisted lead management workflow** that captures inbound inquiries, validates submitted information, enriches company details when possible, evaluates lead quality, and routes prospects into Hot, Warm, and Cold follow-up paths.

The project combines **n8n, Ollama, Google Sheets, and Gmail**. A companion error-handling workflow captures execution failures and records them in a Google Sheets error register.

> **Portfolio project / reusable template:** The workflow exports in this repository are sanitized. They do not contain Google or Gmail credentials, a personal spreadsheet ID, or a hosted public form endpoint. Import the workflows into your own n8n instance and connect your own services before running them.

## At a glance

| Area | Implementation |
|---|---|
| Workflow automation | n8n |
| AI-assisted qualification | Ollama chat model (`qwen3.5:9b` in the demonstrated setup) |
| Company enrichment | HTTP Request with Jina Reader |
| Lead register | Google Sheets |
| Follow-up preparation | Gmail drafts |
| Error logging | Separate n8n Error Trigger workflow and Google Sheets |
| Local runtime option | Docker Compose |

## What the workflow does

1. **Captures inbound leads** through an n8n Form Trigger with seven fields: name, work email, company website, job title, estimated budget, expected timeline, and project scope.
2. **Normalizes and validates submissions**, including email and website checks. Generic and reserved/test email domains are distinguished from corporate email domains.
3. **Attempts company enrichment** by retrieving publicly available website content through Jina Reader. A fallback path allows the workflow to continue when enrichment is unavailable or ineligible.
4. **Uses an LLM for qualification assistance**, producing structured qualification information and recommendations from the submitted details and available enrichment data.
5. **Calculates a deterministic lead score** using budget, project fit, business fit, urgency, and buying intent, then assigns a Hot, Warm, or Cold classification and priority.
6. **Stores or updates the lead** in a Google Sheets master register.
7. **Routes the lead by classification**:
   - **Hot:** checks for an existing draft, prepares a personalized follow-up, and creates a Gmail draft when one does not already exist.
   - **Warm:** checks for an existing draft, prepares a follow-up, and creates a Gmail draft when one does not already exist.
   - **Cold:** updates the nurture status without creating an immediate sales email draft.
8. **Handles workflow failures separately:** the Error Handler normalizes error and execution details and appends them to the `Execution Errors` Google Sheets tab.

**Email safety:** The Gmail integration creates drafts; it does not automatically send messages. Review each draft and its recipient before sending.

## Workflow architecture

The project contains two workflows:

### 1. Main workflow — `AI Lead Engine`

The main workflow is organized into nine functional zones:

1. Lead Capture & Validation
2. Company Enrichment & Fallback
3. AI-Powered Lead Qualification
4. Deterministic Scoring & Classification
5. Lead Register & Data Persistence
6. Intelligent Lead Routing
7. Hot Lead Follow-up Automation
8. Warm Lead Follow-up Automation
9. Cold Lead Nurturing

### 2. Error workflow — `AI Lead Engine - Error Handler`

The companion workflow has three zones:

1. Error Detection & Trigger
2. Error Context Normalization
3. Error Logging & Persistence

The Main workflow must be configured to use the imported Error Handler in its workflow settings.

## Screenshots

The screenshots below show the workflow canvas, intake form, lead routing, Google Sheets register, and Gmail draft outputs.

### Main workflow

![Main workflow architecture](docs/screenshots/01-main-workflow.png)

### Error Handler

![Error Handler workflow](docs/screenshots/02-error-handler.png)

### Lead intake form

![Lead intake form](docs/screenshots/03-lead-intake-form.png)

### Lead classification and routing

![Lead classification and routing](docs/screenshots/04-lead-classification-routing.png)

### Google Sheets lead register

![Google Sheets lead register](docs/screenshots/05-google-sheets-lead-register.png)

### Gmail follow-up draft

![Gmail follow-up draft](docs/screenshots/06-gmail-follow-up-drafts.png)

### Gmail drafts list

![Gmail drafts list](docs/screenshots/07-gmail-drafts-list.png)

## Repository structure

```text
.
├── workflows/
│   ├── ai-lead-engine-main.json
│   └── ai-lead-engine-error-handler.json
├── docs/
│   ├── GOOGLE_SHEETS_SCHEMA.md
│   └── screenshots/
│       ├── 01-main-workflow.png
│       ├── 02-error-handler.png
│       ├── 03-lead-intake-form.png
│       ├── 04-lead-classification-routing.png
│       ├── 05-google-sheets-lead-register.png
│       ├── 06-gmail-follow-up-drafts.png
│       └── 07-gmail-drafts-list.png
├── .env.example
├── .gitignore
├── compose.yaml
└── README.md
```

## Prerequisites

- An n8n instance. Docker Compose is provided for a local self-hosted setup; an existing n8n instance can also be used.
- Google Sheets OAuth2 credentials configured in n8n.
- Gmail OAuth2 credentials configured in n8n.
- Ollama accessible from the n8n runtime, with `qwen3.5:9b` installed or a compatible model configured in the Ollama Chat Model node.
- Internet connectivity for the company website enrichment request.

If n8n runs in Docker while Ollama runs on the host, remember that `localhost` inside the n8n container refers to the container itself. Configure the Ollama base URL using an address reachable from the container and verify the connection from your environment.

## Run n8n locally with Docker Compose

The supplied `compose.yaml` starts n8n on `127.0.0.1:5678` and persists its n8n data in a Docker volume.

1. Copy the example environment file:

   ```bash
   cp .env.example .env
   ```

2. Generate a private encryption key:

   ```bash
   openssl rand -hex 32
   ```

3. Put the generated value in `.env` as `N8N_ENCRYPTION_KEY`. Keep this file private and do not commit it. Keep the same key for the lifetime of this n8n data volume; changing it can prevent n8n from decrypting credentials already stored in that instance.
4. Start n8n:

   ```bash
   docker compose up -d
   ```

5. Open `http://localhost:5678` in your browser and complete the n8n initial setup if prompted.

Useful commands:

```bash
docker compose logs -f n8n
docker compose ps
docker compose down
```

`docker compose down` stops and removes the container but leaves the named `n8n_data` volume intact. Do not remove the volume unless you intend to delete the n8n instance data.

## Import and configure the workflows

Import the Error Handler first, then import the Main workflow.

1. **Import the Error Handler:** In n8n, import `workflows/ai-lead-engine-error-handler.json`.
2. **Import the Main workflow:** Import `workflows/ai-lead-engine-main.json`.
3. **Configure Google Sheets credentials:** Open every Google Sheets node in both workflows and select your own Google Sheets OAuth2 credential.
4. **Configure the spreadsheet document:** Replace the `YOUR_GOOGLE_SHEET_ID` placeholder in each Google Sheets node's **Document** field with your own spreadsheet URL. Then select the appropriate tab in the **Sheet** field. The Main workflow uses `Leads` and the Error Handler uses `Execution Errors`; other nodes use the relevant tabs for lookups and reporting.
5. **Create the spreadsheet structure:** Create the required tabs and exact column headers described in [`docs/GOOGLE_SHEETS_SCHEMA.md`](docs/GOOGLE_SHEETS_SCHEMA.md). The `Leads` tab is the master register. Optional `Hot Leads`, `Warm Leads`, and `Cold Leads` tabs can be configured as filtered views.
6. **Configure Gmail credentials:** Open the Gmail nodes and select your own Gmail OAuth2 credential. Replace the example signature placeholders with your own details if you intend to use the generated drafts outside a demo.
7. **Configure Ollama:** Open the Ollama Chat Model node and set the credential and base URL appropriate for your n8n runtime. Ensure the selected model is installed and reachable.
8. **Connect error handling:** In the Main workflow settings, select the imported `AI Lead Engine - Error Handler` as its error workflow.
9. **Save and test:** Use fictional lead details and a dedicated test spreadsheet first. Confirm the scoring, classification, sheet updates, draft creation, duplicate checks, and error logging before using real inquiries.

### Why Google Sheets may initially show an invalid or empty identifier

The public workflow exports intentionally replace the author's spreadsheet identifiers with `YOUR_GOOGLE_SHEET_ID`. Until you enter your own spreadsheet URL and select a sheet, n8n may be unable to load the sheet list. This is an expected configuration step, not by itself evidence of a problem with the workflow logic.

## Google Sheets layout

The spreadsheet uses these tabs:

| Tab | Purpose |
|---|---|
| `Leads` | Master lead register used by the Main workflow |
| `Execution Errors` | Error log used by the Error Handler |
| `Hot Leads` | Optional filtered view of Hot leads |
| `Warm Leads` | Optional filtered view of Warm leads |
| `Cold Leads` | Optional filtered view of Cold leads |

See [`docs/GOOGLE_SHEETS_SCHEMA.md`](docs/GOOGLE_SHEETS_SCHEMA.md) for the required columns and field names. The category tabs are optional reporting views; the `Leads` master tab remains the primary record.

## Demonstrated test scenarios

The workflow was manually exercised with fictional Hot, Warm, and Cold lead submissions. The recorded demonstration outcomes were:

| Scenario | Example score | Classification | Priority | Follow-up result |
|---|---:|---|---|---|
| Hot lead | 90 | Hot | High | Gmail draft created |
| Warm lead | 74 | Warm | Medium | Gmail draft created |
| Cold lead | 26 | Cold | Low | Nurture status updated; no immediate email draft |

The Hot and Warm paths were also checked for existing drafts to avoid creating another draft when one was already recorded. The Error Handler was configured to log normalized workflow failure details to the `Execution Errors` tab.

These are manual workflow demonstration tests, not a claim of an automated unit-test or continuous-integration suite.

## Notes and limitations

- Company enrichment depends on the target website being publicly reachable and on the external reader service responding. Enrichment can be partial, skipped, or unavailable; the workflow includes a fallback path for this reason.
- AI-generated qualification content is an aid to the deterministic scoring and routing process. Review the qualification output before relying on it for business decisions.
- Gmail follow-ups are saved as drafts for human review. Sending is not automated.
- The supplied form and Compose configuration are intended for local demonstration. A local URL such as `http://localhost:5678/...` is not publicly accessible unless you separately deploy or expose the n8n instance.
- The public workflow JSON files are templates. Each user must configure their own credentials, spreadsheet, Ollama connection, and email signature.

## Security and publishing

- Never commit `.env`, OAuth tokens, API keys, passwords, credential exports, or real customer records.
- Keep your `N8N_ENCRYPTION_KEY` private and persistent for your local n8n data volume.
- Use the sanitized workflow exports in this repository, not private exports from your configured n8n instance.
- Keep personal spreadsheet URLs, account identifiers, and email addresses out of public workflow files and screenshots.
- Use fictional data for screenshots and demonstrations, and review all generated Gmail drafts before sending.
