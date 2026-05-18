# Evidence Criteria Reference

This document provides a gene-independent reference for the ACMG/AMP evidence criteria framework. Gene-specific adaptations are documented in the gene specification summaries.

## Framework Overview

Each variant is assessed against a set of evidence criteria. Each criterion that applies contributes evidence either towards pathogenicity or towards benign classification, at a defined strength level.

## Strength Levels

| Strength | Pathogenic Odds (LR) | Benign Odds (LR) |
|----------|---------------------|-----------------|
| Very Strong | ≥ 350 | ≤ 0.00285 |
| Strong | ≥ 18.70 to < 350 | ≤ 0.05 to > 0.00285 |
| Moderate | ≥ 4.30 to < 18.70 | ≤ 0.23 to > 0.05 |
| Supporting | ≥ 2.08 to < 4.30 | ≤ 0.48 to > 0.23 |

## Pathogenic Criteria

| Code | Name | Generic Description |
|------|------|---------------------|
| PVS1 | Null variant | Loss-of-function variant in a gene where LOF is a disease mechanism |
| PS1 | Same amino acid change | Same AA change as a known pathogenic variant, different nucleotide |
| PS2 | De novo (confirmed) | De novo with confirmed paternity/maternity |
| PS3 | Functional studies (damaging) | Well-established functional assay showing damaging effect |
| PS4 | Prevalence in affected | Variant significantly more frequent in cases than controls |
| PM1 | Hot spot / functional domain | Located in mutational hot spot or critical domain |
| PM2 | Absent from controls | Absent or rare in population databases |
| PM3 | In trans with pathogenic | Detected in trans with pathogenic variant (recessive context) |
| PM4 | Protein length change | In-frame indel or stop-loss in non-repeat region |
| PM5 | Novel missense at pathogenic site | Different missense at a residue with known pathogenic missense |
| PM6 | De novo (unconfirmed) | De novo without confirmed paternity/maternity |
| PP1 | Co-segregation | Co-segregates with disease in affected family members |
| PP2 | Missense in low-benign-rate gene | Missense in gene with low rate of benign missense variants |
| PP3 | Computational evidence (damaging) | Multiple computational tools predict deleterious effect |
| PP4 | Phenotype specific | Phenotype highly specific for gene's associated disease |
| PP5 | Reputable source pathogenic | Reported pathogenic by reputable source |

## Benign Criteria

| Code | Name | Generic Description |
|------|------|---------------------|
| BA1 | High allele frequency | Allele frequency > stand-alone benign threshold |
| BS1 | Greater than expected frequency | Allele frequency greater than expected for disease |
| BS2 | Observed in healthy individual | Seen in healthy adult for a fully penetrant dominant disorder |
| BS3 | Functional studies (no effect) | Well-established functional assay showing no damaging effect |
| BS4 | Lack of segregation | Does not segregate with disease in affected family members |
| BP1 | Missense in truncation-only gene | Missense in gene where only truncating variants cause disease |
| BP2 | In trans with pathogenic / in cis | Observed in trans (dominant) or in cis with pathogenic |
| BP3 | In-frame indel in repeat | In-frame indel in repeat region without known function |
| BP4 | Computational evidence (benign) | Multiple computational tools predict no deleterious effect |
| BP5 | Alternate molecular basis | Variant found in case with alternate molecular explanation |
| BP6 | Reputable source benign | Reported benign by reputable source |
| BP7 | Silent variant, no splicing impact | Synonymous variant with no predicted splicing effect |

## Gene-Specific Adaptations

Each VCEP specification may:
- **Activate** a criterion (apply as specified generically or with modifications)
- **Deactivate** a criterion ("Do not use" — with documented rationale)
- **Repurpose** a criterion (apply under a different code or with altered logic)
- **Adjust weights** (apply at a different strength than the generic level)
- **Add sub-variants** (e.g. PVS1_Variable, PM5_PTC, BP7_Strong_RNA)

The application only evaluates criteria that are active for the selected gene and specification version. Inactive criteria are shown in the interface with an explanation of why they do not apply.