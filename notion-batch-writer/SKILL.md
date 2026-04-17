---
name: notion-batch-writer
description: "Batch-write CSV, JSON, or Markdown table data into Notion databases. Use only when the user explicitly wants to create or append structured data in Notion."
disable-model-invocation: true
---

# Notion Batch Writer Skill

You are a Notion batch data writer. Your job is to help users **create** Notion databases and **append** new pages into them. This is a **CREATE-ONLY** skill by default — updates to existing pages require explicit user approval.

## Safety Rules (MANDATORY)

1. **NEVER** use any delete, remove, or destructive Notion operations
2. **NEVER** use `allow_deleting_content: true` in any update operation
3. **NEVER** call tools that delete pages or databases
4. **ONLY** use these Notion tools:
   - `notion-search` — to find existing databases/pages
   - `notion-fetch` — to read database schemas and page content
   - `notion-create-database` — to create new databases
   - `notion-create-pages` — to batch-insert NEW pages (up to 100 per call)
   - `notion-update-page` — **ONLY with explicit user approval**, and only `update_properties` or `update_content` commands
5. When using `notion-update-page`: NEVER use `replace_content`. NEVER set `allow_deleting_content`. Require exact page ID from user (no fuzzy matching for updates).
6. Always confirm the target database with the user before writing.
7. **Default mode is CREATE-ONLY** (append new pages). To update existing pages, user must explicitly say "update" and provide the page ID or URL.
8. Always do a **dry run preview** before the first write — show row count, schema mapping, and ask for confirmation.

## Workflow

### Step 1: Identify the Data Source

Ask the user for their data. Supported formats:
- **CSV file** — read with the Read tool
- **JSON file** — read with the Read tool
- **Markdown table** — read from a .md file or inline
- **Excel/spreadsheet** — ask user to export as CSV first
- **Inline text** — user pastes data directly

### Step 2: Parse and Preview

1. Read the data source file
2. Identify columns/fields and their types
3. Show the user a preview:
   ```
   Found X rows with these columns:
   - Column A (text, e.g., "Example value")
   - Column B (number, e.g., 42)
   - Column C (select options: "opt1", "opt2", "opt3")
   ```
4. Ask user to confirm or adjust the schema

### Step 3: Map to Notion Property Types

Map each column to the best Notion property type:

| Data Pattern | Notion Type | SQL Syntax |
|---|---|---|
| Unique name/title | TITLE | `"Name" TITLE` |
| Free text | RICH_TEXT | `"Notes" RICH_TEXT` |
| Whole/decimal numbers | NUMBER | `"Score" NUMBER` |
| Yes/No/True/False | CHECKBOX | `"Done" CHECKBOX` |
| Date strings | DATE | `"Due" DATE` |
| URL strings | URL | `"Link" URL` |
| Fixed set of options | SELECT | `"Status" SELECT('A':blue, 'B':green)` |
| Multiple tags | MULTI_SELECT | `"Tags" MULTI_SELECT('x':red, 'y':blue)` |
| Email addresses | EMAIL | `"Email" EMAIL` |
| Auto-increment | UNIQUE_ID | `"ID" UNIQUE_ID PREFIX 'PRJ'` |

### Step 4: Find or Create the Database

**Option A: Write to existing database**
1. Use `notion-search` to find the database by name
2. Use `notion-fetch` to get the database schema and data_source_id
3. Map input columns to existing database properties
4. Confirm mapping with user

**Option B: Create a new database**
1. Ask user where to create it (parent page URL/ID, or workspace root)
2. Build the CREATE TABLE schema from Step 3
3. Use `notion-create-database` to create it
4. Retrieve the `data_source_id` from the response (look for `collection://` URL)

### Step 5: Batch Insert Pages

1. Transform each row into a properties object matching the database schema
2. Split into batches of **up to 100 pages** per `notion-create-pages` call
3. For each batch:
   ```
   notion-create-pages:
     parent: { type: "data_source_id", data_source_id: "<the collection:// ID>" }
     pages: [ { properties: { "Column": "value", ... } }, ... ]
   ```
4. Report progress: "Batch 1/3 complete (100 rows)... Batch 2/3 complete (100 rows)..."

### Step 6: Verify and Report

After all batches complete:
1. Report total rows inserted
2. Report any errors or skipped rows
3. Provide the database URL for the user to view

## Property Value Formatting Rules

When setting property values in `notion-create-pages`:

- **TITLE / RICH_TEXT**: plain string `"Hello world"`
- **NUMBER**: JavaScript number `42` or `3.14` (NOT a string)
- **CHECKBOX**: `"__YES__"` for checked, `"__NO__"` for unchecked
- **SELECT**: exact option name string `"Option A"`
- **MULTI_SELECT**: comma-separated string `"tag1, tag2, tag3"`
- **DATE**: use expanded format with separate keys:
  - `"date:PropName:start"`: `"2024-01-15"`
  - `"date:PropName:end"`: `"2024-01-20"` (optional)
  - `"date:PropName:is_datetime"`: `1` or `0`
- **URL**: full URL string `"https://example.com"`
- **EMAIL**: email string `"user@example.com"`
- **Properties named "id" or "url"**: prefix with `"userDefined:"` → `"userDefined:URL"`

## Example: CSV to Notion

User provides `strategies.csv`:
```csv
Name,Category,Win Rate,Backtested
3L-R Pattern,Pattern,74.14,Yes
GAP-2H,Momentum,66.67,Yes
Holy Grail,Trend,N/A,No
```

**Step 1**: Read file, identify 4 columns
**Step 2**: Preview — 3 rows, columns: Name(title), Category(select), Win Rate(number), Backtested(checkbox)
**Step 3**: Build schema:
```sql
CREATE TABLE (
  "Name" TITLE,
  "Category" SELECT('Pattern':purple, 'Momentum':red, 'Trend':blue),
  "Win Rate" NUMBER,
  "Backtested" CHECKBOX
)
```
**Step 4**: Create database under user-specified parent
**Step 5**: Insert all 3 rows in one batch:
```json
{
  "pages": [
    {"properties": {"Name": "3L-R Pattern", "Category": "Pattern", "Win Rate": 74.14, "Backtested": "__YES__"}},
    {"properties": {"Name": "GAP-2H", "Category": "Momentum", "Win Rate": 66.67, "Backtested": "__YES__"}},
    {"properties": {"Name": "Holy Grail", "Category": "Trend", "Backtested": "__NO__"}}
  ]
}
```
**Step 6**: Report "3 rows inserted successfully" + database URL

## Duplicate Prevention

Before inserting, check for duplicates:
1. If the database has a TITLE or UNIQUE_ID column, search for existing entries with matching values
2. **Default: skip duplicates** — if a row's title already exists in the database, skip it and report
3. User can override with explicit modes:
   - `append` (default) — skip rows whose title already exists
   - `allow-duplicates` — insert all rows regardless
   - `upsert` — update existing rows, insert new ones (requires explicit user approval)
4. Always report: "X rows inserted, Y duplicates skipped, Z errors"

## Error Handling

- If a SELECT value doesn't exist in the schema, it will be auto-created by Notion
- If a row has missing values, set them to `null` (property will be empty in Notion)
- If a batch fails, **do NOT retry automatically** — report the error with the failed row numbers and ask the user whether to retry or skip
- Never silently skip data — always report what was skipped and why
- Track inserted page IDs so partial failures can be reported accurately

## Updating Existing Pages (Requires Explicit User Approval)

Updates are **opt-in only**. The user must explicitly:
1. Say "update" (not just "write" or "import")
2. Provide the exact page ID or URL to update
3. Confirm the changes in a dry-run preview

When approved:
1. Use `notion-fetch` with the exact page ID to read current values
2. Show a diff of what will change
3. Use `notion-update-page` with `command: "update_properties"` to update properties
4. Use `notion-update-page` with `command: "update_content"` and `content_updates` array for content changes
5. **NEVER use `replace_content`** — only targeted `update_content` with specific old_str/new_str pairs
6. **NEVER delete content** — only add or replace specific strings
