---
name: duplicate-cleanup
description: Finds receipts, invoices and bills saved more than once in Receiptor AI, helps decide which copy to keep, and merges or archives the rest after approval. Use when someone asks to find, merge, archive or clean up duplicates, or to undo documents wrongly marked as duplicates. For a CSV file of invoices, use document review instead.
---

# Duplicate clean-up

Remove real copies without losing a real purchase. When it is unclear whether two documents are copies, keep both and ask.

## Before starting

Read [workspace checks](../../references/workspace-checks.md) and apply the access and scope checks. Confirm whether the person wants a report or a clean-up. A request to look for duplicates does not authorize merging them.

## Find the groups

1. `documents_list_duplicates` returns groups already marked as duplicates. Follow pages with `limit` and `offset`.
2. `documents_scan_duplicates` looks for likely groups not marked yet. These are suggestions. It reads up to 500 documents at a time. In a larger workspace, set `docDateFrom` and `docDateTo` to scan one period at a time, and say which periods were covered. Undated documents and copies dated in different periods are missed.

## Decide what is a copy

Compare documents with `documents_get_many`. Open the original with `documents_inspect` when the saved details do not settle it.

- **A copy:** the same supplier, document number, date, currency and total.
- **Not a copy:** an invoice and the receipt that paid it. They describe one purchase and belong linked, not merged.
- **Not a copy:** a recurring charge with the same amount in a different period, or two purchases with different document numbers.
- **Ask:** the same amount and date with no document number on either.

Check whether a copy was already sent to QuickBooks or Xero, using `exports_list` with its `documentId`. Archiving in Receiptor does not remove a bill from the books. Tell the person before they decide.

## Clean up

1. Preview each group with `documents_resolve_duplicates`. Without `masterId`, it recommends which document to keep. Preview again with the chosen `masterId`, because the details copied onto the kept document depend on it. Preview amounts are in minor units: 1250 means 12.50 in dollars.
2. Show the groups together in one short table: supplier, date, amount, the document kept, the ones archived, and any warning. Let the person leave out any group.
3. After a clear yes, run each agreed group with `dryRun: false` and its `masterId`. If the answer is `approval_required`, call `approvals_approve` when the request matches what the person agreed to.
4. If the tool refuses because documents changed, preview that group again and show what is different.

To remove unwanted documents that are not copies, call `documents_archive` once with up to 50 `ids`. One call needs one approval; separate calls need one each.

## Undo

- `documents_unlink_duplicate` takes a document out of a duplicate group.
- `documents_unlink_related` separates two linked documents, such as an invoice and a receipt.
- `documents_unarchive` restores an archived document.

Finish with counts: groups merged, documents archived, groups left for the person, and anything that failed.
