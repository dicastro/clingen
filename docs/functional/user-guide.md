# How to Use the Application

## Step 1: Enter the Variant

In the main input field, enter the variant using **HGVS coding DNA notation**. This is a standardised format used in genetics to describe sequence changes.

Examples:
- `NM_007294.4:c.181T>G` — a substitution in BRCA1
- `NM_000059.4:c.5946del` — a deletion in BRCA2
- `c.181T>G` — short form (gene must be selected separately)

If you are unsure of the exact notation, the tool will validate the entry and suggest corrections where possible.

## Step 2: Select the Gene

Choose the gene from the dropdown. This determines:
- Which VCEP specification is applied
- Which transcript is used as reference
- Which criteria are active

The specification version applied to the selected gene is shown next to the dropdown.

## Step 3: Run the Analysis

Click **Analyse**. The tool will:
1. Validate and parse the variant notation
2. Retrieve annotation data from external databases
3. Evaluate each evidence criterion according to the specification
4. Compute the final classification

Results appear progressively as each step completes.

## Step 4: Review the Results

Each criterion is shown as a card with:
- **Status**: Applied / Not applied / Not applicable / Error
- **Weight**: The evidence strength if applied (e.g. "Supporting", "Moderate")
- **Summary**: A one-line explanation
- **▼ Details**: Expand to see full reasoning, data sources, and raw values

The final classification appears at the bottom once all criteria have been evaluated.

## Retrying a Step

If a step shows an error (e.g. an external API was unavailable), click **Retry** on that step. You can also enter data manually using the **Enter manually** option.

## Downloading the Diagnostic Report

Click **Download Diagnostic Report** at any time during or after analysis. Send this file to the developer if you encounter unexpected results or errors.

## Changing the Language

Use the language selector in the top-right corner of the application.