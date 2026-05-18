# Application Features

## Core Workflow

### Variant Entry
- Single text field accepting HGVS notation (coding DNA level: `c.` notation preferred)
- Gene selector dropdown; drives which VCEP specification is applied
- Specification version displayed alongside gene selection
- Optional: query parameter `?specVersion=x.y` to override the active specification version (intended for development and testing)
- Analysis triggered by a single button; results appear progressively as each criterion is evaluated

### Progressive Criteria Evaluation
- Each evidence criterion is evaluated as an independent step
- Results appear on screen as soon as each step completes (not all-or-nothing)
- Each step shows:
  - Criterion identifier and name (e.g. "PM2_Supporting")
  - Result: Applied / Not Applied / Not Applicable / Error / Awaiting data
  - Brief summary of why the result was reached
  - Expandable detail panel with full reasoning and data sources
  - Individual retry button if the step failed or used an external API

### Classification Result
- Final ACMG/AMP class displayed prominently (1–5 with label)
- Combination rules applied shown explicitly
- Alternative classification shown if points-based approach (Tavtigian 2020) differs from rule-based approach
- Conflicting evidence flagged with a visual warning

## Data and Transparency

### Criterion Detail View
Each criterion step can be expanded to show:
- The exact rule being applied (with reference to specification section)
- All input values used (scores, frequencies, domain coordinates)
- Data source for each input (API response, static table, user entry)
- Raw API response available for inspection
- Timestamp of data retrieval

### Information Buttons
Throughout the interface, (ℹ) buttons open explanatory panels describing:
- What the criterion measures
- Why it is active or inactive for this gene
- The biological rationale (in plain language)
- The specification section it corresponds to

### Specification Documents
The original specification documents (PDF) are available for download directly from the application.

## Diagnostics and Support

### Session Logging
- All analysis steps, API calls, inputs, outputs, and errors are logged in structured format
- Logs include: specification version, gene, criterion ID, timestamps, API responses, error details

### Diagnostic Export
- A "Download Diagnostic Report" button exports a single file containing:
  - The variant and gene analysed
  - All criterion results with full detail
  - All API responses (raw)
  - All log entries for the session
- Format: JSON (human-readable, structured)
- The developer can load this file in the application to reproduce the exact session state

### Developer Diagnostic View
- A dedicated route (`/diagnostics`) accepts a diagnostic file and renders:
  - The full analysis as seen by the user
  - A structured log viewer alongside
  - Filterable by criterion, log level, and time

## Internationalisation

- Full UI available in multiple languages (initially: English, Spanish)
- Language selector in application header
- Exported PDF reports generated in the selected language
- Specification summary content translated; raw specification documents remain in English

## Caching

- API results are cached permanently in browser `localStorage`, keyed by variant + gene + specification version
- Cache entries are shown with a timestamp in the criterion detail view
- Users can force a refresh of any individual step or all steps
- Cache is specific to the specification version: changing version does not return stale data

## Export

- PDF export of the full classification report
- JSON export of the structured result (machine-readable)
- Report includes: variant, gene, specification version, date, all criteria applied, classification, combination rules used

## Multi-Gene and Multi-Version Support

- Gene selector shows all genes with an implemented specification
- Specification version shown for selected gene
- Developer/testing mode: `?specVersion=x.y` URL parameter selects an alternative version
- All data, cache, and logs are version-aware