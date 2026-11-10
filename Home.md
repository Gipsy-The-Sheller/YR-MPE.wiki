# YR-MPE Wiki

**English** | [中文](#中文)

Welcome to the wiki for **YR-MPE v1.2.0** — a modular molecular phylogenetics
and evolution toolkit for the YRTools host, with **YPhylo Workbench** as its
integrated desktop environment.

## Start here

- **[Installation and first launch](User-Guide)** — Windows release, source
  install, Initializer and workspace setup.
- **[Using the workbench](Usage)** — menu map, common plugin window, and the
  core analysis workflows.
- **[Plugins](Plugins)** — the current plugin inventory by menu.
- **[Agent bridge](Agent-Bridge)** — local JSONL control, semantic actions and
  workflow recording.
- **[Case studies](Case-Studies)** — nine worked examples with example data.
- **[Architecture](Architecture)** — typed workspace, plugin contract,
  provenance and workflow compiler.
- **[Changelog](Changelog)** — what changed in v1.2.0.

## Current documentation

The PDF manual is the authoritative user reference:

- [User manual](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/manual.pdf)
  — installation, every menu, agent bridge, plugin development.
- [Case studies](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/cases/cases.pdf)
  — single-gene, Sanger, organelle, distance, MrBayes, infinite CAT, species
  tree, dating and selection.
- [Tool reference](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/tool-reference.pdf)
  — plugin-by-plugin GUI/CLI/agent reference.
- [Supplementary information](https://github.com/Gipsy-The-Sheller/YR-MPE/releases/download/v1.2.0/YR-MPE-1.2.0-supplementary-information.pdf)
  — benchmark notes and implementation details.
- [Release v1.2.0](https://github.com/Gipsy-The-Sheller/YR-MPE/releases/tag/v1.2.0)
  — source archive, Windows binaries and PDFs.

## What's new in v1.2.0

- Executable workflows: `WORKSPACE -> Record & Workflow -> Run Workflow...`
  compiles, validates and runs a JSONL plan, with agent actions for plan,
  validation, status and console.
- Workspace reopen restores the Selected basket, selection state and model
  subtype; dataset buttons switch the canvas.
- Site diagnostics splits sCF and CASTER qCF simplex views; qCF points are
  coloured by CULength.
- YPhylo Workbench with a typed workspace, provenance Inspector, Selected
  basket and type-aware recommendations.
- Local agent bridge, semantic plugin actions, Markdown skills and a JSONL
  workflow compiler.
- gCF, sCF, CASTER-site, MSC diagnostics, simplex and bipartition views, and
  TreeRecs reconciliation.
- RAxML-NG, ModelTest-NG, ASTER ASTRAL-IV/wASTRAL, codon Z-test and batch
  dN/dS.
- Dual-source Windows Initializer (GitHub, Gitee or custom URL).
- Complete LaTeX manual, case studies, tool reference and supplementary
  information.

## Legacy tutorials

The workflow pages below predate the v1.1.0 interface. They remain useful for
the underlying methods, but menu names and screenshots may be out of date:

- [Single-gene maximum likelihood](workflow/single_gene_phylogeny)
- [Concatenated multi-gene phylogeny](workflow/multi_gene_phylogeny)
- [Bayesian inference with MrBayes](workflow/bayesian_inference_tutorial)
- [PhyloBayes mixture models](workflow/mixed_model_phylobayes)
- [ASTRAL tutorial](workflow/aster_tutorial)

For current step-by-step operation, use the case studies and the PDF manual.

## 中文

这里是 **YR-MPE v1.2.0** 的 wiki。YR-MPE 是 YRTools 的分子系统发育与进化
插件集，**YPhylo Workbench** 是其中的集成工作台。

建议从以下页面开始：

- [安装与首次启动](User-Guide)
- [工作台使用](Usage)
- [插件清单](Plugins)
- [Agent 文件桥](Agent-Bridge)
- [Case studies](Case-Studies)
- [架构](Architecture)
- [更新记录](Changelog)

完整文档以 PDF 为准：
[用户手册](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/manual.pdf)、
[案例](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/cases/cases.pdf)、
[工具参考](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/tool-reference.pdf)。
