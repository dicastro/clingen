# Logging and Diagnostics

## Session Logger

Every analysis session maintains a structured in-memory log stored in the session log slice
of the application state. The logger is injected into each criterion strategy at evaluation time,
so every criterion can log its own steps without coupling to the global store.

## Log Entry Fields

Each log entry records:
- Timestamp (absolute and relative to analysis start)
- Log level (debug, info, warn, error)
- Specification version and gene
- Criterion ID (when the entry relates to a specific criterion)
- Category (e.g. parse, api:gnomad, criterion:PVS1, classification)
- A human-readable message
- Optional structured data (API response, input values, decision steps, error details)

## What Is Logged

**Variant parsing**: input received, how it was interpreted, any normalisation applied
(e.g. conversion from genomic to coding notation), the resolved spec version and its source.

**API calls**: for each external API call — the URL and parameters, whether the result
came from cache or was freshly fetched, the full response data or error received.

**Criterion evaluation**: for each criterion — the start of evaluation, every input value used,
each condition checked in the decision logic and its outcome, the final result and weight.

**Classification**: which criteria contributed, which combination rule was checked and applied,
the final class, the points-based score, and whether any conflicting evidence was found.

**Errors**: unexpected exceptions with enough context to identify the source.

## Log Levels

| Level | Used for |
|-------|---------|
| `debug` | Detailed decision steps within criteria; disabled in production by default |
| `info` | Normal operation milestones: API responses, criterion results, classification |
| `warn` | Recoverable issues: API unavailable, falling back to manual entry |
| `error` | Unexpected failures that require investigation |

In production, `debug` entries are recorded in memory but not shown in the UI by default.
They are included in the diagnostic export so the developer always has full detail.

## Diagnostic Export

The "Download Diagnostic Report" button exports a single JSON file at any point during or
after analysis. The file contains:

- Export timestamp, application version, gene, spec version, spec version source
- The variant as entered and as parsed/normalised
- All annotation data retrieved (or errors), including full API responses
- All criterion results with full detail: inputs used, decision path, spec reference, data source
- The classification result with the combination rule applied
- The complete session log

This file is the primary support mechanism. Users experiencing unexpected results send this
file to the developer, who loads it in the diagnostic viewer.

The file contains no patient-identifiable information.
HGVS variant strings used as identifiers are not patient-identifiable in isolation.

## Diagnostic Viewer (`#/diagnostics`)

A dedicated page for developer and support use:

- Accepts a diagnostic JSON file by drag-and-drop or file picker
- Loads the complete session state in read-only mode
- Renders the criteria UI identically to what the user saw
- Shows a structured log panel in a split view alongside

Log panel capabilities:
- Filter by level (all / info and above / warn and above / errors only)
- Filter by criterion ID (dropdown of criteria present in the log)
- Free-text search across all messages and structured data
- Time display relative to analysis start, with absolute timestamp on hover
- Structured data objects shown collapsed by default and expandable

The viewer can be opened in a separate browser tab from the main application.

## Development Mode

When running locally with the development flag enabled:
- All log levels including debug are written to the browser console
- A floating log panel is available on the classification page without needing to export a file
- Criteria with status `not_implemented` are shown with visually distinct styling
- The full application state is accessible from the browser developer tools console