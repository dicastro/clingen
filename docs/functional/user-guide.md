# How to Use the Application

## Step 1: Enter the Variant

In the main input field, enter the variant using standard HGVS notation.
Two formats are accepted:

**Coding DNA notation** (preferred — used by the specification):
- `NM_007294.4:c.181T>G` — substitution in BRCA1, with transcript
- `c.181T>G` — short form; transcript inferred from the selected gene
- `NM_000059.4:c.5946del` — deletion in BRCA2

**Genomic notation** (also accepted):
- `NC_000017.11:g.43094692T>G` — BRCA1 substitution using chromosomal position

When genomic notation is entered, the application converts it automatically to coding DNA
notation before analysis. The converted form is shown for verification.

## Step 2: Select the Gene

Choose the gene from the dropdown. This determines which VCEP specification is applied,
which reference transcript is used, and which criteria are active.
The specification version is displayed next to the dropdown.

## Step 3: Run the Analysis

Click **Analyse**. The tool retrieves annotation data from external databases and evaluates
each evidence criterion according to the specification. Results appear progressively as each
step completes.

## Step 4: Review the Criteria Results

Each criterion is shown as a card with a status badge:

| Badge | Meaning |
|-------|---------|
| **Applied** | This criterion applies and contributes evidence at the shown weight |
| **Not Applied** | Evaluated; the conditions for this criterion are not met |
| **Not Applicable** | Not used for this gene — this is a specification decision, not a data problem |
| **Awaiting Data** | An external source did not respond; you can retry or enter the data manually |
| **Not Found in Sources** | The external source was consulted and has no data for this variant |
| **Manual Entry Required** | No automated source exists; see the detail panel for instructions |
| **Error** | Something unexpected went wrong; use the Retry button |

Expand any card with **▼ Details** to see the full reasoning, input values, and data sources.
Use the **ℹ** button to read a plain-language explanation of what the criterion measures and why.

## Step 5: Provide Any Missing Data

For criteria showing **Awaiting Data**, **Not Found in Sources**, or **Manual Entry Required**,
expand the detail panel to see what data is needed and how to obtain it.

- For **Awaiting Data**: you can click Retry to try the external source again, or enter the
  value manually (e.g. by looking it up directly on the gnomAD or SpliceAI websites)
- For **Not Found in Sources**: the detail panel shows that the external source was consulted
  and has no data; a form is provided for entering clinical data if available
- For **Manual Entry Required**: the detail panel explains why there is no automated source,
  where to find the data, and links to relevant tools

You do not need to complete all manual entries before reviewing results. The application
works with whatever data is available and shows you how missing data affects the outcome.

## Step 6: Review the Classification

The classification result is shown at all times, updated as criteria are evaluated.

A **Complete** result means all active criteria have a definitive outcome.
An **Incomplete** result means one or more criteria are without data.

Both are shown with the same detail: the ACMG/AMP class, the combination rule applied,
and the points-based score. Incomplete results are visually distinguished from complete ones.

## Step 7: Review the Scenario Simulation

When any criteria are without data, a simulation section appears below the classification.

If no missing data could change the result, a message explains this clearly — you can
proceed with confidence in the current classification.

If some scenarios would produce a different result, they are listed concisely, grouped by
the alternative classification they would produce. This helps you decide whether obtaining
the missing data is worth the effort.

## Exporting the Report

Click **Export PDF** at any time to download the full classification report.
The report indicates whether the classification is complete or incomplete, and includes
the scenario simulation results if applicable.

## Downloading a Diagnostic Report

Click **Download Diagnostic Report** at any time if you encounter unexpected results.
Send the downloaded file to the developer. It contains everything needed to reproduce
the session and contains no patient-identifiable information.

## Changing the Language

Use the language selector in the top-right corner of the application.