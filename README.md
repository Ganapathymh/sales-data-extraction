# Sales Data Extraction — n8n Workflow

Automated daily sales-activity tracking: pulls every sales team member's email activity via Microsoft Graph, extracts which external clients they communicated with, and appends the results to a shared Excel report.

**Stack:** n8n · Microsoft Graph API (Azure AD + Outlook mail) · Microsoft Excel (OneDrive)

---

## The business problem

A sales manager wants to know: *"Which clients did each salesperson talk to today?"* — without asking anyone to fill in a CRM or send reports. This workflow answers that question automatically, every day, with zero manual input from the sales team.

## How it works

```mermaid
graph LR
    A["⏰ Daily Schedule"] --> B["👥 Get sales team members<br/>(Azure AD group via Graph API)"]
    B --> C["Split into one item<br/>per salesperson"]
    C --> D["📧 Fetch each person's emails<br/>since yesterday (Graph API)"]
    D --> E["Flatten all messages<br/>into one list"]
    E --> F["Deduplicate senders ·<br/>exclude internal domain"]
    F --> G["📊 Append client contacts<br/>to Excel report"]
```

### Step by step

1. **Schedule Trigger** — runs automatically every day
2. **Get Sales Members** — queries an Azure AD group via Microsoft Graph (`/groups/{id}/members`) so the workflow always reflects the current team — no hardcoded list to maintain
3. **Split members** — small Code node fans out to one item per salesperson
4. **Fetch messages** — for each member, `GET /users/{mail}/messages` filtered by `receivedDateTime` (last 24h only)
5. **Flatten** — merges all message arrays into a single list
6. **Dedupe + filter** — JavaScript Set-based deduplication by sender email; internal company addresses and legacy Exchange DNs (`/O=` entries) are excluded, so only **external client contacts** remain
7. **Append to Excel** — writes results to a shared "Sales Activity Report" workbook on OneDrive that the manager already uses

## Engineering details worth noting

- **No hardcoded team list** — team membership lives in Azure AD; HR adds/removes people, the report follows automatically
- **OAuth2 everywhere** — Graph API and Excel access use n8n-managed OAuth2 credentials; no tokens in the workflow
- **Legacy Exchange DN handling** — internal Exchange senders appear as `/O=...` distinguished names rather than email addresses; the dedup logic detects and skips them
- **Incremental by design** — the date filter means each run only processes the last day's messages, keeping runs fast regardless of mailbox size

## Import it yourself

1. Import `sales-data-extraction-workflow.json` into n8n
2. Create an OAuth2 credential for Microsoft Graph (needs `Group.Read.All` + `Mail.Read` application permissions) and a Microsoft Excel credential
3. Replace the placeholders:
   - `YOUR_AZURE_AD_GROUP_ID` — the Azure AD group containing your sales team
   - `YOUR_WORKBOOK_ID` — the target Excel workbook on OneDrive
   - `@yourcompany.com` — your internal email domain (to exclude from client lists)
4. Set the schedule and activate

---

*Running in production daily since November 2025. Sanitized for portfolio use — group IDs, workbook IDs, and company domains replaced with placeholders.*
