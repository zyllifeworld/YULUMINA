<p align="center">
  <img src="logo_Yulumina.png" alt="YULUMINA logo" width="360">
</p>

# YULUMINA

[English](README.md)

YULUMINA 是张宇亮（Zhang Yuliang）的个人知识库，以面向生物信息工作流的 LLM Skill 仓库形式组织。

这个 repo 用来沉淀可被大语言模型调用、复用和逐步优化的生物信息分析技能。每个 skill 都尽量把真实分析流程拆成清晰的对话采集、参数约束、文件生成、运行命令和质量检查步骤，让 LLM 不只是“回答问题”，而是能协助完成更接近实际科研工作的配置与执行。

当前第一个 skill 是 `clindet`，用于辅助配置和运行 Clindet Snakemake pipeline。

## 名字

`YULUMINA` 里有一个小小的个人和生物信息双关：`YU` 来自 Yuliang，`lumina` 有光和照亮的意味，呼应张宇亮名字里的“亮”；同时它也让人联想到 Illumina，这是许多 NGS 工作流背后的核心测序平台之一。

## 仓库结构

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

`clindet-workspace/` 是本地测试目录，不属于正式 skill 内容，已在 `.gitignore` 中忽略。

## Skills

### `clindet`

`clindet` 是 YULUMINA 的第一个生物信息 skill，用于帮助科研人员根据测序实验信息生成 Clindet pipeline 的运行项目。

它目前覆盖：

- WES / WGS / targeted panel / RNA-seq 分析场景
- human 和 non-human 两类分析模式，具体工具限制来自维护的 profile
- 支持英文和中文指令输入，默认生成更国际化、以英文为主的交付文件
- 默认新手模式，并提供受控开启的专家模式
- 面向临床分析意图的 presets，减少新手直接选择 caller 的负担
- FASTQ 样本命名规则推断和 data sanity report 生成
- 测序类型、物种、基因组版本、FASTQ 路径、命名规则、BED 文件、项目名、输出路径、分析步骤和计算环境的对话采集
- 基于软件 profile 的物种感知工具选择
- 通过生成 R/Python 脚本自动构建 sample sheet
- `project_config.yaml` 生成
- `run_dryrun.sh` 和 `submit_pipeline.sh` 生成，但不自动提交集群任务
- `run_info.md` 运行记录生成
- `data_sanity_report.md` 生成，方便新手和 HPC 用户复核
- 针对非人类数据的风险提示和工具限制
- 通过 `evals/evals.json` 维护基础行为评测用例

核心文件：

- `clindet/SKILL.md`: skill 的主入口文件，定义触发场景、安全规则、工作流顺序和必读 references
- `clindet/references/user_modes.md`: 新手模式、专家模式和专家模式 gate
- `clindet/references/clinical_intents.yaml`: 面向临床分析意图的 presets
- `clindet/references/input_checklists.md`: 必要输入项和访谈状态规则
- `clindet/references/project_config_rules.md`: 生成 config YAML 的格式规则
- `clindet/references/sample_naming_wizard.md`: FASTQ 命名规则推断和配对预览规则
- `clindet/references/sample_sheet_rules.md`: sample sheet 校验规则和脚本要求
- `clindet/references/run_type_matrix.md`: run type 映射、输出目录约定和运行命令模板
- `clindet/references/data_sanity_report.md`: data sanity report 结构
- `clindet/references/default_presets.yaml`: human 和 non-human 默认分析 preset
- `clindet/references/software_profiles.yaml`: DNA 分析可用软件列表和物种限制
- `clindet/references/software_profiles_rna.yaml`: RNA 分析可用软件列表和物种限制
- `clindet/evals/evals.json`: 用于验证 skill 行为的测试提示和期望输出

## 设计原则

YULUMINA 的目标不是把所有知识写成静态文档，而是把生物信息分析经验整理成 LLM 可以稳定执行的操作协议。

核心原则：

- **Conversation first**: 先通过对话收集实验设计、样本结构、路径、基因组版本和计算环境
- **Explicit constraints**: 对关键参数进行显式确认，尤其是 species、genome version、BED 文件和测序类型
- **Reproducible outputs**: 生成可复用的配置文件、sample sheet、运行脚本和运行记录
- **No silent assumptions**: 对高风险推断保持克制，例如不能仅根据 BED 文件名自动认定 genome version
- **Reference-backed choices**: 工具选择应来自 `references/` 中维护的 profile，而不是临时发挥
- **Evaluable behavior**: 每个 skill 都应逐步补充 evals，用真实 prompt 验证关键行为
- **English-first internationalization**: 支持双语输入，但生成文件和技术输出默认保持英文为主，方便国际化协作

## 安装

每个 skill 独立存放在子目录中。将仓库 clone 到任意路径，再用符号链接将 skill 目录挂到 LLM 工具的 skills 目录下。这样做的好处是仓库可以继续留在开发路径中做版本管理，工具侧通过 symlink 自动同步。

### Claude Code

```bash
git clone https://github.com/<user>/YULUMINA.git /your/preferred/path/YULUMINA
ln -s /your/preferred/path/YULUMINA/clindet ~/.claude/skills/clindet
```

Claude Code 会自动扫描 `~/.claude/skills/` 下的 skill，并跟随符号链接。重启 Claude Code 后，提到 NGS 分析相关任务即可触发 `clindet` 技能。

### OpenAI Codex CLI

```bash
git clone https://github.com/<user>/YULUMINA.git /your/preferred/path/YULUMINA
ln -s /your/preferred/path/YULUMINA/clindet ~/.codex/skills/clindet
```

### 手动安装（任意 LLM 工具）

```bash
git clone https://github.com/<user>/YULUMINA.git
```

将工具指向 `clindet/SKILL.md` 作为 skill 入口文件。注意保持 `clindet/` 目录结构不变，skill 运行时会读取同目录下的 `references/`。

## 开发流程

建议开发一个新 skill 时使用类似结构：

```text
skill-name/
├── SKILL.md
├── evals/
│   └── evals.json
└── references/
    └── ...
```

开发节奏可以是：

1. 在 `SKILL.md` 中定义 skill 的触发条件和工作流
2. 把物种、软件、路径模板、参数约束等稳定知识放入 `references/`
3. 用 `evals/` 记录典型用户请求和期望行为
4. 在测试 workspace 中试跑，确认生成文件和命令符合预期
5. 把稳定经验回写到 skill，并持续收紧边界条件

## Roadmap

- 优化 `clindet` 的 sample sheet 生成逻辑和异常处理
- 增加更多 Clindet 真实场景 evals
- 为常见 NGS 和生物信息分析任务拆分更多独立 skill
- 增加统一的 skill 模板、命名规范和评测规范
- 整理个人生物信息工具链、参考路径和最佳实践

## Status

This repository is under active personal development.

当前内容主要服务于个人生物信息工作流建设，接口、结构和 skill 规范都会随着实际使用继续迭代。

## 许可证

本仓库原创的 Skill、配置模板、脚本和文档采用 [MIT License](LICENSE) 发布。Skill 中引用或调用的第三方软件仍遵循各自的许可证，本仓库不改变或重新授权这些软件。
