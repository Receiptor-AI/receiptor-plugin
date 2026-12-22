---
name: export-follow-up
description: Finds out why receipts, invoices or bills have not reached QuickBooks or Xero, answers the questions holding them back, and checks what is in the books now. Use when someone asks why a document is missing from their accounting software, what is stuck, failed or needs action, or wants to send, retry or confirm an export.
---

# Export follow-up

Help the person get documents into their accounting software correctly. Lead with what is stuck and the one thing they need to decide.

## Before starting

Read [workspace checks](../../references/workspace-checks.md) and apply the access, scope and accounting-export checks. A disconnected QuickBooks or Xero connection sends nothing until it is reconnected, so report that first.

## Find what is stuck

1. Call `exports_list_blockers`. It returns each question once for all the documents it holds back, with the exports to answer through and the field that answers it.
2. Call `exports_list` with `status: "attention"` for exports that failed or have a question of their own. Follow pages with `limit` and `offset`.
3. For one document, call `exports_list` with its `documentId`. No export record means it was never sent: preview it with `integrations_send`, whose preview names what is missing.

Tell the person how many documents each question holds back, largest first, in plain words.

## Pick the right action

| Situation | Tool |
| --- | --- |
| A question with offered answers: account paid from, business, tax rate, supplier, date | `exports_resolve` |
| The cause was fixed outside Receiptor, in the accounting software or on the document | `exports_retry` |
| One document was never sent | `integrations_send` |
| Several documents were never sent, chosen by date or another filter | `exports_create` |
| The document itself is wrong | `documents_update`, then `exports_retry` |

- Offer only the choices the tool returned. Suggest one when the evidence supports it, and say why. Never guess which account paid.
- Answer for a group once: `exports_resolve` with `entityId` accepts up to 50 exports in `ids`. Other answers take one export each.
- Set `remember: true` only when the person wants the same answer every time.

## Make the change

1. Preview first. These tools preview by default and change nothing.
2. Show the person the supplier, date, amount, destination and any warnings from the preview.
3. After a clear yes, run it with `dryRun: false`. If the answer is `approval_required`, nothing has been sent yet. Call `approvals_approve` when that request matches what the person agreed to. If it shows anything different, ask again.
4. Do not send a document again because the first attempt looks slow or failed. A failed or cancelled export can still have created a bill. Check the books first.

## Check what is in the books

- `exports_check_books` reads QuickBooks or Xero now, for up to 20 exports or for one document. Use it to confirm a bill exists and whether it has been paid.
- `exports_timeline` tells what one export did, step by step. Use it to explain a failure.
- An export marked completed records what happened then. It does not prove that the bill is still there.

Report confirmed, queued and still-waiting documents separately. Queued is not sent. If the books could not be read, say so. Do not report the bill as missing.
