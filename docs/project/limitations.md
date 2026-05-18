# Application Limitations

## Classification Limitations

- This tool implements published VCEP specifications at specific versions. Future specification updates require corresponding tool updates.
- The tool guides evidence collection and applies combination rules but **does not replace expert clinical judgment**.
- Variants requiring expert panel discussion (conflicting evidence) are flagged but not automatically resolved.
- Reduced penetrance variants and hypomorphic alleles may not be reliably classified by automated rules.

## Technical Limitations

### No Backend
All computation runs in the browser. This means:
- Large lookup tables are bundled as static JSON assets
- API rate limits of external services apply per user
- No cross-user caching or shared computation

### External API Dependency
The tool relies on third-party APIs (gnomAD, ClinVar, Ensembl VEP, SpliceAI lookup). If these services are unavailable, affected criteria steps degrade gracefully:
- A clear status indicator is shown per step
- Manual data entry is always available as a fallback
- Steps can be individually retried without re-running the full analysis

### CORS Constraints
Some bioinformatics APIs do not support browser-based requests. Where this applies, CORS-compliant alternatives are used, or the step is marked as requiring manual input. See [External APIs](../technical/external-apis.md).

### BayesDel Scores
No public CORS-compliant BayesDel API exists. Precomputed scores for BRCA1/BRCA2 are bundled as static data. For other genes added in the future, a manual entry fallback will be required until a suitable data source is identified.

### Data Currency
- Population frequency data reflects the gnomAD version available at query time
- ClinVar classifications retrieved live may differ from those used in the original VCEP curation
- Bundled static data (Table 4, Table 9, BayesDel scores) reflects the specification version in use

### Browser Storage
Persistent cache uses browser `localStorage`. Clearing browser data will invalidate cached results and require re-fetching from external APIs.

### Browser Compatibility
- Requires a modern browser with ES2020+ support
- Optimised for desktop use (min-width 1024px); not designed for mobile
- No Internet Explorer support