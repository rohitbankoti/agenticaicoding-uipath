# Mirvac – Hiring Request Email Processor

**Framework:** REFramework (State Machine)  
**Language:** VB.NET | **Target:** Windows | **Studio:** 24.10+

---

## What It Does

1. **Reads emails** from the shared mailbox `abc@mirvac.com` (Inbox) whose subject matches  
   `TEST - Hiring Request Form <Number> <Position>`
2. **Extracts the Form ID** (numeric) from the subject using Regex
3. **Creates an Orchestrator queue item** per email with:
   - `Reference` = Form ID (e.g. `"53"`)
   - `SpecificContent["EmailSubject"]`, `["EmailFrom"]`, `["EmailReceivedDate"]`
4. **Processes each queue item** sequentially:
   - Queries the SharePoint list (`HiringRequestForms`) via REST API for the Form ID
   - Extracts **Requestor** and **Approver** column values
   - **Moves** the email to the `Processed` mailbox folder
5. **Marks the queue item** Successful / Business-Failed / Application-Failed
6. **Sends a summary email** at end of run:
   - ✅ Success: total processed count
   - ⚠ Errors: HTML table with Form ID | Error Type | Error Message | Timestamp
7. **Never stops processing** remaining emails if one item fails — each failure is
   isolated, logged, and reported in the summary

---

## Project Structure

```
Mirvac_HiringRequest_EmailProcessor/
├── Main.xaml                          ← REFramework state machine (entry point)
├── project.json                       ← Project manifest & dependencies
│
├── Framework/
│   ├── InitAllSettings.xaml           ← Loads Config from Orchestrator assets
│   ├── GetTransactionData.xaml        ← Gets next queue item (or Nothing = done)
│   ├── Process.xaml                   ← Per-transaction business logic orchestrator
│   ├── SetTransactionStatus.xaml      ← Marks queue item Success/Fail + logs error row
│   └── CloseAllApplications.xaml     ← Cleanup (headless; no-op for REST-only process)
│
└── Workflows/
    ├── GetAndQueueEmails.xaml         ← Fetches emails + creates queue items
    ├── ExtractFormId.xaml             ← Extracts Form ID via Regex
    ├── SearchSharePoint.xaml          ← SharePoint REST API query (ID,Requestor,Approver)
    ├── MoveEmailToProcessed.xaml      ← Moves email to Processed folder
    └── SendSummaryEmail.xaml          ← Builds and sends HTML summary email
```

---

## First-Time Setup

### 1. Orchestrator Assets (create before first run)

| Asset Name | Type | Value |
|---|---|---|
| `HRProcessor_ExchangeServer` | Text | Exchange server hostname (e.g. `outlook.office365.com`) |
| `HRProcessor_ExchangeCredential` | Credential | Username + Password for `abc@mirvac.com` |
| `HRProcessor_M365TenantId` | Text | Azure AD Directory (tenant) ID |
| `HRProcessor_M365ClientId` | Text | Azure AD App Registration – Application (client) ID |
| `HRProcessor_M365ClientSecret` | Text | Azure AD App Registration – client secret value |

> **Azure AD App Registration** — create one in the Azure portal with:
> - **Application permissions** (not delegated): `Sites.Read.All`
> - Admin consent granted
> - A client secret generated and copied to `HRProcessor_M365ClientSecret`

### 2. Orchestrator Queue

Create a queue named **`HiringRequestQueue`** in Orchestrator.  
Recommended settings:
- **Max # of retries:** 3 (Application errors auto-retry)
- **Unique reference:** No (same Form ID may appear across multiple runs)

### 3. SharePoint Permissions

The Azure AD app registration (`HRProcessor_M365ClientId`) must have:
- **Application permission**: `Sites.Read.All` (Microsoft Graph) — admin-consented
- Site URL: `https://mirvac.sharepoint.com/sites/HR`
- List name: `HiringRequestForms`

Required SharePoint list columns: **ID** (built-in), **Requestor**, **Approver**

> If your Form ID maps to a **custom column** (not the built-in SharePoint ID), open  
> `Workflows\SearchSharePoint.xaml` and change `FilterText` to:  
> `"fields/YourColumnName eq '" & in_FormId & "'"`

### 4. Mailbox – "Processed" Folder

Create a sub-folder named **`Processed`** in the `abc@mirvac.com` Inbox before first run.

### 5. Replace Script Placeholders with UiPath Mail Activities

Three workflows use `InvokeCode` script placeholders for Exchange operations.  
Replace each with the corresponding UiPath.Mail.Activities activity:

| Workflow | Replace InvokeCode with |
|---|---|
| `Workflows/GetAndQueueEmails.xaml` | `GetExchangeMailMessages` (loop + `AddQueueItem`) |
| `Workflows/MoveEmailToProcessed.xaml` | `GetExchangeMailMessages` (filter) + `MoveExchangeMailMessage` |
| `Workflows/SendSummaryEmail.xaml` | `SendExchangeMail` |

**Activity package:** `UiPath.Mail.Activities` ≥ 3.14 (already in `project.json` dependencies)

---

## Configuration Values (InitAllSettings.xaml)

| Config Key | Default / Source | Description |
|---|---|---|
| `QueueName` | `"HiringRequestQueue"` | Orchestrator queue name |
| `MailboxAddress` | `"abc@mirvac.com"` | Shared mailbox to monitor |
| `ProcessedFolder` | `"Processed"` | Mailbox sub-folder for processed emails |
| `EmailSubjectKeyword` | `"TEST - Hiring Request Form"` | Subject filter keyword |
| `SharePointSiteUrl` | Set in code | SharePoint site root URL |
| `SharePointListName` | `"HiringRequestForms"` | Target SP list name |
| `NotificationTo` | `"hr-operations@mirvac.com"` | Summary email recipient(s) |
| `NotificationFrom` | `"abc@mirvac.com"` | Summary email sender |
| `MaxConsecutiveSysExcpt` | `"3"` | REFramework consecutive sys-exception limit |
| `ExchangeServer` | Orchestrator asset | Exchange server hostname |
| `M365TenantId` | Orchestrator asset | Azure AD tenant / directory ID |
| `M365ClientId` | Orchestrator asset | Azure AD app registration client ID |
| `M365ClientSecret` | Orchestrator asset | Azure AD app registration client secret |

---

## REFramework State Machine

```
┌─────────────────────────────────────────────────────────────────────┐
│                         INITIALIZATION                              │
│  - InitAllSettings (load Config)                                    │
│  - GetAndQueueEmails (fetch + queue all matching emails)            │
│              │ Init failed                                          │
│              ▼                          │ Init success              │
│       END PROCESS ◄─────────────────── ┤                           │
│              ▲                          ▼                           │
│              │                 GET TRANSACTION DATA                 │
│              │                 - GetQueueItem                       │
│              │ No more items           │ Item found                 │
│              ├─────────────────────────┤                           │
│              │                         ▼                           │
│              │                 PROCESS TRANSACTION                  │
│              │                 - Process.xaml                       │
│              │                   (SearchSharePoint,                 │
│              │                    MoveEmailToProcessed)             │
│              │                 - SetTransactionStatus               │
│              │                 ▲ Always loop back                   │
│              │─────────────────┘                                   │
│                                                                     │
│       END PROCESS (final)                                           │
│  - CloseAllApplications                                             │
│  - SendSummaryEmail                                                 │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Error Handling Philosophy

| Error Type | Behaviour |
|---|---|
| **Business Rule** (Form ID not in SP) | Queue item → Business Failed; error row added; **processing continues** |
| **Application / System error** | Queue item → Application Failed (eligible for Orchestrator retry); error row added; **processing continues** |
| **Init failure** | Logged; jump straight to End Process (no queue items processed) |
| **End of run** | Single summary email sent — HTML error table if any failures; success message if none |

---

## How to Run

```
uip rpa run "C:\Users\sonal\Documents\Mirvac_HiringRequest_EmailProcessor" --output json
```
