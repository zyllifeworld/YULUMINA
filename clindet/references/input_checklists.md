# Clindet Input Checklists

Use these checklists to collect only the missing information needed for a Clindet run. Ask concise follow-up questions instead of asking the whole list at once.

## Required For All Runs

- Scientist/user name for `run_info.md` (optional; default: `clindet`)
- Project name
- Output directory
- FASTQ directory
- Species: human or non-human
- Genome version
- Compute target: local, PBS, or SLURM
- Clinical intent, unless the user already selected a preset or expert-level tool list

Do not ask whether the user wants automatic execution. This skill prepares dry-run and submission scripts but does not submit jobs automatically.

Do not block file generation if the scientist/user name is missing. Use `clindet` as the default.

## DNA Runs: WES, WGS, Targeted Panel

- Run type: WES, WGS, or targeted panel
- Read layout must be paired-end. WES, WGS, and targeted panel single-end data are not supported by this skill.
- Tumor-normal design: paired tumor-normal, tumor-only, or other
- File naming convention:
  - tumor marker
  - normal marker, if any
  - R1 marker
  - R2 marker
  - sample ID pattern
- Target BED path for WES or targeted panel
- Confirmation that the target BED matches the selected genome version
- Clinical intent, such as tumor-normal somatic, tumor-only screening, CNV-focused, SV-focused, or debug minimal
- Requested callers only in expert mode or when the user explicitly asks

## RNA Runs

- Run type: RNA-seq
- Read layout: paired-end or single-end
- Sample naming convention:
  - R1 marker, if paired-end or if R1 is encoded in the filename
  - R2 marker, if paired-end
  - sample ID pattern
- Clinical intent, such as RNA quantification only, RNA fusion, RNA mutation, or debug minimal
- Whether mutation calling is needed, if the user's intent is not clear
- Requested RNA callers only in expert mode or when the user explicitly asks

## Human Vs Non-Human

Use only two high-level species classes during the interview and summary:

- `human`: full clinical NGS feature set may be available, subject to the maintained software profiles.
- `non_human`: warn that Clindet is primarily designed and tested for human clinical NGS. Only tools listed in the relevant profile are allowed.

Still record the actual organism and genome version when the user provides them, but present tool decisions as human vs non-human unless a profile-specific restriction matters.

## Missing Information Policy

- If a required field is missing, ask for it before writing final deliverables.
- If WES, WGS, or targeted panel data are single-end, stop and explain that DNA Clindet runs require paired-end FASTQs.
- If FASTQ naming is unclear, inspect the FASTQ directory before asking more questions.
- If the FASTQ directory does not exist or cannot be read, stop file generation and ask the user to correct the path.
- If genome version and BED filename appear inconsistent, do not infer the answer. Ask the user to confirm.
