# qPCR Analysis Workflow

## Overview
This workflow analyzes qPCR data to calculate average Cq values, delta Cq, delta delta Cq, and RQ values across different treatment types and primers.

## Input Data Format
The CSV file should contain the following columns:
- `Treatmentype` (or `Treatment Type`): The treatment condition
- `Well`: Well position (e.g., A01, A02)
- `Primer`: Primer name (e.g., Actin, GAPDH, OriMyoD1, mMyoD1)
- `Cq`: Cycle threshold value

## Analysis Steps

### 1. Calculate Average Cq Values
- Group data by treatment type and primer
- Calculate mean Cq value for each primer within each treatment type
- Store results in a nested dictionary: `{treatment_type: {primer: avg_cq}}`

### 2. Calculate Delta Cq (ΔCq)
- Compare Cq values between different primers within the same treatment
- Formula: ΔCq = Cq(Primer2) - Cq(Primer1)
- **Exclusion pairs**: Specify primer pairs to exclude from comparisons
  - Example: Actin to GAPDH, OriMyoD1 to mMyoD1
  - Both directions are excluded (A→B and B→A)

### 3. Calculate Delta Delta Cq (ΔΔCq)
- Requires designation of a control/reference treatment type
- Formula: ΔΔCq = ΔCq(Treatment) - ΔCq(Control)
- Compare matching primer pairs between treatment and control
- Control group will always have ΔΔCq = 0

### 4. Calculate Relative Quantification (RQ)
- Formula: RQ = 2^(-ΔΔCq)
- Represents fold change relative to control
- Control group will always have RQ = 1.0

## Key Parameters to Specify
1. **Control treatment**: Which treatment type serves as the negative control
2. **Exclusion pairs**: Which primer comparisons to exclude from delta Cq calculations
3. **Column names**: Verify exact column names in the CSV (e.g., "Treatmentype" vs "Treatment Type")

## Output Tables
1. **Average Cq table**: Shows mean Cq values per primer per treatment
2. **Delta Cq table**: Shows all valid primer comparisons within treatments
3. **Delta Delta Cq table**: Shows differences from control with RQ values
4. **Pivot tables**: Reorganized views for easier interpretation

## Notes
- NaN values are handled appropriately (comparisons with NaN are skipped)
- Results are rounded to 2 decimal places for Cq values, 4 decimal places for RQ values
- The workflow creates both detailed tables and pivot tables for different viewing preferences