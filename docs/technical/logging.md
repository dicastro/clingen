# Logging and Diagnostics

## Session Logger

Every analysis session maintains a structured in-memory log, persisted to Zustand (`sessionLogSlice`). The logger is injected into each `CriterionStrategy` via `EvaluationContext`.

### Log Entry Structure

```typescript
interface LogEntry {
  timestamp: string;       // ISO 8601
  level: 'debug' | 'info' | 'warn' | 'error';
  specVersion: string;
  gene: string;
  criterionId?: string;    // Absent for non-criterion entries
  message: string;
  data?: unknown;          // Arbitrary structured data (API responses, scores, etc.)
}
```

### What Is Logged

- Variant input and parse result
- Spec version and gene resolved
- Each API call: URL, parameters, response (or error)
- Cache hit/miss per API call
- Each criterion: start, all inputs used, decision logic, result
- Classification computation: all criteria applied, combination rule, final class
- Any unexpected errors

### Log Levels

- `debug`: Detailed internal state (disabled in production by default; enabled in dev mode)
- `info`: Normal operation milestones
- `warn`: Recoverable issues (API unavailable, falling back to manual)
- `error`: Unexpected failures

## Diagnostic Export

The "Download Diagnostic Report" button exports a JSON file:

```json
{
  "exportedAt": "2024-11-18T12:00:00Z",
  "appVersion": "0.1.0",
  "specVersion": "1.2",
  "gene": "BRCA1",
  "variant": {
    "rawInput": "NM_007294.4:c.181T>G",
    "parsed": { ... }
  },
  "annotation": { ... },
  "criteriaResults": [ ... ],
  "classification": { ... },
  "log": [ ... ]
}
```

## Diagnostic Viewer (`/diagnostics` route)

A developer-facing page that:
1. Accepts a diagnostic JSON file via drag-and-drop or file picker
2. Loads the full state into the store (read-only mode)
3. Renders the classification UI exactly as the user saw it
4. Shows a filterable log panel alongside
5. Can be opened in a separate browser tab while the main app is open

### Log Viewer Features

- Filter by log level
- Filter by criterion ID
- Search by text
- Timestamps relative to analysis start
- Collapsible `data` objects with JSON syntax highlighting

## Development Mode

When `VITE_DEV_MODE=true`:
- `debug` level logs are shown in browser console
- A floating log panel is available in the UI
- `not_implemented` criteria are visually distinct