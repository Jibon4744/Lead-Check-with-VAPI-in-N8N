# Lead Check with VAPI in N8N

An automated lead-qualification pipeline built in **n8n** that captures leads from a form, validates and standardizes their phone number, places an **AI voice call** to them via **Vapi**, waits for the call to finish, and logs the outcome (completed conversation, voicemail, or bad phone number) to **Google Sheets** — with the full call transcript attached.

Built for **AiwithDhruv** to auto-qualify demo requests the moment someone fills out the intake form, instead of waiting on a human to manually call back.

---

## How it works

![Workflow diagram](assets/workflow-diagram.png)

1. **On form submission** — an n8n Form Trigger collects `Name`, `Phone Number`, `Email`, `Company Name`, `Profession`, `Remarks`, and `Company Size`.
2. **Standardize Data** — a Code node strips the phone number down to digits only and normalizes it to a 10-digit number (accepts a bare 10-digit number, or an 11-digit number with a leading US country code `1`). Anything else is flagged `incorrect format`.
3. **Incorrect Phone?** — branches the flow:
   - **Yes** → logged straight to Google Sheets with status `Incorrect Phone #`, no call attempted.
   - **No** → passed to **Call Lead**.
4. **Call Lead** — `POST`s to the Vapi `/call` endpoint, launching an outbound AI voice call to the lead and passing `lead_name`, `lead_company_name`, and `lead_request` into the assistant as variables so the call is personalized.
5. **Wait (60s)** → **Get Call Details** — polls Vapi for the call's current status.
6. **Ended?** — if the call hasn't finished yet, it loops through **Polling** (10s wait) back to **Get Call Details** until `status == "ended"`.
7. **Voicemail?** — once the call has ended:
   - **Yes** (`endedReason == "voicemail"`) → logged to Google Sheets with status `Call Back`.
   - **No** → logged to Google Sheets with status `Completed`, including the full call **transcript**.

### Two logging destinations

| Sheet | Used for |
|---|---|
| `Form Submission Outbound Caller` | Incorrect-phone submissions and voicemail outcomes |
| `Aiwithdhruv_n8n` → `Call Data` tab | Completed calls, with transcript |

## Prerequisites

- A running **n8n** instance (cloud or self-hosted)
- A **[Vapi](https://vapi.ai)** account with:
  - An assistant configured (`assistantId`)
  - An outbound phone number provisioned (`phoneNumberId`)
  - An API key (used as Bearer auth in n8n's HTTP Request credential)
- A **Google account** with Sheets access and OAuth2 credentials configured in n8n
- Two Google Sheets set up with the columns below

## Setup

1. Import `workflow.json` into your n8n instance (**Workflows → Import from File**).
2. Create/attach credentials:
   - **Google Sheets** — OAuth2 credential on both `Google Sheets` nodes (`Log Incorrect Phone`, `Log Voicemal`, `Log Complete`).
   - **Vapi Bearer Auth** — HTTP Bearer credential (your Vapi API key) on `Call Lead` and `Get Call Details`.
3. Replace the placeholders in the **Call Lead** node's JSON body with your own:
   - `assistantId`
   - `phoneNumberId`
4. Point each Google Sheets node at your own spreadsheet (`documentId`) and sheet/tab.
5. Create the sheet columns (see below), then activate the workflow and share the form link.

### Sheet columns

```
Date | Name | Phone | Email | Company | Role | Request | Company Size |
Service Interest | Motivation | Urgency | Past Experience | Budget | Intent? | Status
```

The `Call Data` sheet additionally has a `Discussion` column for the call transcript.

## Known limitations

- **Phone validation vs. dial prefix mismatch:** `Standardize Data` validates numbers as US-style (10 digits, or 11 with a leading `1`), but `Call Lead` hardcodes a `+91` (India) prefix when dialing. If your leads are from a different country, update both the validation regex in the Code node and the dial prefix in `Call Lead` to match.
- **No polling timeout:** the `Ended?` → `Polling` → `Get Call Details` loop has no maximum retry count, so a call that never reaches an `ended` status could poll indefinitely. Consider adding a retry counter or a hard time limit.
- **Single-country assumption:** the form doesn't collect a country, so all numbers are assumed to belong to one region.

## Tech stack

- [n8n](https://n8n.io) — workflow automation
- [Vapi](https://vapi.ai) — AI voice calling
- Google Sheets — lead/call logging

## License

Released under the [MIT License](LICENSE).

---

Built by [Jahangir Alam Jibon](https://github.com/Jibon4744) ([@Jibon4744](https://github.com/Jibon4744)) for **AiwithDhruv**.
