---
name: clindet
description: >
  Use this skill whenever a scientist asks to analyze NGS data (WES, WGS, targeted panel, or RNA-seq) using the Clindet Snakemake pipeline.
  The skill interviews the scientist to understand their sequencing experiment, then generates a project folder with four files:
  (1) `project_config.yaml` with pipeline parameters, (2) `sample_sheet.csv` listing FASTQ files and sample metadata,
  (3) `run_pipeline.sh` — an executable shell script to run the pipeline on SLURM or locally,
  and (4) `run_info.md` — a run summary with user name, date, and the snakemake command. Trigger when the user mentions "Clindet", "clindet pipeline",
  "NGS analysis", "WES analysis", "WGS pipeline", "targeted panel", "target panel sequencing", "panel seq",
  "RNA-seq pipeline", "sequencing data", "FASTQ analysis", "variant calling", "somatic mutation", "CNV calling",
  "SV calling", or any clinical sequencing analysis task.
---

# Clindet Pipeline Skill

This skill helps you configure and run the Clindet Snakemake pipeline for clinical NGS analysis (WES, WGS, targeted panel, RNA-seq).

## Workflow

When a scientist describes their sequencing experiment and analysis needs:

### Step 1: Interview the scientist

Collect the following information through conversation. Not all are mandatory — defaults exist for missing fields.

| # | Question | Purpose | Default |
|---|----------|---------|---------|
| 1 | **Run type** — WES, WGS, targeted panel, or RNA-seq? | Determines which pipeline wrapper to use. | (required) |
| 2 | **Species / Genome version** — What organism? (human, mouse, C. elegans, etc.) → then ask which genome version (b37/hg19/hg38 for human, mm10/mm39 for mouse, WBcel235 for worm, etc.). **Even if you can infer the genome version from a BED filename, do not assume — explicitly confirm with the user.** | Determines species → loads software profile. **If not human, warn the user about untested risk.** | (required) |
| 3 | **FASTQ location** — Directory containing FASTQ files. | For scanning and auto-generating the sample sheet. | (required) |
| 4 | **Tumor/Normal naming convention** — How the scientist names their files. Listen to natural language: e.g., "样本名MM-014这种, T是Tumor, N是Normal", "T_开头是肿瘤, N_开头是对照", etc. | Used to write the pattern-matching script. | — |
| 5 | **Is this paired-end (PE) or single-end (SE)?** | Affects R1/R2 columns. | PE |
| 6 | **Target BED** — Path to the target capture BED file. Required for WES and targeted panel. If the user doesn't provide one, you must ask and help them verify it matches the genome version. | Used for on-target analysis. | User must provide |
| 7 | **Project name** — A name for this analysis project. | Written into the sample sheet and output directory. | (required) |
| 8 | **Output directory** — Where to write results. | Set in `project.output_dir`. | Same as working dir |
| 9 | **Analysis steps needed** — Mutation calling (SNV/indel), CNV, SV, QC (conpair, multiqc), case report? | Selects which stages to run. | All available |
| 10 | **Somatic SNV/indel callers** — Which tools? | See available list in reference section. | Common defaults |
| 11 | **CNV callers** — Which tools? | See available list. | Common defaults |
| 12 | **SV callers** — Which tools? | See available list. | Common defaults |
| 13 | **RNA-specific** — Quantification (salmon/kallisto/RSEM)? Fusion (arriba)? Immune (TRUST4)? | Only for RNA runs. | Common defaults |
| 14 | **Compute environment** — Local, PBS cluster, or SLURM? | Determines Snakemake execution command. | Local |
| 15 | **R interpreter** — Path to R (e.g., `/opt/conda/envs/r_env/bin/R`)? | Used to run the R sample sheet script. | `R` (system default) |
| 16 | **Python interpreter** — Path to Python (e.g., `/opt/conda/envs/py_env/bin/python`)? | Used to run the Python sample sheet script. | `python3` (system default) |

### Step 2: Generate `project_config.yaml`

**First, determine the species from the user's data.** Ask what organism they are working with, then confirm the genome version. The species selects which software profile to use:

- **DNA runs (WES/WGS/panel):** read `references/software_profiles.yaml`
- **RNA runs:** read `references/software_profiles_rna.yaml`

**⚠️ Non-human warning (applies to both DNA and RNA):** If the data is NOT human, you MUST warn the user before proceeding:
> "This pipeline is primarily designed and tested for human (Homo sapiens) clinical NGS analysis. Non-human analysis is at your own risk — the pipeline has not been validated for [species] and may fail at various steps. Only basic, validated tools will be available for your analysis."

**Tool restrictions for non-human:**
- **DNA:** Do NOT offer human-specific tools (conpair, ASCAT, igcaller, BRASS, linx, purple, case_report, multiqc, etc.)
- **RNA:** Do NOT offer human-specific tools (arriba fusion, TRUST4 immune repertoire, isofox, etc.)
- Only the tools listed in the species profile (`software_profiles.yaml` for DNA, `software_profiles_rna.yaml` for RNA) may be used for non-human species.

**`recal_BQSR` rule:** Always default to `False`. This controls whether GATK ApplyBQSR (base quality score recalibration) runs. Only set to `True` if an experienced bioinformatician explicitly requests it. For typical clinical NGS analysis, BQSR is not needed.

Use this exact structure, selecting only the tools permitted by the species profile:

```yaml
project:
  output_dir: '/path/to/output'
  genome_version: '<genome_version>'    # b37, hg19, hg38, WBcel235, etc.
  recal_BQSR: False                     # GATK ApplyBQSR. Default False. Only expert用户主动要求才改为 True.
  vcf2maf: 'raw'                        # VCF to MAF conversion mode
  sample_sheet: '/path/to/sample_sheet.csv'

run_params:
  stages:
    - conpair           # sample swap check
    - call_mut          # SNV/indel calling

  # Somatic SNV/indel callers (tumor-normal paired)
  somatic_caller_list:
    - HaplotypeCaller
    - strelkasomaticmanta
    - cgppindel
    - caveman
    - muse
    # - deepvariant    # comment out to disable
    - Mutect2

  # Germline SNV/indel callers
  germ_caller_list:
    - sage
    - caveman

  # CNV callers
  somatic_cnv_list:
    - defulet
    - ASCAT
    - facets

  # SV callers
  somatic_sv_list:
    - BRASS
    - delly
    - gridss
    - igcaller
    - linx
    - svaba
    - Manta

  # Tumor-only (no normal) callers
  tumor_only_caller:
    - sage
    - HaplotypeCaller
    - freebayes
    - strelka
    - vardict
    - varscan2
  tumor_only_cnv_caller:
    - none

  # SV caller to use with PURPLE
  purple_sv: "gridss"
```

Select only the tools relevant to the scientist's needs. Remove unused entries.

#### RNA-seq config template

For RNA runs, the config structure is different — no tumor/normal pairing, no CNV/SV callers. The stages are quantification tools and `rna_caller_list` controls mutation callers:

```yaml
project:
  output_dir: '/path/to/output'
  genome_version: '<genome_version>'    # b37, hg38, mm10, WBcel235, etc.
  recal_BQSR: False                     # not typically used for RNA
  vcf2maf: 'raw'
  sample_sheet: '/path/to/sample_sheet.csv'

run_params:
  stages:
    - salmon              # RNA quantification
    - RSEM                # RNA quantification
    - kallisto            # RNA quantification
    # - arriba             # fusion detection
    # - isofox             # isoform expression
    # - TRUST4             # immune repertoire

  rna_caller_list:
    - default             # use pipeline default mutation callers
    # - sentieon
    # - Mutect2_filter
    # - vardict
    # - varscan2
    # - lofreq
```

### Step 3: Generate `sample_sheet.csv`

The sample sheet is the central metadata file listing all FASTQ files and sample metadata. **Do NOT write `sample_sheet.csv` directly** — instead, write an auto-generation script (R preferred, Python acceptable), then **run that script** to produce the CSV. The CSV must be an output of the script, not a manually constructed file. The workflow is:

1. Write `generate_sample_sheet.R` (and Python equivalent) based on naming rules inferred from the scientist's natural language description
2. **Try to run the R or Python script** to produce `sample_sheet.csv`
3. **If R/Python is not available in the environment**, do NOT write the CSV manually. Instead, inform the user: "R/Python is not available in this environment. I have generated the script at `<scripts/generate_sample_sheet.R>`, please run it yourself to generate the sample sheet." Then continue with the remaining deliverables (project_config.yaml, run_pipeline.sh, run_info.md) — the CSV will be filled in after the user runs the script.
4. Show the user a preview of the generated CSV (if available)
5. Save both scripts to the `scripts/` directory

The scripts scan the FASTQ directory and build the CSV automatically based on naming rules inferred from the scientist's natural language description.

#### Understanding naming conventions from natural language

The scientist will describe their file naming in everyday terms, e.g.:

> "样本名是MM-014这样的, 加数字,T代表Tumor,N代表Normal,R1/R2靠_1和_2区分"
> → Sample IDs like `MM-014`, `MM-015`... suffix `T` = tumor, `N` = normal, R1/R2 by `_1`/`_2`

> "T_开头是肿瘤样本, N_开头是正常样本, 后面跟着患者ID"
> → Files starting with `T_` = tumor, `N_` = normal, patient ID follows the prefix

> "文件名里有case和control, case是肿瘤, control是对照"
> → Files with `case` = tumor, `control` = normal

From this description you must infer:
- **Tumor marker** — pattern that identifies a FASTQ as tumor (e.g., `T`, `tumor`, `case`, `T_`)
- **Normal marker** — pattern that identifies a FASTQ as normal (e.g., `N`, `normal`, `control`, `N_`)
- **R1 marker** — pattern distinguishing read 1 (e.g., `_R1`, `_1`, `_R1_001`)
- **R2 marker** — pattern distinguishing read 2 (e.g., `_R2`, `_2`, `_R2_001`)
- **Sample ID pattern** — regex to extract the sample identifier from the filename (e.g., `MM-[0-9]+` for "MM-014这种加数字")

If the scientist is unsure or says "just pair tumor/normal by the same ID", inspect the filenames yourself using `list.files()` or `ls` on the FASTQ directory to discover the pattern.

#### Resolving `Target_file_bed`

For WES / targeted panel, the `Target_file_bed` column is **required** in every row of the sample sheet.

**Resolution order:**

1. **If the user provides a specific BED path → confirm it matches the genome version.** For example: "您提供的BED路径是 `/path/to/b37.exon.bed`, 这对应b37基因组, 请问您的数据也是b37吗?" Never silently infer the genome version from the BED filename.
2. **If the user does NOT provide one → ask them for the path**, and also verify it matches the selected genome version (b37 / hg19 / hg38). Show the user the expected path pattern from the reference below to help them locate it.
3. For WGS this column is not needed by the pipeline — leave it empty or fill with a genome BED.

Reference — default BED paths per genome version (from the pipeline config):
| Genome | Default WES BED |
|--------|----------------|
| b37 | `<clindet>/reference/b37/b37.exon.bed` |
| hg19 | `.../hg19/hg19.exon.bed` |
| hg38 | `.../hg38/hg38.bed` |

These are only examples — the actual BED path depends on the user's local setup. Always ask and confirm.

#### For WES / WGS / targeted panel (DNA)

Required columns:

| Column | Description |
|--------|-------------|
| `Tumor_R1_file_path` | Full path to tumor R1 FASTQ |
| `Tumor_R2_file_path` | Full path to tumor R2 FASTQ (leave empty for SE) |
| `Normal_R1_file_path` | Full path to matched normal R1 FASTQ (leave empty for tumor-only) |
| `Normal_R2_file_path` | Full path to matched normal R2 FASTQ |
| `Sample_name` | Unique sample ID |
| `Target_file_bed` | Path to target BED file |
| `Project` | Project name (same for all rows) |

##### Auto-generation script

Write an R script following this template. Replace the `<PLACEHOLDER>` patterns with the actual patterns inferred from the user's description. Ask the user where they want the scripts saved.

**Save the R script as `generate_sample_sheet.R`** and **also write an equivalent Python version as `generate_sample_sheet.py`** with the same logic. Both scripts should be saved to the user-specified directory (default: the project deliverables folder).

R template:

```r
library(tidyverse)

fastq_dir <- '/path/to/fastq/directory'
target_bed <- '/path/to/target.bed'   # resolved from user input
project_name <- 'PROJECT_NAME'

# List all FASTQ files recursively
all_files <- list.files(fastq_dir,
    pattern = '\\.fq\\.gz$|\\.fastq\\.gz$|\\.fq$|\\.fastq$',
    full.names = TRUE, recursive = TRUE)

# --- Replace these with patterns inferred from the user's description ---
# Tumor marker: e.g., 'T' from "T代表Tumor"
tumor_files <- all_files[str_detect(all_files, '<TUMOR_MARKER>')]
normal_files <- all_files[str_detect(all_files, '<NORMAL_MARKER>')]

# Split R1/R2: e.g., '_1' vs '_2' or '_R1' vs '_R2'
tumor_f1 <- tumor_files[str_detect(tumor_files, '<R1_MARKER>')]
tumor_f2 <- tumor_files[str_detect(tumor_files, '<R2_MARKER>')]
normal_f1 <- normal_files[str_detect(normal_files, '<R1_MARKER>')]
normal_f2 <- normal_files[str_detect(normal_files, '<R2_MARKER>')]

# Sample ID: e.g., 'MM-[0-9]+' from "MM-014加数字"
sample_id_pattern <- '<SAMPLE_ID_REGEX>'

tumor_info <- data.frame(
    Tumor_R1_file_path = tumor_f1,
    Tumor_R2_file_path = tumor_f2,
    Sample_name = str_extract(tumor_f1, sample_id_pattern),
    stringsAsFactors = FALSE
)

normal_info <- data.frame(
    Normal_R1_file_path = normal_f1,
    Normal_R2_file_path = normal_f2,
    Sample_name = str_extract(normal_f1, sample_id_pattern),
    stringsAsFactors = FALSE
)

# Join tumor and normal by sample ID
sample_sheet <- left_join(tumor_info, normal_info, by = 'Sample_name')

# Add constant columns
sample_sheet$Target_file_bed <- target_bed
sample_sheet$Project <- project_name

# Reorder columns
sample_sheet <- sample_sheet %>%
    select(Tumor_R1_file_path, Tumor_R2_file_path,
           Normal_R1_file_path, Normal_R2_file_path,
           Sample_name, Target_file_bed, Project)

write_csv(sample_sheet, 'sample_sheet.csv', quote = 'needed')
```

Python equivalent (uses `pandas` for clean DataFrame logic):

```python
#!/usr/bin/env python3
"""Generate sample_sheet.csv for Clindet WES/WGS/panel analysis."""
import pandas as pd
import os
import re
import sys

fastq_dir = '/path/to/fastq/directory'
target_bed = '/path/to/target.bed'
project_name = 'PROJECT_NAME'

# List all FASTQ files recursively
all_files = []
for root, dirs, files in os.walk(fastq_dir):
    for f in files:
        if f.endswith(('.fq.gz', '.fastq.gz', '.fq', '.fastq')):
            all_files.append(os.path.join(root, f))

# --- Replace these with patterns inferred from the user's description ---
tumor_pattern = re.compile(r'<TUMOR_MARKER>')
normal_pattern = re.compile(r'<NORMAL_MARKER>')
r1_pattern = re.compile(r'<R1_MARKER>')
r2_pattern = re.compile(r'<R2_MARKER>')
sample_id_pattern = re.compile(r'<SAMPLE_ID_REGEX>')

tumor_files = [f for f in all_files if tumor_pattern.search(f)]
normal_files = [f for f in all_files if normal_pattern.search(f)]

tumor_f1 = sorted([f for f in tumor_files if r1_pattern.search(f)])
tumor_f2 = sorted([f for f in tumor_files if r2_pattern.search(f)])
normal_f1 = sorted([f for f in normal_files if r1_pattern.search(f)])
normal_f2 = sorted([f for f in normal_files if r2_pattern.search(f)])

def extract_sample_id(file_list):
    return [m.group() if (m := sample_id_pattern.search(f)) else '' for f in file_list]

tumor_info = pd.DataFrame({
    'Tumor_R1_file_path': tumor_f1,
    'Tumor_R2_file_path': tumor_f2,
    'Sample_name': extract_sample_id(tumor_f1),
})
normal_info = pd.DataFrame({
    'Normal_R1_file_path': normal_f1,
    'Normal_R2_file_path': normal_f2,
    'Sample_name': extract_sample_id(normal_f1),
})

sample_sheet = tumor_info.merge(normal_info, on='Sample_name', how='left')
sample_sheet['Target_file_bed'] = target_bed
sample_sheet['Project'] = project_name
sample_sheet = sample_sheet[['Tumor_R1_file_path', 'Tumor_R2_file_path',
                             'Normal_R1_file_path', 'Normal_R2_file_path',
                             'Sample_name', 'Target_file_bed', 'Project']]

sample_sheet.to_csv('sample_sheet.csv', index=False)
print(f"Sample sheet written: {len(sample_sheet)} samples")
```

**Note:** If pandas is not available, use the standard library version instead (replace `pd.DataFrame` merge logic with `csv` module and dict lookup). Ask the user about their Python environment during the interview (#15).

**Adapt the scripts to the user's actual naming convention.** For example:
- If R1/R2 are distinguished by `_R1`/`_R2`, use those instead of `_1`/`_2`
- If the sample ID is before a delimiter (e.g., `SAMPLE001_T_R1.fq.gz`), adjust the regex to extract it accordingly
- If some samples are tumor-only (no normal), the merge/join will naturally produce `NaN` in Normal columns

**Run the script** using the user-specified R or Python interpreter (interview #15/#16) to generate `sample_sheet.csv`, then show the user a preview table for confirmation. Do NOT write the CSV manually. If the interpreter is unavailable, tell the user the script path and ask them to run it, then continue with other deliverables. Save both `generate_sample_sheet.R` and `generate_sample_sheet.py` to the scripts output directory.

##### Tumor-only samples

Samples without a matched normal will have `NA` in `Normal_R1_file_path` and `Normal_R2_file_path`. The pipeline handles these as unpaired samples automatically.

##### For targeted panel

The sample sheet format is identical to WES. Only the `Target_file_bed` value differs — it points to the panel-specific BED instead of a WES exome BED. The script structure is the same.

#### For RNA-seq

| Column | Description |
|--------|-------------|
| `R1_file_path` | Full path to R1 FASTQ (or single-end FASTQ) |
| `R2_file_path` | Full path to R2 FASTQ (leave empty for SE) |
| `Sample_name` | Unique sample ID |

Example:
```csv
R1_file_path,R2_file_path,Sample_name
/data/fastq/SAMPLE001_R1.fq.gz,/data/fastq/SAMPLE001_R2.fq.gz,SAMPLE001
/data/fastq/SAMPLE002_R1.fq.gz,,SAMPLE002
```

##### Auto-generation script

RNA is simpler than DNA — no tumor/normal pairing, no BED file. Write an R script and a Python equivalent. **Save as `generate_sample_sheet.R` and `generate_sample_sheet.py`** to the user-specified scripts directory.

R template:

```r
library(tidyverse)

fastq_dir <- '/path/to/fastq/directory'
project_name <- 'PROJECT_NAME'

# List all FASTQ files recursively
all_files <- list.files(fastq_dir,
    pattern = '\\.fq\\.gz$|\\.fastq\\.gz$|\\.fq$|\\.fastq$',
    full.names = TRUE, recursive = TRUE)

# --- Replace these with patterns inferred from the user's description ---
# R1 marker: e.g., '_R1', '_1', '_R1_001'
r1_files <- all_files[str_detect(all_files, '<R1_MARKER>')]
# R2 marker: e.g., '_R2', '_2', '_R2_001' (empty for SE)
r2_files <- all_files[str_detect(all_files, '<R2_MARKER>')]

# Sample ID: e.g., 'SAMPLE[0-9]+' or extract before the first marker
sample_id_pattern <- '<SAMPLE_ID_REGEX>'

sample_sheet <- data.frame(
    R1_file_path = r1_files,
    R2_file_path = r2_files[match(str_extract(r1_files, sample_id_pattern),
                                   str_extract(r2_files, sample_id_pattern))],
    Sample_name = str_extract(r1_files, sample_id_pattern),
    stringsAsFactors = FALSE
)

write_csv(sample_sheet, 'sample_sheet.csv')
```

Python equivalent (uses `pandas`):

```python
#!/usr/bin/env python3
"""Generate sample_sheet.csv for Clindet RNA-seq analysis."""
import pandas as pd
import os
import re

fastq_dir = '/path/to/fastq/directory'

all_files = []
for root, dirs, files in os.walk(fastq_dir):
    for f in files:
        if f.endswith(('.fq.gz', '.fastq.gz', '.fq', '.fastq')):
            all_files.append(os.path.join(root, f))

r1_pattern = re.compile(r'<R1_MARKER>')
r2_pattern = re.compile(r'<R2_MARKER>')
sample_id_pattern = re.compile(r'<SAMPLE_ID_REGEX>')

r1_files = sorted([f for f in all_files if r1_pattern.search(f)])
r2_files = sorted([f for f in all_files if r2_pattern.search(f)])

def extract_id(file_list):
    return [m.group() if (m := sample_id_pattern.search(f)) else '' for f in file_list]

r1_ids = extract_id(r1_files)
r2_ids = extract_id(r2_files)

sample_sheet = pd.DataFrame({
    'R1_file_path': r1_files,
    'Sample_name': r1_ids,
})
r2_df = pd.DataFrame({
    'R2_file_path': r2_files,
    'Sample_name': r2_ids,
})
sample_sheet = sample_sheet.merge(r2_df, on='Sample_name', how='left')
sample_sheet = sample_sheet[['R1_file_path', 'R2_file_path', 'Sample_name']]

sample_sheet.to_csv('sample_sheet.csv', index=False)
print(f"Sample sheet written: {len(sample_sheet)} samples")
```

Adapt the patterns to the user's naming convention. For single-end data, the `R2_file_path` column will be all empty (NaN). Save both `generate_sample_sheet.R` and `generate_sample_sheet.py` to the scripts output directory.

### Step 4: Generate deliverables folder

Ask the user for their name and where they want the generated scripts saved. Then create a project folder containing the deliverables:

```
<project_name>/
├── project_config.yaml
├── sample_sheet.csv
├── run_pipeline.sh
├── run_info.md
└── scripts/                    ← user-specified location (default: inside project folder)
    ├── generate_sample_sheet.R
    └── generate_sample_sheet.py
```

#### 4a. Generate `run_pipeline.sh`

Ask the user: **"Do you want to submit to a SLURM cluster or run locally?"**

- **SLURM cluster** — Use the background submission command:
  ```bash
  nohup snakemake -j 50 \
    --config run_type=<run_type> \
    --profile /path/to/clindet/workflow/config_slurm \
    --configfile /path/to/<project_name>/project_config.yaml \
    --rerun-triggers mtime --benchmark-extended \
    --use-singularity --singularity-args "--bind /public/home/:/public/home/,/public/ClinicalExam/lj_sih:/public/ClinicalExam/lj_sih" \
    --latency-wait 300 --use-conda --conda-frontend conda -k \
    >> /path/to/<project_name>/pipeline.log &
  ```

- **Local run** — Use the dry-run command first (remove `-n` when ready to execute):
  ```bash
  snakemake -c 30 \
    --config run_type=<run_type> \
    --configfile /path/to/<project_name>/project_config.yaml \
    --rerun-triggers mtime --benchmark-extended \
    --use-singularity --singularity-args "--bind /public/home/:/public/home/,/public/ClinicalExam/lj_sih:/public/ClinicalExam/lj_sih" \
    --latency-wait 300 --use-conda --conda-frontend conda -k -n
  ```

**`run_type` value:**
| Data type | `--config run_type` |
|-----------|-------------------|
| WES | `wes` |
| Targeted panel | `wes` |
| WGS | `wgs` |
| RNA-seq | `rna` |

Replace `/path/to/clindet/` with the actual path to the clindet installation (ask the user if unsure). Replace `/path/to/<project_name>/` with the actual output directory chosen by the user.

Write the command into `run_pipeline.sh` and make it executable with `chmod +x run_pipeline.sh`.

#### 4b. Generate `run_info.md`

Create a Markdown file that documents the analysis run. Include:

- **User**: the scientist's name (ask them during the interview)
- **Date**: current system time (use `date` command to get it)
- **Project**: project name
- **Run command**: the exact snakemake command (same as in `run_pipeline.sh`)

Format:

```markdown
# Analysis Run Info

- **User**: <user_name>
- **Date**: <current_system_time>
- **Project**: <project_name>
- **Genome**: <genome_version>
- **Run type**: <run_type>
- **Samples**: <number_of_samples>
- **SLURM/Local**: <slurm_or_local>

## Snakemake Command

```bash
<the exact snakemake command from run_pipeline.sh>
```
```

### Step 5: Present a summary

Before writing any files, confirm with the scientist:

1. **Pipeline overview** — Briefly describe what will be run: run type, genome version, number of samples (paired vs. unpaired), and which tools.
2. **Sample sheet preview** — Show a table of detected sample pairings.
3. **Ask for confirmation** — Are the selected tools and stages correct? Are the FASTQ paths right? SLURM or local run? Also confirm their name for the run info.
4. **Write all deliverables** into the project folder: `project_config.yaml`, `sample_sheet.csv`, `run_pipeline.sh`, `run_info.md`, and the `scripts/` directory with `generate_sample_sheet.R` and `generate_sample_sheet.py`.

## Available Software Reference

### Genome versions and species
| Genome | Species | Profile |
|--------|---------|---------|
| `b37`, `hg19`, `hg38` | Human | Full tool selection |
| `WBcel235` | C. elegans | Limited (basic SNV/CNV/SV) |
| `mm10`, `mm39`, `GRCm38`, `GRCm39` | Mouse | Limited (basic SNV/CNV/SV) |
| other | Unlisted | Minimal set only |

### Software profiles by species

**Before generating `project_config.yaml`, you MUST read the appropriate software profile:**
- **DNA runs (WES/WGS/panel):** `references/software_profiles.yaml`
- **RNA runs:** `references/software_profiles_rna.yaml`

These files are maintained by the expert user and define exactly which tools are allowed per species.

Selection rules:
1. **Human** — The user can choose any combination of tools from the full list. Present the options and let them decide.
2. **Non-human (C. elegans, mouse, etc.)** — Only the tools defined in the species profile are available. Do NOT offer tools outside this list. These are the validated defaults for that species.
3. **If the user requests a tool not in their species profile** — inform them it's not available for their species and suggest the closest alternative from the allowed list.
4. **Tumor/case report stages** (`conpair`, `case_report`) are human-specific. Do not enable them for non-human species.

### Analysis stages
| Stage | Description |
|-------|-------------|
| `conpair` | Cross-sample contamination / sample swap check |
| `call_mut` | Somatic SNV/indel mutation calling |
| `case_report` | Generate per-sample HTML cancer report |
| `multiqc` | Aggregate MultiQC report |

### Somatic SNV/indel callers
`HaplotypeCaller`, `strelkasomaticmanta`, `cgppindel`, `caveman`, `muse`, `deepvariant`, `Mutect2`, `sage`, `lofreq`, `vardict`, `varscan2`, `freebayes`, `sentieon`

### Germline callers
`strelkamanta`, `caveman`

### CNV callers
`purple`, `ASCAT`, `facets`, `sequenza`, `freec`, `exomedepth`, `dryclean`

### SV callers
`BRASS`, `delly`, `gridss`, `igcaller`, `linx`, `svaba`, `Manta`

### RNA quantification
`salmon`, `kallisto`, `RSEM`, `isofox`

### RNA fusion / immune
`arriba` (fusion), `TRUST4` (immune repertoire)
