# Clindet Sample Sheet Rules

The sample sheet is generated from FASTQ files and metadata. Do not manually write `sample_sheet.csv` unless the user explicitly asks for a hand-written example. In normal operation, create `generate_sample_sheet.R` and `generate_sample_sheet.py`, then run one script to produce `sample_sheet.csv`.

## Required Validation

Before finalizing `sample_sheet.csv`, validate and report:

- FASTQ directory exists and is readable.
- Total FASTQ count detected.
- Detected paired-end or single-end layout. DNA runs must be paired-end; only RNA-seq may be single-end.
- Number of samples detected.
- Any unmatched R1/R2 files.
- Any unmatched tumor/normal pairs for paired DNA analysis.
- Any empty sample IDs.
- Any duplicated sample IDs.
- Any FASTQ files ignored by the matching rules.

If validation fails, stop and ask for clarification or a corrected naming rule.

## DNA Columns

For WES, WGS, and targeted panel runs, use these columns:

```csv
Tumor_R1_file_path,Tumor_R2_file_path,Normal_R1_file_path,Normal_R2_file_path,Sample_name,Target_file_bed,Project
```

Rules:

- `Tumor_R1_file_path` is required.
- `Tumor_R2_file_path` is required. WES, WGS, and targeted panel single-end data are not supported.
- `Normal_R1_file_path` and `Normal_R2_file_path` are empty strings for tumor-only samples, but matched normal samples must include both R1 and R2.
- `Target_file_bed` is required for WES and targeted panel.
- For WGS, `Target_file_bed` may be empty unless the local pipeline requires a genome BED.
- Empty fields should be written as empty strings, not `NA` or `NaN`, unless the user confirms the pipeline accepts those values.

If a DNA run is detected as single-end or has missing R2 files, stop and ask the user for paired-end FASTQs instead of generating a runnable project.

## RNA Columns

For RNA-seq runs, use these columns:

```csv
R1_file_path,R2_file_path,Sample_name
```

Rules:

- `R1_file_path` is required.
- `R2_file_path` is required for paired-end data and empty for single-end data.
- `Sample_name` must be unique and non-empty.
- Do not add tumor/normal or BED columns for RNA-seq.

## Script Requirements

- Save scripts as `scripts/generate_sample_sheet.R` and `scripts/generate_sample_sheet.py` inside the project folder unless the user asks for a different scripts directory.
- Prefer R if the requested R interpreter is available; otherwise use Python.
- If neither interpreter is available, keep the scripts and tell the user how to run them. Do not manually create `sample_sheet.csv`.
- The Python script should fall back to the standard library if `pandas` is unavailable.
- Both scripts should write the CSV to the project folder, not to the current shell directory by accident.

## Preview Before Final Write

Before writing final deliverables, show a compact preview:

- sample count
- first few sample rows
- unmatched files, if any
- tumor-only samples, if any
- target BED path, if applicable

Ask for confirmation if sample pairing or naming looks ambiguous.
