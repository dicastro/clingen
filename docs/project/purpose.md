# Project Purpose and Goals

## Background

Germline variants in genes such as BRCA1 and BRCA2 are among the most clinically significant findings in hereditary cancer genetics. Accurate classification of these variants is critical for patient management: surgical risk reduction, surveillance protocols, cascade testing in families, and eligibility for targeted therapies.

The ClinGen initiative coordinates Variant Curation Expert Panels (VCEPs) that publish detailed gene-specific adaptations of the ACMG/AMP variant classification framework. These specifications are highly complex, involving:

- Variable-weight evidence criteria depending on variant type and genomic location
- Integration of bioinformatic predictions from multiple tools
- Population frequency thresholds from large genomic databases
- mRNA splicing and protein functional assay interpretation
- Quantitative likelihood ratio calculations
- Combination rules to reach a final class from multiple evidence items

Applying these specifications manually is time-consuming and error-prone. This tool automates and guides the process.

## Goals

### Primary Goal
Provide a web-based tool that guides clinical geneticists and molecular pathologists through VCEP classification specifications, reducing manual effort and minimising errors.

### Secondary Goals
- Demonstrate end-to-end software development capabilities (portfolio value)
- Contribute to the open-source bioinformatics community
- Support multiple genes and multiple specification versions in the same application
- Remain fully client-side (no backend infrastructure required)
- Be accessible without user registration or API keys

## Target Users

- Clinical geneticists performing variant curation
- Molecular pathologists in diagnostic laboratories
- Researchers studying variants in hereditary cancer genes
- Bioinformaticians building or validating classification pipelines

## Out of Scope

- Somatic variant classification
- Replacing formal VCEP expert panel review
- Storing patient-identifiable information
- Variants in genes without an implemented VCEP specification