# FileMaker 26.1: what changed for developers

FileMaker 26.1 is the current public release: FileMaker Pro 26.1.1 (build 26.1.1.54, November
2026) and FileMaker Server 26.1.1 (December 2026), checked 2026-12-04 against Claris's release
notes. FileMaker Pro **26.1.2** is Claris's **Developer Preview of FileMaker Pro with the
Agentic Development Kit (ADK)**: a public, standalone install that runs beside other copies and
expires in February 2027. Use it for agentic development; don't make a shipped solution depend
on it. FileMaker Cloud 26.1 is due mid-December 2026.

This page covers the developer-facing changes. New functions and script steps are in the two
catalogs; this page adds the features that aren't a function or a step, and where each works.
Claris's Help has caught up on the new functions and steps but not on every changed step (Go to
Related Record's page still predates 26.1): where an answer depends on exact option names, say
which source it comes from.

## Contents
- New functions and script steps
- Changed script steps and functions
- Value lists, buttons and fields
- Layouts, import and export
- Field display names
- Self-documenting solutions and developer access
- Save a Copy as XML
- Where the changes work (WebDirect and FileMaker Go)
- FileMaker Server and OData
- Fixes worth knowing
- What 26.1 means for agentic development

## New functions and script steps

| Item | Kind | Catalog |
|---|---|---|
| `Get(SortOrder)` | function | `function-catalog.json` |
| `GetToolDefinitions` | AI function | `function-catalog.json` |
| `Set Variable by Name` | script step | `script-steps-catalog.json` |
| `Replace Field Contents by Name` | script step | `script-steps-catalog.json` |

All four have Claris Help pages. `GetToolDefinitions` was called `CreateToolDefinitions`, with
a `Custom` provider, in early 26.1 material; the released function takes OpenAI, Anthropic,
Cohere or Google. The 26.1.1 engine still runs the old name, but write `GetToolDefinitions`.

The by-name steps and Go to Related Record by calculation are the release's main theme: a
script decides at runtime which variable to set, which field to change and which related table
to go to, instead of branching or duplicating steps.

## Changed script steps and functions

- **Go to Related Record:** "Table by Calculation" picks the source table occurrence from a
  calculation; the record then shows on the current layout or a layout named by calculation.
- **Show Custom Dialog:** a **Close after (seconds)** option closes the dialog by itself, and a
  dialog can have no buttons; `Get ( LastMessageChoice )` then returns 0. Useful for brief
  status messages, including on FileMaker Go.
- **Configure Persistent Data:** a Value calculation that returns only `Char ( 9249 )` deletes
  the entry, so one step can set or delete.
- **Save a Copy as Add-on Package** runs in scripts run by FileMaker Server 26.1.1 and saves to
  the CreatedAddons folder in the host's Documents folder. Installing still happens in Pro.
- **Insert Embedding, Insert Embedding in Found Set, Perform Semantic Find:** with Google's
  gemini-embedding-2, image embeddings work for AVIF, BMP, GIF, HEIC, JPEG, PNG and WebP under
  100 MB, and Parameters accepts `task_type` (or `taskType`).
- **Perform Find by Natural Language:** documented Get modes (Found Set, Found Set as JSON, Find
  Request as JSON), a prompt template, and a Parameters JSON that accepts `CURLOPT_TIMEOUT` and
  `context_prompt`.
- **`Get(InstalledFMPluginsAsJSON)`** adds `environment.pluginpath`, the plug-in folder in
  FileMaker path format.

## Value lists, buttons and fields

- **Calculated value lists:** Edit Value List → **Use calculated value list**. The calculation
  returns either return-separated values, or JSON in this shape:

  ```json
  { "ValueList" : { "values" : [ { "display" : "Small", "enterSecond" : "S" } ] } }
  ```

  Each element needs `display` and may add one second key:

  | Second key | List shows | Field stores |
  |---|---|---|
  | none | display | display |
  | `displaySecond` | display and displaySecond | display |
  | `enterSecond` | display | enterSecond |
  | `displayAndEnterSecond` | display and displayAndEnterSecond | displayAndEnterSecond |

  Use the same second key in every element: if they differ, the second key in the last element
  that has one decides how the whole list displays and enters values. Build the JSON with
  `JSONSetElement` and `values[+]` / `values[:]` paths.
- **Calculated button icons:** Button Setup and Button Bar Setup take **Calculated icon**, a
  calculation returning SVG text in FileMaker's supported grammar. Layout mode shows a
  placeholder; invalid SVG shows a warning icon.
- **Single checkbox without a value:** a checkbox set tied to a value list can show one
  unlabelled checkbox. With two or more values, checking stores the first and unchecking stores
  the second; with one value, checking stores it and unchecking clears the field.
- **Clipped-content indicator:** an edit box can show three dots when its content doesn't fit.
- **Portal new-record row at the top:** Portal Setup can place the blank row for a new record
  above the existing rows, keeping the sort (only when the relationship allows creation).
- **AVIF images** can be inserted into container fields.

## Layouts, import and export

- **Layout Setup → Show alerts when field isn't modifiable or no records are present:** clear it
  to suppress those alerts. On by default in new files, **off in existing files** after upgrade.
- **Edit > Paste in Place** (Shift-Command-V, Ctrl+Shift+Alt+V) pastes layout objects at their
  original position.
- Specify Field replaces "Create label" with four label-position buttons; Pro remembers the
  choice per file. New conditional formatting conditions default to **Formula is**.
- **Import:** with Update or Replace, **Preserve target field data if source field is empty**
  keeps existing data where the source is blank.
- **Export:** "Use field names as column names in first row" moved to Specify Field Order for
  Export and now covers CSV as well as Excel.

## Field display names

In Advanced Options for Field, **Customize field display names** takes JSON keys per feature:

| Key | Effect |
|---|---|
| `fm_import` | Name shown in Specify Import Order |
| `fm_sql` | Name shown in SQL column headings, and **usable in place of the field name in queries, including ExecuteSQL** |
| `fm_odata` | Name used in OData responses and accepted in OData requests |
| `fm_export`, `fm_sort` set to `JSONNull` | Hide the field in Specify Field Order for Export / Sort Records |
| `fm_common` set to `JSONNull` | Hide it in both, unless a feature-specific key is also set |

Sort, Export and Modify Table View have a right-click **Show Field Display Names / Show Field
Names** toggle. Remember the existing gotcha: once any field in a table is annotated, only
annotated fields appear in that table's generated DDL.

## Self-documenting solutions and developer access

- **Custom function descriptions:** a custom function and each parameter can carry a
  description, shown in Specify Calculation. Write them: `GetToolDefinitions` turns them into
  the tool descriptions an AI model sees.
- The privilege **"Manage database, data sources, containers, and custom functions" is now
  "Manage database as a developer"**. Accounts with it can use the Data Viewer when no script is
  running, and can authenticate in the Script Debugger and Data Viewer (before, that needed
  Full Access).
- **Script Workspace Go to Line:** Edit > Go to Line, Command-L / Ctrl+L.
- Relationships graph: Control + scroll zooms on the pointer. Command-K / Ctrl+K also closes Open
  Quickly.
- Import.log records pasted custom menus, menu sets, menu items and layout objects, including
  renames and missing references.

## Save a Copy as XML

The XML now keeps layout view settings (WindowState in Metadata), Kiosk mode, the default layout
and the open-to-layout setting, and table views (row height, grid, sort, summary parts, break
fields, top navigation). Images in layout object styles are referenced from LibraryCatalog
rather than embedded, unless each object's binary data is saved under its node; theme images
are still embedded. Summary.xml's `FMPReport` type is `XMLv2_Summary`. The step's default JSON
options build `catalogs_included` with `List`.

## Where the changes work (WebDirect and FileMaker Go)

- `Set Variable by Name` works on all seven products. `Replace Field Contents by Name` is Yes in
  Pro and Partial everywhere else, like Replace Field Contents.
- Go to Related Record by calculation works in WebDirect in the same release as the desktop.
- The single unlabelled checkbox works in WebDirect.
- The clipped-content indicator works on the desktop, WebDirect and FileMaker Go; WebDirect
  26.1.1 also shows a field expander and indicator for fields that expand.
- Self-closing custom dialogs work on FileMaker Go; WebDirect custom dialogs now scroll when
  the content is too long.
- Claris certified WebDirect against WCAG 2.2 Level AA, for WebDirect in FileMaker Server
  26.0.2 and later. Use that exact wording; it isn't "fully compliant".

## FileMaker Server and OData

FileMaker Server 26.1.1 (December 2026):

- Standby Server can switch over automatically when the primary's Database Server quits or the
  primary becomes unreachable (a virtual IP follows the primary; Windows uses a failover
  cluster), and keeps its own host name.
- SSL certificates import without a restart, except the first move from the self-signed
  certificate to a custom one. Let's Encrypt can validate by DNS (wildcards, no port 80).
- SMTP settings export and import; schedules can recur monthly, be grouped, and be cancelled by
  ID; remote backup settings are in the Admin API; restored files can be renamed in Admin
  Console; remote backups can leave out externally stored container data.
- Server in Docker can listen on unprivileged ports and run as a non-root user.
- **OData:** `$count` inside `$apply` aggregate, up to three chained `$apply` transformations,
  nested `$expand`, `$count=true` for related record counts, display names (`fm_odata`) in and
  out, `Webhook.DeleteAll`. Details in `odata-api-reference.md`.

For Server administration beyond this, use Claris's Server documentation; it's outside this
skill.

## Fixes worth knowing

- **Go to List of Records** now sorts records in the order of the record IDs given.
- **`Get(WindowZoomLevel)`** could return 1% below the actual zoom; fixed.
- A pasted Perform Find whose table or fields didn't exist lost its criteria without being
  flagged by Check for Problems; fixed.
- Pasting a step with an external file reference into the file it referenced created a data
  source pointing at itself; fixed.
- Installing an add-on could reverse the comparison operators (>, ≥, <, ≤) in its relationships,
  or leave an uneditable table occurrence; fixed.
- Generate Response from Model with Gemini returned an empty response when a second tool call
  was needed; fixed.
- FileMaker Pro now blocks uploading a file to a host when its name contains a period, slash or
  similar character.
- macOS: web viewer downloads now ask permission and get the quarantine attribute.

## What 26.1 means for agentic development

ADK works with FileMaker Pro 26.1 or later, and files hosted on FileMaker Server need 26.1.1 or
later. Claris ships ADK with the FileMaker Pro 26.1.2 Developer Preview, but any 26.1 copy works.
Self-documenting schema (display names, annotations, custom function descriptions) is also the
context an agent reads, so it pays twice. How this skill works alongside ADK is in SKILL.md,
under Mode.
