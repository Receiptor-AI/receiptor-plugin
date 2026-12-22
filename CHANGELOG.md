# Changelog

## 0.3.0

- Add the `export-follow-up` skill: find out why documents have not reached QuickBooks or Xero, answer the questions holding them back, and check what is in the books now.
- Add the `duplicate-cleanup` skill: find documents saved more than once, choose which to keep, and merge or archive the rest after approval.
- Remove phone scanner and saved view changes from the README, because the Receiptor connection no longer offers them. They stay available in the Receiptor app.

## 0.2.5

- Declare in the OpenAI package that the Receiptor connection works both without signing in (the free file tools) and with OAuth (workspace tools), which OpenAI calls "mixed". The Claude and Cursor packages, skills and the Receiptor connection are unchanged.

## 0.2.4

- Declare in the OpenAI package that the Receiptor connection signs in with OAuth. OpenAI refuses new plugins without this. The Claude and Cursor packages, skills and the Receiptor connection are unchanged.

## 0.2.3

- Leave images out of the Claude package. The Claude listing icon is uploaded in the directory portal, and Anthropic's directory refused 0.2.2 for an icon image that the live version does not have. Skills and the Receiptor connection are unchanged.

## 0.2.2

- Skills now name the Receiptor tools by the names the server uses (for example `documents_bulk_edit` and `email_sources_list`). Before, some steps pointed to tool names that no longer exist.
- Declare the Receiptor connection in the Claude package from the manifest's `mcp.json`, as the live version does. Anthropic's directory refused 0.2.1, which moved the same server to `.mcp.json`.
- Keep exactly five positive review test cases for OpenAI's plugin review, which refuses any other number, and check this before each release.

## 0.2.1

- Describe in the README which connected tools can send, delete or change access, and that none can pay. Anthropic's plugin directory refused 0.2.0 without this.
- Ship the Claude listing icon at `.claude-plugin/icon.png` and the Receiptor connection as `.mcp.json`, the layout the directory expects. Skills and the Receiptor connection are unchanged.

## 0.2.0

- Read a receipt, check an invoice CSV for duplicates, or compare a bank statement CSV with a receipt list without signing in. Connect your workspace when you want to use saved documents.

## 0.1.3

- Leave the VERSION file out of the Claude package, because Anthropic's plugin directory refuses files without an accepted type. The plugin manifest still carries the version. Skills and the Receiptor connection are unchanged.

## 0.1.2

- Use a PNG listing icon for Anthropic's plugin directory, which does not accept SVG icons.
- Publish the Claude package to a dedicated branch that contains only the plugin's own files.

## 0.1.1

- Record the plugin version and available source revision in monthly document packs.
- Build Claude, OpenAI and Cursor packages from the same tagged source, with separate preview downloads.
- Keep host versions aligned and reject shipped changes that reuse an existing version.

## 0.1.0

Initial plugin with document search and review, document summaries, category-change previews, and draft monthly document packs. Several early test revisions shared this version; it does not uniquely identify their instructions.
