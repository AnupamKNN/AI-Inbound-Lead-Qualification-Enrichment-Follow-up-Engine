# Google Sheets schema

Create a spreadsheet with these two required tabs and use the exact header names.

## `Leads` (master register)

Paste this header row into row 1, in this order:

```csv
submitted_at,full_name,work_email,company_website,job_title,estimated_budget,expected_timeline,project_scope,lead_source_type,validation_status,enrichment_status,qualification_total_score,qualification_confidence,lead_classification,lead_priority,qualification_reasoning,company_summary,recommended_angle,personalized_email_draft,missing_information,follow_up_status,gmail_draft_id,gmail_message_id,gmail_thread_id,draft_created_at
```

The Main workflow writes to this tab. The `submitted_at` column is used as the matching column for append-or-update behavior.

## `Execution Errors`

Paste this header row into row 1, in this order:

```csv
error_logged_at,workflow_name,workflow_id,execution_id,execution_url,failed_node,error_name,error_message,execution_mode,retry_of,error_source
```

The Error Handler appends normalized execution failure information to this tab.

## Optional category views

You may create `Hot Leads`, `Warm Leads`, and `Cold Leads` tabs as reporting views of the `Leads` master tab. These are optional and the workflow's source of truth remains `Leads`.
