# Data Sanity Report

Generate `data_sanity_report.md` for every Clindet project.

The report is meant for beginners and HPC users. It should summarize whether the input data and planned project structure look ready for dry-run review.

## Required Sections

```markdown
# Data Sanity Report

## Project

- Project:
- User: clindet if not provided
- Run type:
- Clindet run_type:
- Species class:
- Organism:
- Genome version:
- Clinical intent:
- Project folder:

## FASTQ Discovery

- FASTQ directory:
- Total FASTQ files:
- Read layout:
- Sample count:
- Tumor-normal pairs:
- Tumor-only samples:
- Ignored FASTQs:

## Naming Rules

- Sample ID pattern:
- R1 marker:
- R2 marker:
- Tumor marker:
- Normal marker:

## Validation

- FASTQ directory readable:
- R1/R2 pairing:
- Tumor/normal pairing:
- Duplicate sample IDs:
- Empty sample IDs:
- BED/genome confirmation:
- Existing file handling:

## Selected Analysis

- Preset/intent:
- Stages:
- DNA somatic callers:
- DNA germline callers:
- DNA CNV callers:
- DNA SV callers:
- RNA callers:
- Target BED:

## HPC Review Notes

- Dry-run script:
- Submission script:
- Submission status: not submitted by this skill
- Items for expert review:
```

## Rules

- Write the report in English by default.
- Use concise bullets.
- Mark each validation item as `OK`, `WARNING`, `BLOCKED`, or `NEEDS_REVIEW`.
- If any item is `BLOCKED`, do not produce a runnable submit script.
- Always state that the skill did not submit the job automatically.
