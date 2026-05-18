# ClinGen BRCA1/2 Specification Summary

**Source**: ENIGMA VCEP Classification Criteria V1.2, 2024-11-18  
**Reference sequences**:
- BRCA1: NM_007294.4 / NG_005905.2
- BRCA2: NM_000059.4 / NG_012772.3

## Classification Categories

| Class | Description |
|-------|-------------|
| 5 – Pathogenic | Causative of hereditary breast/ovarian cancer syndrome |
| 4 – Likely Pathogenic | Probably causative |
| 3 – Uncertain Significance (VUS) | Evidence insufficient or conflicting |
| 2 – Likely Benign | Probably not causative |
| 1 – Benign | Not causative |

## Evidence Criteria Overview

Criteria are organized by direction (pathogenic/benign) and strength level.

### Strength Levels and Odds Thresholds

| Strength | Pathogenic Odds | Benign Odds |
|----------|----------------|-------------|
| Very Strong | ≥ 350 | ≤ 0.00285 |
| Strong | ≥ 18.70 | ≤ 0.05 |
| Moderate | ≥ 4.30 | ≤ 0.23 |
| Supporting | ≥ 2.08 | ≤ 0.48 |

### Active Pathogenic Criteria

| Criterion | Weight | Summary |
|-----------|--------|---------|
| PVS1 | Variable (by exon/variant type) | Null variant; loss of function mechanism |
| PVS1 (RNA) | Variable | PVS1 confirmed/modified by mRNA assay |
| PS1 | Variable | Same amino acid change as known pathogenic |
| PS3 | Strong | Functional assay: damaging effect on protein |
| PS4 | Strong | Case-control: OR ≥ 4, p ≤ 0.05, CI excludes 2.0 |
| PM2_Supporting | Supporting | Absent from gnomAD (exome + genome) |
| PM3 | Variable | Trans with pathogenic variant (Fanconi Anemia context) |
| PM5 (PTC) | Variable (by exon) | PTC in exon with prior pathogenic PTC |
| PP1 | Variable | Co-segregation with disease |
| PP3 | Supporting | Bioinformatic evidence: BayesDel / SpliceAI |
| PP4 | Variable | Combined multifactorial likelihood (clinical data) |

### Inactive/Repurposed Pathogenic Criteria

| Criterion | Status | Reason |
|-----------|--------|--------|
| PS2 | Do not use | De novo not calibrated for BRCA1/2 |
| PM1 | Do not use | Captured by PP3/BP4 |
| PM4 | Do not use | Captured by bioinformatics |
| PM5 | Do not use (repurposed as PM5_PTC) | |
| PM6 | Do not use | De novo not calibrated |
| PP2 | Do not use | High rate of benign missense variation |
| PP5 | Do not use | Reputable source without evidence not used |

### Active Benign Criteria

| Criterion | Weight | Summary |
|-----------|--------|---------|
| BA1 | Stand-alone | MAF > 0.001 in gnomAD non-founder population |
| BS1 | Strong | MAF > 0.0001 |
| BS1_Supporting | Supporting | MAF > 0.00002 to ≤ 0.0001 |
| BS2 | Variable | Healthy adult with co-occurring pathogenic variant (trans), no FA |
| BS3 (protein) | Strong | Functional assay: no damaging effect |
| BS4 | Variable | Lack of segregation in affected family members |
| BP1_Strong | Strong | Missense/silent/in-frame outside clinically important domain, no splicing |
| BP4 | Supporting | Bioinformatic: BayesDel low + SpliceAI ≤ 0.1 |
| BP5 | Variable | Combined multifactorial likelihood (against pathogenicity) |
| BP7 | Supporting | Silent variant + BP4 met |
| BP7_Strong (RNA) | Strong | mRNA assay: no aberrant splicing (intronic/silent/missense outside domain) |

### Inactive Benign Criteria

| Criterion | Status |
|-----------|--------|
| BP2 | Do not use |
| BP3 | Do not use |
| BP6 | Do not use |

## Classification Combination Rules

### Pathogenic
- 1 Very Strong + (≥1 Strong OR ≥1 Moderate OR ≥2 Supporting)
- 1 Strong + (≥3 Moderate OR 2 Moderate + ≥2 Supporting OR 1 Moderate + ≥4 Supporting)
- 2 Strong + (≥1 Moderate OR ≥2 Supporting)
- ≥3 Strong

### Likely Pathogenic
- 1 Very Strong + 1 Supporting
- 2 Strong
- 1 Strong + 1–2 Moderate
- 1 Strong + ≥2 Supporting
- ≥3 Moderate
- 2 Moderate + ≥2 Supporting
- 1 Moderate + ≥4 Supporting

### Benign
- 1 Stand-alone (BA1)
- 1 Very Strong + (1 Strong OR 1 Moderate OR 1 Supporting)
- ≥2 Strong
- 1 Strong + (2 Moderate OR 1 Moderate + ≥1 Supporting OR ≥3 Supporting)

### Likely Benign
- 1 Strong + (1 Supporting OR 1 Moderate)
- 1 Moderate + 1 Supporting
- ≥2 Supporting
- 1 Strong (if based on multiple evidence types)

## Clinically Important Functional Domains

| Gene | Domain | Amino Acids |
|------|--------|-------------|
| BRCA1 | RING | aa 2–101 |
| BRCA1 | Coiled-Coil (potentially) | aa 1391–1424 |
| BRCA1 | BRCT repeats | aa 1650–1857 |
| BRCA2 | PALB2 binding | aa 10–40 |
| BRCA2 | DNA binding (DBD) | aa 2481–3186 |

## Key Bioinformatic Thresholds

### BayesDel (noAF) for missense in clinically important domains

| Gene | BP4 (no impact) | Intermediate (no code) | PP3 (impact) |
|------|----------------|----------------------|--------------|
| BRCA1 | ≤ 0.15 | > 0.15 and < 0.28 | ≥ 0.28 |
| BRCA2 | ≤ 0.18 | > 0.18 and < 0.30 | ≥ 0.30 |

### SpliceAI (for variants outside donor/acceptor ±1,2)

| Score | Interpretation |
|-------|---------------|
| ≤ 0.1 | No splicing impact → contributes to BP4 |
| > 0.1 and < 0.2 | Intermediate, not informative |
| ≥ 0.2 | Splicing impact predicted → PP3 |

## Population Frequency Thresholds (gnomAD non-founder populations)

| Code | MAF threshold |
|------|--------------|
| BA1 | > 0.001 (0.1%) |
| BS1 | > 0.0001 (0.01%) |
| BS1_Supporting | > 0.00002 (0.002%) to ≤ 0.0001 |
| PM2_Supporting | Absent (0 observations; single observation not informative) |

Read depth requirements: ≥ 25 for PM2_Supporting; ≥ 20 for BA1/BS1.