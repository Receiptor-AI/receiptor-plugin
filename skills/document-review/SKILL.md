---
name: document-review
description: Read a supplied receipt, check an invoice CSV for duplicates, or compare a bank statement CSV with a receipt list. Also find saved Receiptor documents by supplier or date and check their amounts, duplicates or export status.
---

# Document review

## Files supplied by the user

Use the connected server’s tool list and input schemas. Start a supplied-file check directly, without calling a workspace tool or asking the user to sign in.

| User request | Tool | How to report the result |
| --- | --- | --- |
| Read one receipt or supplier invoice | `receipts_extract` | Send the supplied JPEG, PNG or PDF as base64. Return the printed fields as a row and leave unknown fields blank. |
| Check invoices for duplicates | `invoices_check_duplicates` | Supply the invoice CSV with one row per document. Identify each likely duplicate by its row and the row it matches. |
| Find statement payments with missing receipts | `statements_check_receipts` | Supply the bank CSV, statement currency and, when available, the receipt CSV. Clarify an ambiguous currency, date or outflow sign. Describe matches and unmatched payments within the supplied files. |

A receipt read sends the file to Receiptor’s AI provider and uses a free read. Use the file the user selected and keep its base64 out of the response. If the host cannot read the attachment, the tool is unavailable, or a limit is reached, report that specific limitation. A statement checked on its own cannot establish which receipts are missing.

## Saved documents

Read [workspace checks](../../references/workspace-checks.md) and apply the access, scope and document-review checks. Check source health only when collection coverage is relevant.

### Search the workspace

1. Call `documents_search` with the user's query and the narrowest practical filters.
2. Use `where.conditions` for typed filters such as `docDate` (`gte`/`lt`), `docType` (`eq`) or merchant (`regex`). Use top-level `exportStatus` for that filter. For a complete register, set `useSearch: false` and paginate with `limit` and `offset`; `totalCount` is the returned page size.
3. For a single document, call `documents_get` or `documents_inspect` using the returned document id.
4. If the user suspects repeated uploads or repeated scans, call `documents_list-duplicates`.
5. For the app's review rules, use `reviewStatus: "needs-review"` in filter-only searches. Read `documents_get.review` for evidence and supported actions. Saved `linkedTo` IDs and proposed relationship repairs are different states.

### Good search patterns

- Merchant or vendor lookups
- Date-bounded searches
- Receipt versus invoice filtering
- Export status review
- Full-field inspection for a single candidate document

### Reporting saved documents

When you summarize results, include:

- document id
- merchant
- amount
- date
- category
- export state when relevant

Do not claim a document is missing details until you have inspected it with `documents_get` or `documents_inspect`.
