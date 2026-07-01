---
name: clindet
description: >
  Use this skill whenever a scientist asks to analyze NGS data (WES, WGS, targeted panel, or RNA-seq) using the Clindet Snakemake pipeline.
  The skill interviews the scientist to understand their sequencing experiment, validates FASTQ/sample metadata, reads the relevant software profiles,
  then generates a Clindet project folder containing `project_config.yaml`, `sample_sheet.csv`, `run_dryrun.sh`, `submit_pipeline.sh`,
  `run_info.md`, `data_sanity_report.md`, and sample sheet generation scripts. Trigger when the user mentions "Clindet", "clindet pipeline", "NGS analysis", "WES analysis",
  "WGS pipeline", "targeted panel", "target panel sequencing", "panel seq", "RNA-seq pipeline", "sequencing data", "FASTQ analysis",
  "variant calling", "somatic mutation", "CNV calling", "SV calling", "测序数据分析", "WES分析", "WGS分析", "靶向panel",
  "RNA-seq分析", "FASTQ分析", "突变检测", "体细胞突变", "CNV分析", "SV分析", "RNA mutation", "RNA variant calling",
  "RNA突变检测", or any clinical sequencing analysis task.
---

# Clindet Pipeline Skill

This skill helps configure and prepare Clindet Snakemake projects for clinical NGS analysis, including WES, WGS, targeted panel, and RNA-seq.

## Language Policy

This skill supports both English and Chinese user instructions.

- Accept input in English, Chinese, or a mixture of both.
- Use English as the default language for generated files, script comments, config comments, run summaries, and final deliverable descriptions.
- Use Chinese in conversation when the scientist writes primarily in Chinese, but keep technical field names, filenames, command-line flags, YAML keys, CSV columns, and software names in English.
- If the scientist explicitly requests Chinese deliverables, write human-readable Markdown sections in Chinese while keeping machine-readable files and command syntax in English.
- Prefer internationally readable terminology: `human`, `non_human`, `WES`, `WGS`, `targeted panel`, `RNA-seq`, `sample_sheet.csv`, `project_config.yaml`, `SLURM`, and `Snakemake`.

## Required References

Read these local reference files before generating final deliverables:

- `references/input_checklists.md` — required and optional inputs, with human vs non-human handling
- `references/user_modes.md` — beginner mode, expert mode, and expert-mode gate
- `references/run_type_matrix.md` — run type mapping, output folder contract, and command templates
- `references/project_config_rules.md` — generated `project_config.yaml` formatting rules
- `references/sample_sheet_rules.md` — sample sheet columns, validation rules, and script requirements
- `references/default_presets.yaml` — default human and non-human presets
- `references/clinical_intents.yaml` — clinical intent presets for beginner-friendly analysis selection
- `references/sample_naming_wizard.md` — FASTQ naming inference and pairing review workflow
- `references/data_sanity_report.md` — required `data_sanity_report.md` structure
- `references/software_profiles.yaml` — allowed DNA tools by species/profile
- `references/software_profiles_rna.yaml` — allowed RNA tools by species/profile

## Safety Rules

These rules are mandatory and take precedence over the normal workflow:

1. **Do not directly run Snakemake** unless the scientist explicitly says they want to start the run now (for example: "start running", "submit now", "run the pipeline", "开始运行", or "现在提交").
2. **Default to beginner mode.** Expert mode is available only when the user provides the exact gate defined in `references/user_modes.md`; do not offer expert mode proactively.
3. **Default to generating scripts only or dry-run commands.** Always generate `run_dryrun.sh` first.
4. **Do not automatically submit jobs.** This skill must not run `sbatch`, `qsub`, or a background `nohup snakemake` submission command. Generate `submit_pipeline.sh` for expert review only.
5. **SLURM/PBS submission requires expert review outside this skill.** Even if the scientist asks for a cluster run, generate and show the command, but do not submit it.
6. **Do not delete or overwrite an existing project directory** unless the scientist explicitly confirms that overwriting is acceptable.
7. **If any target file already exists**, such as `project_config.yaml`, `sample_sheet.csv`, `run_dryrun.sh`, `submit_pipeline.sh`, `run_info.md`, `data_sanity_report.md`, `generate_sample_sheet.R`, or `generate_sample_sheet.py`, either back it up with a timestamped suffix or ask the scientist before replacing it.

## Workflow

When a scientist describes an analysis request, proceed in this order.

### Step 0: Set User Mode

Read `references/user_modes.md`.

- Use beginner mode by default.
- Enable expert mode only when the exact expert-mode gate appears in the user's message.
- In beginner mode, do not ask the user to choose individual callers unless they explicitly ask.
- Prefer clinical intent presets and safe defaults.

### Step 1: Classify The Run

Determine:

- run family: DNA or RNA
- user run type: WES, WGS, targeted panel, or RNA-seq
- Clindet `run_type` using `references/run_type_matrix.md`
- species class: `human` or `non_human`
- actual organism and genome version
- read layout: DNA runs must be paired-end; RNA-seq may be paired-end or single-end
- clinical intent, using `references/clinical_intents.yaml` when the user describes a goal instead of specific tools

For non-human data, warn the scientist:

> This pipeline is primarily designed and tested for human (Homo sapiens) clinical NGS analysis. Non-human analysis is at your own risk — the pipeline has not been validated for this organism and may fail at various steps. Only basic, validated tools will be available for your analysis.

Do not offer human-only stages or tools for non-human analyses.

### Step 2: Collect Missing Inputs

Use `references/input_checklists.md` as a state checklist. Ask only for missing required information.

Critical rules:

- WES, WGS, and targeted panel runs do **not** support single-end data. If the scientist provides DNA single-end data, stop and explain that Clindet DNA analysis requires paired-end FASTQs.
- Confirm genome version explicitly. Do not infer it from a BED filename.
- For WES and targeted panel, ask for the target BED path and confirm it matches the selected genome version.
- If the user gives unclear FASTQ naming rules, inspect the FASTQ directory before asking additional questions.
- Use `clindet` as the default scientist/user name if the user does not provide one.
- Do not ask for the Clindet installation path. Assume Clindet and its Snakemake profiles are already configured by external documentation.

### Step 3: Select Tools And Preset

Read the relevant software profile before selecting tools:

- DNA runs: `references/software_profiles.yaml` (DNA tools only)
- RNA runs: `references/software_profiles_rna.yaml` (includes mutation callers when applicable)

If the user asks for a "standard" workflow or does not specify tools, start from `references/default_presets.yaml`.
If the user describes a clinical goal, select the closest preset from `references/clinical_intents.yaml`.

**RNA mutation detection:** If the user explicitly asks for RNA mutation or variant calling (e.g., "RNA call mutation", "RNA突变检测", "RNA variant calling"), treat this as a clinical goal and use the `rna_mutation` intent from `clinical_intents.yaml`. Do NOT fall back to `rna_standard` (quant-only) from `default_presets.yaml` in this case.

Preset policy:

- For `human`, use the matching human preset and then adjust to the user's requested stages.
- For `non_human`, use the matching non-human preset, then intersect every selected stage/caller with the relevant software profile.
- If the user requests a tool outside the allowed profile, explain that it is unavailable for the selected species class and suggest the closest allowed alternative.
- In beginner mode, summarize the selected clinical intent instead of presenting a long caller list.

Always set:

```yaml
recal_BQSR: False
```

Only set `recal_BQSR: True` if an experienced bioinformatician explicitly requests it.

### Step 4: Design And Validate Sample Sheet Logic

Follow `references/sample_sheet_rules.md` and `references/sample_naming_wizard.md`.

Required behavior:

- Do not manually write `sample_sheet.csv`.
- Inspect the FASTQ directory when possible and show a compact filename/pairing preview.
- Infer tumor/normal, R1/R2, and sample ID patterns from the user's description and the observed filenames.
- For DNA runs, require both R1 and R2 for every tumor FASTQ set and for every matched normal FASTQ set.
- For RNA-seq, allow single-end data and write empty `R2_file_path` values when applicable.
- Validate expected FASTQ counts, sample IDs, R1/R2 pairing, tumor/normal pairing, ignored files, duplicated sample IDs, and empty sample IDs before finalizing the matching rules.
- Show a compact sample sheet preview or planned pairing summary before writing deliverables.
- If matching is ambiguous, ask for clarification before writing files.

### Step 5: Confirm Before Writing Final Deliverables

Before writing files, summarize:

- project folder path
- run type and Clindet `run_type`
- species class and genome version
- FASTQ directory and detected sample count
- paired vs tumor-only or RNA sample layout
- selected user mode
- selected clinical intent or preset
- selected stages and callers, with detailed callers hidden in beginner mode unless needed
- target BED path, if applicable
- execution mode: scripts only, local dry-run, local real run, PBS, or SLURM
- statement that cluster submission will not be performed automatically
- whether any existing files will be backed up or replaced

Ask for confirmation if any sample pairing, output path, target BED, or execution mode is ambiguous.

### Step 6: Write Project Deliverables

Create the project folder according to `references/run_type_matrix.md`:

```text
<output_dir>/<project_name>/
├── project_config.yaml
├── sample_sheet.csv
├── run_dryrun.sh
├── submit_pipeline.sh
├── run_info.md
├── data_sanity_report.md
└── scripts/
    ├── generate_sample_sheet.R
    └── generate_sample_sheet.py
```

#### `project_config.yaml`

Follow `references/project_config_rules.md`.

Write valid YAML for generated configs. Prefer block-style lists such as `stages:\n  - salmon\n  - RSEM` for readability, but flow-style lists such as `stages: [salmon, RSEM]` are also valid. If a required list is empty, write an explicit empty list such as `somatic_cnv_list: []`.

DNA template:

```yaml
project:
  output_dir: '<output_dir>'
  genome_version: '<genome_version>'
  recal_BQSR: False
  vcf2maf: 'raw'
  sample_sheet: '<project_folder>/sample_sheet.csv'

run_params:
  stages: []
```

Add only the selected and allowed caller lists.

RNA template:

```yaml
project:
  output_dir: '<output_dir>'
  genome_version: '<genome_version>'
  recal_BQSR: False
  vcf2maf: 'raw'
  sample_sheet: '<project_folder>/sample_sheet.csv'

run_params:
  stages: []
```

Add `rna_caller_list` only when mutation calling is requested. Otherwise leave it out or write an empty list:

```yaml
run_params:
  stages:
    - salmon
    - RSEM
    - kallisto
    - arriba
  rna_caller_list:
    - Mutect2
    - strelka
    - vardict
```

For RNA-seq, do not add DNA tumor/normal, CNV, or SV caller lists.

#### `run_dryrun.sh` And `submit_pipeline.sh`

Use the command template from `references/run_type_matrix.md`.

- `run_dryrun.sh` must include `-n`.
- `submit_pipeline.sh` must be generated for expert review only.
- Targeted panel uses `--config run_type=wes`.
- Do not submit SLURM/PBS jobs automatically.
- Make both scripts executable with `chmod +x`.

#### Sample Sheet Scripts

Follow `references/sample_sheet_rules.md`.

- Generate both `scripts/generate_sample_sheet.R` and `scripts/generate_sample_sheet.py`.
- Run one available interpreter to produce `sample_sheet.csv`.
- If R/Python is not available, keep the scripts and tell the user how to run them; continue generating the other deliverables.
- Validate and preview the generated CSV after script execution.

#### `run_info.md`

Include:

- User, defaulting to `clindet` if not provided
- Date from the current system time
- Project
- Genome
- User run type
- Clindet `run_type`
- Species class
- Sample count
- Execution mode
- Exact dry-run command from `run_dryrun.sh`
- Exact submission command from `submit_pipeline.sh`, marked as not submitted

#### `data_sanity_report.md`

Follow `references/data_sanity_report.md`.

Create this file for every project and mark validation items as `OK`, `WARNING`, `BLOCKED`, or `NEEDS_REVIEW`.

If any item is `BLOCKED`, do not produce a runnable `submit_pipeline.sh`; instead write a non-executable review placeholder that explains what must be fixed.

### Step 7: Final Summary

Report:

- files created
- sample sheet preview or validation status
- whether Snakemake was only scripted/dry-run or actually executed
- where to review `data_sanity_report.md`
- reminder that `submit_pipeline.sh` requires expert review and was not submitted
- any assumptions or unresolved items

If execution was not requested, remind the scientist that the dry-run script is ready and the submission script has not been submitted.
