# Sample Naming Wizard

Use this wizard whenever FASTQ naming is unclear, the user is a beginner, or the user gives only partial naming rules.

## Goal

Infer sample pairing safely from filenames before generating `sample_sheet.csv`.

## Wizard Steps

1. Scan the FASTQ directory recursively for `.fq.gz`, `.fastq.gz`, `.fq`, and `.fastq` files.
2. Report the total FASTQ count.
3. Show a small filename preview, usually 5-10 basenames, not full sensitive paths unless needed.
4. Infer candidate markers:
   - R1 marker
   - R2 marker, if present
   - tumor marker, for DNA
   - normal marker, for DNA paired tumor-normal designs
   - sample ID pattern
5. Build a planned pairing preview.
6. Ask for confirmation if there is ambiguity.

## DNA-Specific Rules

- WES, WGS, and targeted panel require paired-end FASTQs.
- Every tumor sample must have R1 and R2.
- Every matched normal sample must have R1 and R2.
- Tumor-only samples may have empty normal columns, but tumor R1/R2 are still required.
- If the directory appears single-end, stop and explain that Clindet DNA runs require paired-end FASTQs.

## RNA-Specific Rules

- RNA-seq may be paired-end or single-end.
- For single-end RNA-seq, write empty `R2_file_path` values.
- Do not create tumor/normal or BED columns for RNA-seq.

## Ambiguity Triggers

Ask the user before writing deliverables if:

- more than one possible sample ID pattern fits
- R1/R2 markers are inconsistent
- tumor/normal markers overlap with sample IDs
- any sample has duplicated R1 or R2 files
- any tumor sample has multiple possible normal matches
- more than 10% of FASTQs are ignored by the matching rules

## Preview Format

Use compact English table headers:

```text
Sample_name | Tumor_R1 | Tumor_R2 | Normal_R1 | Normal_R2 | Status
```

For RNA-seq:

```text
Sample_name | R1 | R2 | Layout | Status
```

Keep patient-identifying path segments redacted if they are not needed for pairing review.
