# AI Inbound Lead Qualification, Enrichment & Follow-up Engine

An n8n portfolio project that captures inbound inquiries, validates lead data, enriches company information when possible, uses an LLM to assist qualification, calculates a deterministic lead score, routes leads by priority, and creates Gmail follow-up drafts. A companion error workflow records workflow failures in Google Sheets.

> **Demo / template:** The workflow exports in this repository are sanitized templates. They do not include Google, Gmail, or Ollama credentials, a live spreadsheet ID, or a hosted form endpoint. Each user must connect their own services and configure their own spreadsheet.

## Workflow capabilities

- Inbound lead capture through an n8n Form Trigger.
- Lead-field normalization and validation, including checks for invalid, generic, and reserved/test email domains.
- Company website enrichment through an HTTP request to Jina Reader, with a fallback path when enrichment is unavailable.
- LLM-assisted qualification using the configured Ollama chat model and structured output.
- Deterministic lead scoring and Hot / Warm / Cold classification.
- Lead persistence in a Google Sheets master register.
- Hot and Warm follow-up email **draft creation** in Gmail, with duplicate-draft checks.
- Cold-lead nurture status update without creating an immediate sales email draft.
- Separate Error Trigger workflow that normalizes failure details and logs them to a Google Sheets error register.

The Gmail nodes create drafts; they are not configured to send emails automatically. Review each draft before sending it.

## Repository structure

```text
.
├── workflows/
│   ├── ai-lead-engine-main.json
│   └── ai-lead-engine-error-handler.json
├── docs/
│   └── GOOGLE_SHEETS_SCHEMA.md
├── .gitignore
└── README.md
```

## Prerequisites

- An n8n instance (self-hosted is suitable for local demonstration).
- Google Sheets OAuth2 credentials configured in your n8n instance.
- Gmail OAuth2 credentials configured in your n8n instance.
- Ollama reachable from the n8n runtime, with the model `qwen3.5:9b` available, or a compatible model selected in the Ollama Chat Model node.
- Internet access for the company website enrichment request.

If n8n runs inside Docker, `localhost` from inside the container refers to the container itself. Configure the Ollama base URL so it is reachable from the n8n container/runtime; use the correct host address for your environment.

## Import and configuration

1. Import `ai-lead-engine-error-handler.json` into n8n.
2. Import `ai-lead-engine-main.json` into n8n.
3. Open every Google Sheets node in both workflows. Select your own Google Sheets OAuth2 credential. Replace the `YOUR_GOOGLE_SHEET_ID` placeholder with your own spreadsheet URL in the **Document** field, then choose the appropriate tab in the **Sheet** field.
4. Create the spreadsheet tabs and headers listed in [Google Sheets schema](docs/GOOGLE_SHEETS_SCHEMA.md). The main workflow uses the `Leads` tab; the error workflow uses the `Execution Errors` tab.
5. Open the Gmail nodes and select your own Gmail OAuth2 credential. Customize the email signature placeholders (`YOUR_NAME`, `YOUR_ROLE`, `YOUR_COMPANY`, `YOUR_CITY`, `YOUR_REGION`, and `YOUR_BUSINESS_EMAIL@example.com`).
6. Open the Ollama Chat Model node and configure the Ollama credential / base URL to match your environment. Confirm the selected model is installed and reachable.
7. In the Main workflow settings, assign the imported `AI Lead Engine - Error Handler` as its error workflow.
8. Save both workflows. Test with fictional lead details and a dedicated test spreadsheet before using real inquiries.

### Why the spreadsheet fields show a placeholder

The public exports intentionally do not contain the author's spreadsheet ID or tab IDs. Until you replace `YOUR_GOOGLE_SHEET_ID` with your own spreadsheet URL and select the sheet, n8n may be unable to load the sheet list. This is expected during setup and does not indicate that the workflow logic is broken.

### Spreadsheet nodes to configure

Every Google Sheets node must be connected to the user's own spreadsheet and tab. In the Main workflow, these include the master-register append/update nodes and the draft lookup nodes. In the Error Handler, configure `Save Error to Google Sheets` to use the `Execution Errors` tab.

## Google Sheets tabs

- `Leads` — master lead register used by the Main workflow.
- `Execution Errors` — error log used by the Error Handler workflow.
- Optional reporting tabs: `Hot Leads`, `Warm Leads`, and `Cold Leads`. These can be created as filtered views of the master `Leads` sheet; they are not substitutes for the master tab.

See [docs/GOOGLE_SHEETS_SCHEMA.md](docs/GOOGLE_SHEETS_SCHEMA.md) for the exact column names.

## Local demonstration

This project can be demonstrated locally in n8n. It does not require a public domain or cloud hosting for a recorded portfolio walkthrough. A local form URL such as `http://localhost:5678/...` is accessible only from the local environment unless you separately expose or host the instance.

## Safety and publishing notes

- Never commit OAuth tokens, API keys, passwords, `.env` files, credential exports, or private customer data.
- Use the sanitized JSON files in this repository, not the private exports from your own n8n instance.
- Do not replace placeholders in these repository files with your personal spreadsheet URL or business email. Configure those values inside your own n8n instance after import.
- Use fictional test leads in screenshots and demonstration videos.
- Keep the Gmail action as draft creation for demonstrations; manually review drafts before sending.

## Test coverage demonstrated

The project was manually exercised with Hot, Warm, and Cold sample leads. The tested paths included scoring/classification, saving lead records, Hot/Warm Gmail draft creation, duplicate-draft checks, and the Cold nurture-status update. These are workflow demonstration tests, not a claim of an automated CI test suite.

## License

No license is included. Add a license only after deciding how you want others to use, modify, and redistribute this project.
