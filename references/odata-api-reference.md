# FileMaker OData API — Reference

## Contents
  - Choosing between OData and the Data API
  - Terminology mapping
  - Base URL and authentication
  - Query options
  - Operations
  - Running scripts
  - Not supported
  - Script step support
  - Error codes
  - When to fetch live

Verified against the live `odata-guide` (57 pages) on **2026-07-25**, FileMaker 26; FileMaker
Server 26.1.1 changes added from Claris's release notes on **2026-12-04**.

FileMaker supports OData at the **intermediate conformance level**, with documented exceptions
(see *Not supported* below). OData needs **no layouts** — it addresses tables directly, unlike
the FileMaker Data API.

---

## Choosing between OData and the Data API

| | OData | FileMaker Data API |
|---|---|---|
| Access model | Tables directly — **no layout required** | Through **layouts**; portals available |
| Best when | Interoperating with other OData sources; transactions needed; replacing ODBC/JDBC | You want FileMaker concepts — layouts, portals |
| Batch / transactions | **Yes** — `$batch`, atomic operation sets | No |
| Schema create/modify/delete | **Yes** | No |
| Client software | None needed | None needed |

Both require a hosted file on FileMaker Server or FileMaker Cloud.

---

## Terminology mapping

| OData term | FileMaker term |
|---|---|
| entity | record |
| entity set | table |
| property | field |
| entity container | a group of fields that isn't necessarily a record (e.g. database name and URL) |
| raw value | a binary value — a string of bytes rather than structured JSON/Atom |

---

## Base URL and authentication

```
https://<host>/fmi/odata/v4/<database-name>/<table-name>
```

`v4` is the OData version and is always `v4`. `<table-name>` accepts either the table name or
the FileMaker Table ID (FMTID).

| Host | Credentials |
|---|---|
| FileMaker Server | A FileMaker file account and password defined in the hosted database |
| FileMaker Cloud | Claris ID account and password |

Header (Server): `Authorization: Basic <base64 of account:password>` — standard HTTP Basic.
FileMaker Cloud additionally supports an OAuth sign-in flow for a database session.

Access must be enabled per file, and the file hosted for OData access.

---

## Query options

| Option | Purpose | Notes |
|---|---|---|
| `$filter` | Filter records by expression; only rows evaluating true are returned | ISO 8601 date/time/timestamp; offsets relative to the **server's** time zone. Quote field names containing spaces or underscores in double quotes. |
| `$select` | Return only named fields | |
| `$expand` | Include related records | `?$expand=Orders`. FMS 26.1.1+: nested `$expand`, and `$count=true` inside it returns related record counts |
| `$orderby` | Sort the result set | |
| `$top` / `$skip` | Page through results — take / omit N | Usable alone or together |
| `$count` | Return the number of records | |
| `$apply` | Aggregation and grouping transformations | FMS 26.1.1+: `$count` in the `aggregate` function, and up to three chained transformations. Ignored in `$crossjoin` before 26.1.1 |

Example: `/fmi/odata/v4/ContactMgmt/Contacts?$filter=Title eq 'Manager' or startswith(Title,'Admin')`

---

## Operations

| Task | Method | Path |
|---|---|---|
| Service document / database names | GET | `/fmi/odata/v4/` |
| Metadata (schema) | GET | `/fmi/odata/v4/<db>/$metadata` |
| List tables | GET | `/fmi/odata/v4/<db>/` |
| Read records | GET | `/fmi/odata/v4/<db>/<table>` |
| Read one record | GET | `/fmi/odata/v4/<db>/<table>(<id>)` |
| Create record | POST | `/fmi/odata/v4/<db>/<table>` |
| Update record | PATCH | `/fmi/odata/v4/<db>/<table>(<id>)` |
| Delete record | DELETE | `/fmi/odata/v4/<db>/<table>(<id>)` |
| Batch | POST | `/fmi/odata/v4/<db>/$batch` |
| Run a script | POST | `/fmi/odata/v4/<db>/Script.<scriptName>` |
| Create / alter / delete table, field, index | POST / PATCH / DELETE | schema endpoints |

**Schema modification** is an OData-only capability: create tables, add fields, create and
delete indexes, delete tables.

---

## Running scripts

POST to the `Script` system table followed by the script name.

- Body must be **completely empty** when the script takes no parameter.
- Otherwise the body contains a single field `scriptParameterValue` — accepts string, number,
  or JSON object.
- `Exit Script`'s text result is returned as `resultParameter`.

```json
{ "scriptResult": { "code": 0, "resultParameter": "Hello World" } }
```

Script names **cannot** contain special characters (`@`, `&`, `/`) or begin with a number.
Only scripts that run without user interaction are supported.

---

## Not supported

**OData intermediate-conformance features absent in FileMaker:**

- `$search` query option
- `lambda` operators `any` and `all`
- canonical functions `fractionalseconds()`, `isof()`, `geo.distance()`, `geo.length()`,
  `geo.intersects()`

**FileMaker features not available to standard OData calls:**

- Data in external ODBC data sources
- Calculation fields that depend on plug-ins, host file-system information
  (e.g. `Get(TemporaryPath)`), plug-in information, or script-trigger information
- Script trigger activation

**Workaround:** these *are* available inside scripts invoked by OData, because those run
server-side with the same semantics as `Perform Script on Server`. Put the logic in a script
and call it.

---

## Script step support

Per-step OData support is not tracked separately — the `Custom Web Publishing` (CWP) column in
`script-steps-catalog.json` covers the web-publishing context, and `DataAPI` covers the Data
API. Of the 218 script steps, **99 are unsupported and 27 partial** under `DataAPI`; **91
unsupported and 27 partial** under `CWP`. Read `platform_exceptions` on the individual step.

**FM 26 change:** `Export Field Contents` is now supported in FileMaker Server, Data API and
OData contexts.

---

## Release notes that matter (FileMaker 2026)

- 26.0.1: `$metadata` includes table and field **comments** and field **AI annotations**.
- 26.0.1: a number field holding `?` now returns `null` (was invalid JSON); text that looks like a timestamp stays text.
- 26.0.2 (Cloud): decimals written through OData are no longer rounded to six significant figures.
- **FileMaker Server 26.1.1 (December 2026):**
  - `$apply`: `$count` in `aggregate`, up to three chained transformations; `groupby` with
    `@count=true` now counts groups (it counted only the first group).
  - `$expand`: nested expands, and `$count=true` for related record counts.
  - **Field display names:** a field's `fm_odata` display name (Advanced Options for Field, FileMaker
    Pro 26.1.1) is used in responses and accepted in requests.
  - **Webhooks:** `Webhook.DeleteAll` deletes every webhook for a database. `Webhook.GetAll` and
    `Webhook.DeleteAll` work while the database is closed, if the credentials match the account that
    created the webhooks; every other webhook call needs the file open. A successful
    `Webhook.Invoke(id)` resets `failedAttempts`, re-enabling a webhook that hit `maxFailedAttempts`.
  - **PATCH fix:** a filtered PATCH updated every matching record even when fewer should change. It
    now honours `Prefer: maxpagesize=<n>` and answers `Preference-Applied: maxpagesize`. On older
    servers, don't rely on a filtered PATCH to limit its own scope.
  - Fixes: `$orderby` in `$crossjoin` failed; POST responses included summary field contents; POST
    rounded decimals to six significant digits (on Server); OData was slow alongside a long-running
    OData call on the same table.

## Error codes

OData and Data API share the REST error range **1700–1715** — see `error-codes.md`. Error **953**
(*Exceeded limit on data the FileMaker Data API and OData can transmit*) indicates the response
payload is too large.

---

## When to fetch live

Fetch the guide when you need a full worked request/response body, webhook option detail,
container upload specifics, or exact `$apply` transformation syntax. Index:
`https://help.claris.com/markdown/en/odata-guide/index.md`
