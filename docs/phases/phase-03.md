# Phase 3 – Criteria Shell and Observability

## Goals

This is the most important infrastructure phase. By the end of this phase, the application has its complete visual and diagnostic skeleton. Every subsequent phase adds real logic into a framework that is already fully observable and debuggable.

The key principle: **build the instrumentation before building the logic**.

## Deliverables

### Criteria Registry and Stubs
- All BRCA1 v1.2 and BRCA2 v1.2 criteria registered — active and inactive
- Active criteria: return `not_implemented` status (visually distinct)
- Inactive criteria: return `not_applicable` with the correct rationale from the specification
- The UI renders one card per registered criterion automatically (no UI change required when a criterion is later implemented)

### Criteria Cards UI
- One card per criterion, in specification order
- Status badge: Not Implemented / Not Applicable / Applied / Not Applied / Awaiting Data / Error
- Weight badge (shown when criterion is applied)
- One-line summary of result or reason
- Expandable detail panel showing:
  - Specification rule description
  - Input values used (empty at this stage)
  - Data source labels
- Retry button per criterion (wired to event bus, no-op until Phase 4)

### Information Buttons (ℹ)
- Every criterion card has an (ℹ) button
- Opens a panel with:
  - Plain-language explanation of what the criterion measures
  - Why it is active or inactive for this gene/version
  - Which section of the specification it corresponds to
- All text sourced from i18n translation files

### Session Logger
- `SessionLogger` fully implemented in `src/lib/logger/`
- Injected into `EvaluationContext`
- Logs: spec version, gene, criterion ID, timestamp, level, message, structured data
- All log entries stored in `sessionLogSlice`

### Diagnostic JSON Export
- "Download Diagnostic Report" button visible at all times during/after analysis
- Exports a single JSON file containing:
  - Variant and gene analysed
  - Spec version
  - All criterion results (including `not_implemented` and `not_applicable`)
  - All session log entries
  - All annotation data (empty at this stage)
  - App version and export timestamp
- File can be loaded in the diagnostics viewer to reproduce the session

### Diagnostic Viewer (`#/diagnostics`)
- Accepts a diagnostic JSON file via drag-and-drop or file picker
- Loads state into store in read-only mode
- Renders the full criteria UI as the user saw it
- Shows a structured log panel alongside:
  - Filter by log level (debug / info / warn / error)
  - Filter by criterion ID
  - Free-text search
  - Timestamps relative to analysis start
  - Collapsible structured data objects

### CriteriaOrchestrator
- `src/features/criteria/CriteriaOrchestrator.ts` fully implemented
- Loads all strategies for the selected gene + spec version from registry
- Runs active criteria (stub implementations at this stage)
- Emits `criterion:result` events → updates `criteriaSlice`
- Handles per-criterion errors without failing the whole analysis
- Supports single-criterion retry (re-runs one strategy, updates its result)
- Respects declared criterion dependencies (`dependsOn`)

## What This Phase Enables

After Phase 3 is complete:
- A user can open the app, enter a variant, and see all criteria listed with their status
- They can read the (ℹ) explanations for each criterion
- They can download a diagnostic report
- They can send that report to the developer
- The developer can load it in the diagnostics viewer and see exactly what the user saw, with full logs
- When a criterion is implemented in Phase 4, the full observability stack is already in place

## Acceptance Criteria

- [ ] All BRCA1 and BRCA2 v1.2 criteria appear in the UI
- [ ] Inactive criteria show `not_applicable` with correct rationale
- [ ] Active criteria show `not_implemented` (visually distinct from errors)
- [ ] Each criterion card is expandable
- [ ] Each criterion card has a working (ℹ) button with translated content
- [ ] Diagnostic JSON export downloads correctly and is valid JSON
- [ ] Diagnostic viewer loads the exported file and reproduces the UI
- [ ] Log viewer filters work (level, criterion, text)
- [ ] Build and deploy succeed