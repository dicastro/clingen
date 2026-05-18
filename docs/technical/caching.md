# Caching Strategy

## Goals

- Avoid redundant API calls for the same variant
- Persist results across browser sessions (variant classification is deterministic)
- Respect external API rate limits
- Never store patient-identifiable information
- Cache is version-aware: different spec versions use separate cache entries

## Cache Key Format

```
{api}:{gene}:{specVersion}:{variantCanonicalId}
```

Example: `gnomad:BRCA1:1.2:NM_007294.4:c.181T>G`

## Storage Layer

### `localStorage` (primary — persistent across sessions)
- API responses for variant annotation
- Keyed as described above
- Each entry includes: data, timestamp, app version, schema version
- Entries are invalidated if the schema version changes (detected on read)
- Users can clear individual entries (retry button) or all entries (settings)

### In-memory (Zustand store — current session only)
- Already-loaded and parsed API responses
- Avoids repeated `localStorage` reads within a single session

## Cache Scope

| Data | Cached | Storage | Notes |
|------|--------|---------|-------|
| gnomAD allele frequencies | ✅ | localStorage | Per variant + spec version |
| ClinVar classifications | ✅ | localStorage | Per variant |
| VEP annotations | ✅ | localStorage | Per variant |
| SpliceAI scores | ✅ | localStorage | Per variant |
| PubMed references | ✅ | localStorage | Per PMID (not version-specific) |
| BayesDel scores | N/A | Bundled JSON | |
| Table 4 / Table 9 | N/A | Bundled JSON | |
| Classification results | ❌ | Not persisted | Always recomputed |
| User-entered manual data | ❌ | Not persisted | Per-session only |

## Cache Invalidation

- **Schema change**: detected on read via `schemaVersion` field; stale entry discarded
- **Manual refresh**: "Retry" button on any criterion step forces re-fetch and cache update
- **User clear**: Settings page provides "Clear all cached data" action
- **No TTL**: Results are deterministic; a variant's gnomAD frequency does not change unless gnomAD releases a new version

## Version Awareness

The `specVersion` component of the cache key ensures that switching specification versions (via `?specVersion=x.y`) never returns data cached under a different version.

## Privacy

- Cache keys are HGVS variant strings — not patient-identifiable in isolation
- No names, dates, or patient identifiers are ever stored
- All cache data is local to the user's browser