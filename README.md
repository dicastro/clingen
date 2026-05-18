# BRCA1/2 Variant Classification Tool

A web-based tool to assist molecular pathologists and clinical geneticists in classifying germline variants in hereditary cancer genes following ClinGen Variant Curation Expert Panel (VCEP) specifications for ACMG/AMP criteria.

**Currently supported genes**: BRCA1, BRCA2 (ENIGMA VCEP v1.2, 2024-11-18)

> **Live application**: [https://variantclassifier.pages.dev](https://variantclassifier.pages.dev) *(URL to be confirmed)*

## What does this tool do?

This tool guides users through the structured classification of germline sequence variants according to gene-specific ClinGen/ENIGMA specifications. It:

- Accepts a variant in standard HGVS notation
- Retrieves annotation data from public bioinformatics databases
- Applies all active evidence criteria defined in the relevant VCEP specification
- Computes a final variant classification (ACMG/AMP class 1–5)
- Produces a detailed, exportable report

Each evidence criterion is evaluated independently, results are shown as they are computed, and users can inspect the detail and reasoning behind each step.

## Documentation

Full project documentation is available in [`docs/`](./docs/index.md).

## Development

See [`docs/technical/setup.md`](./docs/technical/setup.md) for local development setup.

## Supported Specification Versions

| Gene | VCEP | Specification Version | Status |
|------|------|-----------------------|--------|
| BRCA1 | ENIGMA | v1.2 (2024-11-18) | Active |
| BRCA2 | ENIGMA | v1.2 (2024-11-18) | Active |

## License

MIT

## Disclaimer

This tool is intended to **assist** qualified professionals in variant curation. It does not replace clinical judgment or formal expert panel review. Classifications produced by this tool must be validated by a qualified professional before clinical use.