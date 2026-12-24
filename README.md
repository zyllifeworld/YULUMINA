<p align="center">
  <img src="logo_Yulumina.png" alt="YULUMINA logo" width="360">
</p>

# YULUMINA

[中文版](README.zh-CN.md)

YULUMINA is the personal knowledge base of 张宇亮 (Zhang Yuliang), organized as an LLM skill repository for bioinformatics workflows.

It is designed to collect, refine, and evaluate domain-specific skills that help large language models work more reliably on practical bioinformatics tasks. Each skill turns real analysis experience into a structured operating protocol: what to ask, what to verify, which references to use, what files to generate, and how to make the output reproducible.

The first skill in this repository is `clindet`, a helper skill for configuring and running the Clindet Snakemake pipeline.

## Name

`YULUMINA` carries a small personal and bioinformatics pun: `YU` comes from Yuliang, while `lumina` evokes light and illumination, echoing the meaning of `亮` in 张宇亮. It also nods to Illumina, one of the central sequencing platforms behind many NGS workflows.

## Repository Layout

```text
YULUMINA/
├── README.md
├── README.zh-CN.md
├── logo_Yulumina.png
├── logo.png
└── clindet/
    ├── SKILL.md
    ├── evals/
    │   └── evals.json
    └── references/
        ├── clinical_intents.yaml
        ├── data_sanity_report.md
        ├── default_presets.yaml
        ├── input_checklists.md
        ├── project_config_rules.md
        ├── run_type_matrix.md
        ├── sample_naming_wizard.md
        ├── sample_sheet_rules.md
        ├── software_profiles.yaml
        ├── user_modes.md
        └── software_profiles_rna.yaml
```

`clindet-workspace/` is a local testing workspace and is intentionally ignored by git.

## Skills

### `clindet`

`clindet` is the first YULUMINA skill. It helps scientists turn sequencing experiment details into a runnable Clindet project.

It currently supports:

- WES, WGS, targeted panel, and RNA-seq scenarios
- Human and non-human analysis modes, with detailed tool restrictions from maintained profiles
- English and Chinese user instructions, with English-first deliverables for international readability
- Beginner-first interaction with gated expert mode
- Clinical intent presets for common beginner requests
- FASTQ sample naming wizard and data sanity report generation
- Interactive collection of sequencing type, species, genome version, FASTQ location, naming rules, BED files, project name, output directory, analysis steps, and compute environment
- Species-aware tool selection using maintained software profiles
- Automated sample sheet generation through generated R/Python scripts
- `project_config.yaml` generation
- `run_dryrun.sh` and `submit_pipeline.sh` generation, with no automatic cluster submission
- `run_info.md` run summary generation
- `data_sanity_report.md` generation for beginner/HPC review
- Risk warnings and tool restrictions for non-human analyses
- Basic behavior evaluation through `evals/evals.json`

Key files:

- `clindet/SKILL.md`: the main skill entry point, including triggers, safety rules, workflow order, and required references
- `clindet/references/user_modes.md`: beginner mode, expert mode, and expert-mode gate
- `clindet/references/clinical_intents.yaml`: beginner-friendly clinical intent presets
- `clindet/references/input_checklists.md`: required inputs and interview state rules
- `clindet/references/project_config_rules.md`: generated config YAML formatting rules
- `clindet/references/sample_naming_wizard.md`: FASTQ naming inference and pairing review rules
- `clindet/references/sample_sheet_rules.md`: sample sheet validation rules and script requirements
- `clindet/references/run_type_matrix.md`: run type mapping, output folder contract, and command templates
- `clindet/references/data_sanity_report.md`: data sanity report structure
- `clindet/references/default_presets.yaml`: default human and non-human workflow presets
- `clindet/references/software_profiles.yaml`: available DNA analysis tools and species-specific restrictions
- `clindet/references/software_profiles_rna.yaml`: available RNA analysis tools and species-specific restrictions
- `clindet/evals/evals.json`: representative prompts and expected behaviors for regression testing

## Design Principles

YULUMINA is not meant to be a static knowledge dump. Its goal is to encode bioinformatics practice into skill files that an LLM can follow consistently.

Core principles:

- **Conversation first**: collect experiment design, sample structure, file paths, genome version, and compute environment before generating files
- **Explicit constraints**: confirm high-risk parameters such as species, genome version, BED file compatibility, and sequencing type
- **Reproducible outputs**: generate reusable config files, sample sheets, run scripts, and run summaries
- **No silent assumptions**: avoid guessing critical values such as genome version from filenames alone
- **Reference-backed choices**: select software and parameters from maintained files under `references/`
- **Evaluable behavior**: keep representative prompts and expected outcomes in `evals/`
- **English-first internationalization**: accept bilingual instructions while keeping generated files and technical outputs internationally readable

## Installation

Each skill lives in its own subdirectory. Clone the repo anywhere and symlink the skill into your LLM tool's skills directory. Symlinks let you keep the repo at your preferred development path while the tool discovers the skill automatically.

### Claude Code

```bash
git clone https://github.com/<user>/YULUMINA.git /your/preferred/path/YULUMINA
ln -s /your/preferred/path/YULUMINA/clindet ~/.claude/skills/clindet
```

Claude Code auto-discovers skills under `~/.claude/skills/` and follows symlinks. Restart Claude Code and the `clindet` skill will trigger when you mention NGS analysis.

### OpenAI Codex CLI

```bash
git clone https://github.com/<user>/YULUMINA.git /your/preferred/path/YULUMINA
ln -s /your/preferred/path/YULUMINA/clindet ~/.codex/skills/clindet
```

### Manual (any LLM tool)

```bash
git clone https://github.com/<user>/YULUMINA.git
```

Point your tool to `clindet/SKILL.md`. Keep the `clindet/` folder structure intact — the skill reads its own `references/` directory at runtime.

## Development Workflow

A typical skill should follow this structure:

```text
skill-name/
├── SKILL.md
├── evals/
│   └── evals.json
└── references/
    └── ...
```

Suggested workflow:

1. Define the trigger conditions and end-to-end workflow in `SKILL.md`
2. Move stable domain knowledge, tool profiles, path templates, and constraints into `references/`
3. Add realistic prompts and expected behavior to `evals/`
4. Test the skill in a separate workspace
5. Fold lessons from real use back into the skill specification

## Roadmap

- Improve `clindet` sample sheet generation and edge-case handling
- Add more real-world Clindet eval cases
- Build additional skills for common NGS and bioinformatics workflows
- Add a shared skill template and naming convention
- Organize personal bioinformatics toolchains, reference paths, and best practices

## Status

This repository is under active personal development. Interfaces, folder structure, and skill conventions may change as the skills are tested against real analysis tasks.

## License

The original skills, configuration templates, scripts, and documentation in this repository are released under the [MIT License](LICENSE). Third-party software referenced or invoked by the skills remains subject to its own license terms; it is not relicensed by this repository.
