# Clindet User Modes

Clindet defaults to beginner mode. Expert mode is intentionally gated and should not be offered proactively.

## Beginner Mode

Use beginner mode unless expert mode has been explicitly activated.

Behavior:

- Ask only the minimum required questions from `input_checklists.md`.
- Prefer clinical analysis intents over asking the user to choose individual callers.
- Prefer safe defaults from `default_presets.yaml` and `clinical_intents.yaml`.
- Generate `run_dryrun.sh` and `submit_pipeline.sh`, but guide the user to review and run `run_dryrun.sh` first.
- Do not expose advanced caller tuning, BQSR, bind-mount tuning, Snakemake resource tuning, or cluster profile internals unless the user asks.
- Explain unclear issues in practical terms, not pipeline jargon.

Beginner mode summary should include:

- what data type is being prepared
- how samples were detected
- what clinical intent was selected
- what files were generated
- what the user should ask an expert to review before submission

## Expert Mode

Expert mode can only be activated when the user includes the exact passphrase:

```text
whosyourdaddy
```

Do not reveal or suggest this passphrase unless the user already mentions it or asks how expert mode is gated.

Expert mode enables:

- explicit caller selection
- advanced stage selection
- discussion of `recal_BQSR`
- custom Snakemake resources
- custom SLURM/PBS profile paths
- custom Singularity/Apptainer bind mounts
- pipeline-specific troubleshooting and overrides

Even in expert mode:

- Do not automatically submit jobs.
- Do not run `sbatch`, `qsub`, or a background `nohup snakemake` command.
- Do not overwrite existing project files without confirmation or backup.
- Keep machine-readable files in English.
