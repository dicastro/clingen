# Supported Genes and Specification Versions

## Currently Supported

| Gene | VCEP | Specification Version | Date | Active Version |
|------|------|-----------------------|------|----------------|
| BRCA1 | ENIGMA | v1.2 | 2024-11-18 | ✅ Yes |
| BRCA2 | ENIGMA | v1.2 | 2024-11-18 | ✅ Yes |

## Planned (Future Phases)

Additional genes will be added as their VCEP specifications are implemented. Each gene requires:
1. A specification strategy implementation (criteria logic)
2. Gene-specific static data assets (lookup tables)
3. Validation against known classified variants

## Specification Version Selection

By default, the application uses the current active version for each gene.

For development and testing purposes, an alternative version can be selected via URL:

```
https://app.example.com/?specVersion=1.1
```

This is intended for developers testing a new specification version before it becomes the default. End users should always use the default (current active) version.

## Adding a New Gene

See [`docs/technical/criteria-engine.md`](../technical/criteria-engine.md) for the technical process of adding support for a new gene and specification.