# Application Limitations

## Classification Limitations

- This tool implements published VCEP specifications at specific versions.
  Future specification updates require corresponding tool updates.
- The tool guides evidence collection and applies combination rules but does not replace
  expert clinical judgment.
- Variants with conflicting evidence are flagged but not automatically resolved.
- Reduced penetrance variants and hypomorphic alleles may not be reliably classified.

## Criteria Dependent on Clinical Data

Several criteria depend on clinical data from patient and family records. The application
attempts to retrieve published data from LOVD for these criteria. If no data is found,
or if LOVD is unavailable, a manual entry form is provided.

In practice, novel variants under assessment (VUS) often have no published data in LOVD.
In these cases the scenario simulation section helps assess whether the missing data
would affect the final classification, allowing an informed decision about whether
pursuing the data is necessary.

## Technical Limitations

### No Backend
All computation runs in the browser. API rate limits apply per user. There is no shared
cache or server-side computation.

### External API Dependency
The tool relies on third-party APIs. If unavailable, affected criteria enter the
Awaiting Data state: manual entry is available and the scenario simulation covers
the full range of possible outcomes for the missing criterion.

### BayesDel Scores
No public CORS-compliant BayesDel API exists. Precomputed scores for BRCA1/BRCA2 are
bundled as static data. For additional genes added in future, manual entry will be
the fallback until a suitable source is identified.

### Data Currency
Population frequency data reflects gnomAD at the time of the query. Bundled static data
reflects the specification version in use.

### Browser Storage
Persistent cache uses browser localStorage. Clearing browser data invalidates the cache.

### Browser Compatibility
Requires a modern browser with ES2020+ support. Optimised for desktop use.