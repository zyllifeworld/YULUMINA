# Clindet Run Type Matrix

Use this table to map user language to Clindet `run_type`, sample sheet layout, and BED requirements.

| User run type | `--config run_type` | Needs target BED | Read layout | Sample sheet layout | Notes |
|---|---|---:|---|---|
| WES | `wes` | yes | paired-end only | DNA | Exome BED must match genome version. |
| Targeted panel | `wes` | yes | paired-end only | DNA | Panel runs use the WES wrapper with a panel-specific BED. |
| WGS | `wgs` | optional | paired-end only | DNA | Leave BED empty unless local Clindet requires a genome BED. |
| RNA-seq | `rna` | no | paired-end or single-end | RNA | No tumor/normal pairing, no CNV/SV lists. |

## Output Folder Contract

Create deliverables under:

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

Use this same project folder path consistently:

- `project.sample_sheet` in `project_config.yaml` points to `<output_dir>/<project_name>/sample_sheet.csv`.
- `run_dryrun.sh` writes logs to `<output_dir>/<project_name>/dryrun.log`.
- `submit_pipeline.sh` writes logs to `<output_dir>/<project_name>/pipeline.log`.
- generated sample sheet scripts write to `<output_dir>/<project_name>/sample_sheet.csv`.

## Execution Mode Defaults

- Local mode defaults to dry-run with `-n`.
- Always generate `run_dryrun.sh`.
- Generate `submit_pipeline.sh` for expert review only.
- Do not automatically submit SLURM/PBS jobs.
- This skill must not run `sbatch`, `qsub`, or background `nohup snakemake` submission commands.

## Command Templates

`run_dryrun.sh`:

```bash
snakemake -c 30 \
  --config run_type=<run_type> \
  --configfile <project_folder>/project_config.yaml \
  --rerun-triggers mtime --benchmark-extended \
  --use-singularity --singularity-args "<bind_args>" \
  --latency-wait 300 --use-conda --conda-frontend conda -k -n \
  > <project_folder>/dryrun.log 2>&1
```

`submit_pipeline.sh` for SLURM expert review:

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "Review this command with an experienced Clindet/HPC user before running."
echo "This script was generated but not submitted automatically."

nohup snakemake -j 50 \
  --config run_type=<run_type> \
  --profile <clindet_path>/workflow/config_slurm \
  --configfile <project_folder>/project_config.yaml \
  --rerun-triggers mtime --benchmark-extended \
  --use-singularity --singularity-args "<bind_args>" \
  --latency-wait 300 --use-conda --conda-frontend conda -k \
  >> <project_folder>/pipeline.log &
```

Replace `<bind_args>` with the user's local bind mounts. If unknown, ask or leave a clearly marked placeholder in the script.

If validation has any `BLOCKED` item, do not write a runnable submit command. Instead, write `submit_pipeline.sh` as a review placeholder with comments explaining what must be fixed.
