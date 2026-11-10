# Changelog / 更新记录

## v1.2.0 — 2026-11-10

Source, Windows binaries and PDFs are on the
[release page](https://github.com/Gipsy-The-Sheller/YR-MPE/releases/tag/v1.2.0).

- **Workflow Runner**: `WORKSPACE -> Record & Workflow -> Run Workflow...`
  compiles, validates and executes a JSONL plan; placeholders are rebound to
  the files each tool actually produced.
- **Agent execution**: `workflow.inspect_plan`, `validate`, `run`, `stop`,
  `inspect_status` and `inspect_console`.
- **Workspace reopen**: Selected basket, selection state and model subtype
  survive a restart; dataset buttons switch the canvas.
- **Concordance**: separate sCF and CASTER qCF simplex views; qCF colour by
  CULength.
- **Cleanup**: removed the legacy multigene shell, Console PhyloBOT project
  and bundled iFlow runtime; application renamed to YPhylo Workbench.

## v1.1.0 — 2026-11-09

Preprint release. Source, Windows binaries and PDFs are on the
[release page](https://github.com/Gipsy-The-Sheller/YR-MPE/releases/tag/v1.1.0).

- **YPhylo Workbench**: typed workspace, provenance Inspector, Selected basket,
  type-aware recommendations and workflow preview.
- **Agent bridge**: local JSONL commands/responses/events, token protection,
  semantic plugin actions, Markdown skills and `control_bindings()`.
- **Workflow compiler**: `yrmpe.workflow.v1`, symbolic placeholders, DAG
  validation and editable preview.
- **Concordance/MSC**: gCF, sCF, CASTER-site q1–q3, gCF + ASTER CU, simplex,
  bipartition matrix and TreeRecs SVG reconciliation.
- **Inference and selection**: RAxML-NG, ModelTest-NG, ASTER ASTRAL-IV/wASTRAL,
  codon Z-test, batch dN/dS and IQ-TREE codon MLE.
- **Initializer**: GitHub/Gitee/custom binary source, safe archive extraction
  and 20-tool `config.template.json`.
- **Documentation**: complete user manual, nine case studies, tool reference
  and supplementary information.

## v0.3.0 — 2026-03-08

Multigene phylogeny; DecentTree; MPBoot; LSD2/MrBayes dating; BaCoCa C-value
saturation; ModelFinder; SeqDBG; p-distance.

## v0.2.0 — 2026-01-09

MrBayes-MPI-BEAGLE and PhyloBayes-MPI; IcyTree fixes; console plugin.

## v1.0.0 — 2026-03-08

Formal release of the previous package line (Windows binaries and bundled
dependencies). Superseded by v1.1.0.
