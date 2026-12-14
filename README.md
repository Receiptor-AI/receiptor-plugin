# Receiptor AI

Get your receipts and invoices ready for your accountant. Find documents, check expense categories, and prepare a draft monthly pack for review.

Receiptor AI collects and organizes receipts and invoices from connected email accounts, WhatsApp, and uploads. In Claude, Codex, or Cursor, you can check a file you supply for free. Connect your Receiptor account to work with documents already in your workspace.

Ask for what you need in your own words. Your assistant helps you find documents, check unclear details, and prepare files to hand over, with less searching and sorting by hand.

## What you can do

| Task | How it helps |
| --- | --- |
| Check a file without signing in | Read the printed fields on a receipt, find likely duplicates in an invoice CSV, or compare a bank CSV with your receipt list. |
| Find and check saved documents | Look up a receipt or invoice by supplier or date. Check its amount, details, possible duplicates, or whether it was sent to accounting software. |
| Review expense categories | Check how documents are categorized and preview corrections before approving changes. |
| Summarize your documents | See document counts and totals by supplier, category, or month. Your assistant explains limits that affect the totals. |
| Prepare a monthly document pack | Gather a draft spreadsheet, available original files, and questions for your accountant to review. |

## What is in a monthly pack?

- **A spreadsheet** listing the month's documents, totals by currency, and items that need review.
- **A ZIP of available original files**, such as receipts and invoices.
- **A file checklist** showing what was included and which originals could not be retrieved.
- **A handoff note** explaining the scope, gaps, and decisions still needed.

The pack covers documents saved in Receiptor. Your assistant checks for disconnected inboxes and other known gaps, and reports what it could not verify. You or your accountant review the draft and make the accounting decisions.

The monthly pack is currently in testing. Creating its files requires an assistant that can build spreadsheets and download files. Preparing documents is one part of month-end bookkeeping; bank reconciliation and completing the books remain separate tasks.

## Get started

1. Install the plugin in your AI assistant.
2. To try a free check, attach a receipt or CSV and ask what you want to check.
3. To use saved documents, connect your Receiptor account and select your workspace.

> Check the attached invoice CSV for likely duplicates and show me which rows match.

> Prepare September's document pack for my accountant to review.

> Find my receipts from a supplier and check their dates and amounts.

> Check this supplier's expense categories and show me any suggested changes.

> Show this month's document totals by supplier, with each currency separate.

The supplied-file checks work without a Receiptor account. Workspace tools follow your permissions and plan. Ongoing document collection requires a Receiptor AI subscription.

Preparing a pack reads your existing records. Changes to records, saved business guidance, accounting exports, and sharing require your permission and any approvals Receiptor requires.

## What the connected tools can change

The free file checks only read the file you send. When you connect a Receiptor account, the server also offers tools that change your workspace or reach other people and services. Your assistant uses them only when a task needs them, within your Receiptor permissions and plan. Depending on your assistant's settings, it asks you before it runs a tool that changes something. Sending to accounting software, exports, business clean-ups, duplicate fixes and unlinking an accounting export also need your approval in Receiptor.

**Send**

- Send documents to Xero or QuickBooks, or export them as CSV, PDF or ZIP files, to email addresses you name or to connected accounting software (`integrations_send`, `exports_create`, `exports_retry`).
- Email a report to members of your workspace (`notifications_email_report`).
- For recharges, which bill another business for costs you paid on its behalf: create the invoice in QuickBooks and email it, with its list of costs and receipts, to that business (`recharges_create_invoice`, `recharges_send`).

**Delete or remove**

- Archive documents, which you can restore later, and resolve or undo duplicates (`documents_archive`, `documents_resolve_duplicates`, `documents_unlink_duplicate`).
- Permanently delete a business, an automation, a saved view or a mobile scanner (`businesses_delete`, `automations_delete`, `views_delete`, `mobile_scanners_delete`).
- Merge, consolidate or clean up businesses (`businesses_merge`, `businesses_consolidate`, `businesses_clean_up`).
- Delete an email source, which stops monitoring that inbox and disconnects it (`email_sources_delete`).
- Archive saved business guidance, cancel a recharge, or unlink a document from its accounting export (`memories_archive`, `recharges_cancel`, `integrations_unlink_export`).
- Approve a pending request, which runs the action that request describes (`approvals_approve`).

**Change access**

- Start a connection to Google or Microsoft email, Xero, QuickBooks, Google Drive or Dropbox, or reconnect an email account. You sign in with that service yourself (`integrations_connect`, `email_sources_reauthorize`).
- Turn inbox monitoring on or off (`email_sources_enable_monitoring`, `email_sources_disable_monitoring`).
- Turn a mobile scanner on or off, which decides whether documents sent from that phone number are processed (`mobile_scanners_activate`, `mobile_scanners_deactivate`).

No tool adds or removes workspace members or changes their roles.

**Pay**

No tool pays money or changes your Receiptor subscription. The billing tools only read your plan and payment history. A recharge invoice asks another business to pay you; it does not take a payment.

**Other changes**

Tools can also edit document details and expense categories, rename or merge suppliers, save business guidance, create automations and saved views, and update your workspace's business details.

## Your data

Your assistant sends the files you choose to Receiptor’s MCP server at `https://mcp.receiptor.ai`. The spreadsheet checks compare the rows you supply. The receipt reader sends the selected image or PDF to OpenAI for transcription and uses a daily free read.

For workspace tasks, OAuth connects your assistant to the Receiptor account and workspace you authorize.

When you ask for a task, the assistant sends Receiptor the details needed to carry it out. These may include search terms, document IDs, dates, business filters, information you provide, and proposed changes.

Receiptor returns data from your authorized workspace. This may include receipt and invoice details, connected email addresses and inbox status, expense categories, review questions, accounting export status, saved business guidance, and links to original files. Your assistant processes these responses under its provider's data-handling terms.

To build a pack, your assistant downloads originals from the file-storage links Receiptor provides and creates files in its own file environment. These files can contain financial and personal information. You decide whether to share them with your accountant.

The plugin contains instructions and connection settings. It has no bundled programs, automatic scripts, or separate analytics. See [Receiptor's privacy policy](https://receiptor.ai/privacy) for how Receiptor handles your data.

## Help and support

- [Help center](https://help.receiptor.ai)
- [Connection documentation](https://docs.receiptor.ai/api/mcp/introduction)
- [Privacy policy](https://receiptor.ai/privacy)
- [Terms of service](https://receiptor.ai/terms)
- Contact: info@receiptor.ai

<details>
<summary>Technical setup and plugin files</summary>

Source repository: https://github.com/Receiptor-AI/receiptor-plugin

Release/version commands and platform verification: [release guide](https://github.com/Receiptor-AI/receiptor-plugin/blob/main/RELEASING.md). Download tagged host packages from [GitHub Releases](https://github.com/Receiptor-AI/receiptor-plugin/releases/latest). `VERSION` is shared across the Claude, Codex and Cursor source manifests; built packages include their source revision in `references/release-info.json`.

Test locally in Claude Code:

```bash
claude --plugin-dir .
```

Add the plugin marketplace in Codex:

```bash
codex plugin marketplace add Receiptor-AI/receiptor-plugin
```

The package includes Claude, Codex, and Cursor manifests, four skills, shared workspace checks, and Cursor operating rules. The source keeps one shared `mcp.json` connection configuration. The Claude package ships it as `.mcp.json`, which Claude Code loads on its own:

```json
{
  "mcpServers": {
    "receiptor": {
      "type": "http",
      "url": "https://mcp.receiptor.ai"
    }
  }
}
```

Start a supplied-file check directly. For saved records, complete OAuth and use `workspace_get_context` to confirm the active workspace. Use `workspaces_list` and `workspace_switch` to change it.

Skills that access saved records use `references/workspace-checks.md` for the checks each task needs. Tools such as `context_check_readiness`, `email_sources_list`, and `integrations_list` remain available to other MCP clients. Clients that do not load this plugin need the skill instructions supplied separately.

The skills are `document-review`, `categorization-review`, `document-analysis`, and `month-end-document-pack`. Document review also handles supplied files. Workspace workflows use live Receiptor data and follow the service’s authorization and approval requirements.

</details>
