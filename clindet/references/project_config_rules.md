# Project Config YAML Rules

These rules apply to the generated `project_config.yaml`.

## YAML Formatting

Write `project_config.yaml` as valid YAML. Both block-style lists and flow-style lists are accepted by YAML/Snakemake, but generated configs should prefer block-style lists because they are easier to review and edit.

Preferred style:

```yaml
project:
  output_dir: '/public/ClinicalExam/lj_sih/projects/project_KOA/KOA'
  genome_version: 'mm10'
  recal_BQSR: False
  vcf2maf: 'raw'
  sample_sheet: '/public/ClinicalExam/lj_sih/projects/project_KOA/KOA_RNA.csv'

run_params:
  stages:
    - salmon
    - RSEM
    - kallisto
  rna_caller_list:
    - default
```

Flow-style lists are valid YAML and may be accepted by the pipeline:

```yaml
stages: [salmon, RSEM, kallisto]
```

However, prefer block-style lists for generated `project_config.yaml` unless preserving an existing user-provided style.

## Empty Lists

If a config key is required but has no selected values, write an explicit empty YAML list:

```yaml
somatic_cnv_list: []
somatic_sv_list: []
rna_caller_list: []
```

Do not invent placeholder values such as `none`, `NA`, `null`, or commented pseudo-values unless the user or pipeline explicitly requires them for that key.

## Quoting

- Quote paths and genome versions with single quotes.
- Keep booleans as YAML booleans, for example `recal_BQSR: False`.
- Keep tool names unquoted unless a name contains special YAML characters.

## Comments

- Do not include commented-out alternative `sample_sheet` paths in generated production configs.
- Add comments only when they clarify a user-facing choice.
- Do not include unused caller sections just to show options.

## RNA Example

```yaml
project:
  output_dir: '<output_dir>/<project_name>'
  genome_version: '<genome_version>'
  recal_BQSR: False
  vcf2maf: 'raw'
  sample_sheet: '<project_folder>/sample_sheet.csv'

run_params:
  stages:
    - salmon
    - RSEM
    - kallisto
  rna_caller_list:
    - default
```

## DNA Example With Empty Lists

```yaml
project:
  output_dir: '<output_dir>/<project_name>'
  genome_version: '<genome_version>'
  recal_BQSR: False
  vcf2maf: 'raw'
  sample_sheet: '<project_folder>/sample_sheet.csv'

run_params:
  stages:
    - call_mut
  somatic_caller_list:
    - Mutect2
  somatic_cnv_list: []
  somatic_sv_list: []
  purple_sv: svaba
```
