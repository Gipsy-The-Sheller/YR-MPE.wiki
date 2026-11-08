# Architecture / 系统架构

**English** | [中文](#中文)

## English

### Layers

```
YRTools host
  └── YPhylo Workbench (platforms/mpea.py)
        ├── menu / toolbar / actions
        ├── workspace grid, Inspector, Selected basket
        └── plugin manager
              ├── BasePlugin + BaseProcessThread
              ├── ResultSpec → typed workspace items
              └── skills / control_bindings
        ├── local agent bridge (commands/responses/events JSONL)
        └── workflow compiler (JSONL → validated DAG → preview)
```

### Plugin contract

An analysis plugin subclasses `BasePlugin` and, when it runs an external
program, implements a `BaseProcessThread` subclass. The plugin declares:

- `tool_name`, citation keys, input/output types and `plugin_path`;
- the input, output, console and citation tabs;
- `control_bindings()` for every GUI control that maps to a CLI option;
- `run_analysis()` / `stop_analysis()`.

The process thread emits progress, console output, a parsed result, finished
output paths and errors. External processes must use `run_hidden()` or
`popen_hidden()` so `pythonw` does not allocate a console window.

### Result and workspace model

A plugin returns a `ResultSpec`:

- stable lowercase `source`;
- one or more `DatasetSpec` objects with typed items;
- artifact paths, machine-readable summary, warnings and schema version.

The host validates the spec and creates workspace items. The plugin does not
mutate the workspace directly and does not invent run IDs; the host owns the
run/provenance record.

Workspace objects are typed: sequence, alignment, model, distance matrix,
tree, tree set, chain, table, dataset. Selection has three states: active
(green), multi-selection (blue) and the Selected basket. The Inspector renders
the forward provenance DAG (input → run → output).

### Agent bridge

The bridge is a directory, not a network service:

| File | Role |
|---|---|
| `commands.jsonl` | agent → workbench requests |
| `responses.jsonl` | one response per command, correlated by `id` |
| `events.jsonl` | progress, status and result-ready events |
| `control.json` | session metadata and random token |
| `READY` | written when commands are accepted |

The GUI polls the bridge on the Qt main thread. A plugin can expose generic
actions (`inspect_controls`, `modify_options`, `run`, `stop`,
`inspect_console`, `export_to_workspace`) or a richer tool-specific API (the
OrthoFinder pattern: `inspect_options`, `modify_options`, `status`, `console`,
`preview_results`, `actions`, `agent_invoke`).

### Workflow compiler

A workflow JSONL file (`yrmpe.workflow.v1`) declares steps and outputs. The
compiler:

1. drops read-only discovery actions and failed steps;
2. assigns symbolic placeholders to outputs;
3. rewrites matching inputs;
4. validates the DAG for duplicate producers, unknown placeholders and cycles;
5. renders data/tool nodes and orthogonal artifact edges in the preview.

Clicking a tool node opens its plugin in workflow mode; the Run button becomes
**Close & Apply**.

### Threading and subprocess rules

- All external processes run in a `QThread`/`BaseProcessThread`, never on the
  GUI thread.
- Widgets and dialogs are touched only on the GUI thread.
- Argument lists, explicit `cwd`, hidden subprocess helpers and return-code
  based failure classification are mandatory.
- A run can be stopped; a plugin must not close while a worker is active.

### Documentation and skills

Each plugin ships a Markdown skill under `YR_MPE/skills/` and a citation key.
The skill and `control_bindings()` are the source of truth for the manual,
the tool reference and the agent. The maintained development standard is
[`docs/plugin-development-standard.md`](https://github.com/Gipsy-The-Sheller/YR-MPE/blob/main/docs/plugin-development-standard.md).

## 中文

YR-MPE 分为 YRTools 宿主、YPhylo Workbench、插件契约、typed workspace、
agent 文件桥和 workflow 编译器。插件通过 `ResultSpec` 返回结果，由 host
创建 workspace 对象和 provenance；插件不直接改 workspace，也不伪造 run id。
外部进程统一在后台线程中通过 hidden subprocess 启动。每个插件必须有 skill
文件和 `control_bindings()`，供 manual、tool reference 和 agent 共用。
