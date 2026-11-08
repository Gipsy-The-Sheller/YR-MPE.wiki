# Agent bridge and workflow recording / Agent 文件桥

**English** | [中文](#中文)

## English

YPhylo Workbench exposes the same semantic actions to a human and to an
external agent. The agent does not click coordinates or inject keystrokes. It
appends JSON commands to a local file bridge; the workbench executes them on
the Qt main thread and writes structured responses and events.

### Files

| File | Purpose |
|---|---|
| `commands.jsonl` | agent-to-workbench requests, one JSON object per line |
| `responses.jsonl` | one response per command, correlated by `id` |
| `events.jsonl` | progress, log lines, status changes and result-ready events |
| `control.json` | session metadata and the random token; read-only for the agent |
| `READY` | written when the workbench is accepting commands |

The bridge is **local-only**, **token-protected**, opens no network port and
exposes no arbitrary shell action. The token must not be copied into a
world-readable file or committed to a repository.

### Discovering the interface

Read-only surfaces:

- `workbench.menu` — toolbar tree and flat action list with IDs, paths, enabled
  and checked state;
- `workbench.workspace` — datasets, items, runs, streams and imports;
- `workbench.sidebar` — Selected basket, recommendations and Inspector actions;
- `workbench.skills` — skill catalog;
- `workbench.help_doc` — live help for one plugin, including current values,
  resolved values and command preview.

### Driving a plugin

Once a plugin window is open:

- `plugin.inspect_controls` — controls, values and CLI mappings;
- `plugin.modify_options` — change one or more options atomically;
- `plugin.run` — start;
- `plugin.stop` — request cancellation;
- `plugin.inspect_console` — read the console;
- `plugin.export_to_workspace` — materialise the typed result.

Tool-specific APIs (for example OrthoFinder) override the generic surface where
the tool has a richer contract.

### Minimal command sequence

```json
{"id":"open","op":"workbench.invoke_plugin","plugin":"mafft",
 "input":{"item_id":"seq_001"}}
{"id":"set","op":"plugin.modify_options",
 "options":{"mode":"Auto mode (--auto)","direction":"--adjustdirection"}}
{"id":"run","op":"plugin.run"}
{"id":"export","op":"plugin.export_to_workspace"}
```

Poll `responses.jsonl` and `events.jsonl` until the run reaches a terminal
state. Do not busy-wait on stdout.

### Workflow recording

A run log records what happened; a workflow specification records what should
happen next.

```json
{"schema":"yrmpe.workflow.v1","kind":"workflow",
 "name":"sanger-demo","inputs":{"raw":"raw.fas"}}
{"id":"mafft","op":"mafft.run",
 "outputs":{"alignment":"work/aligned.fas"},
 "params":{"input":"raw.fas","output":"work/aligned.fas",
           "direction":"--adjustdirection"}}
{"id":"tree","op":"iqtree3.run",
 "outputs":{"tree":"work/tree.nwk"},
 "params":{"msa":"work/aligned.fas","model":"MFP",
           "output":"work/tree.nwk"}}
```

The compiler drops read-only and failed steps, assigns symbolic placeholders,
rewrites inputs and validates the DAG. The preview is also an editor: clicking
a tool opens its plugin in workflow mode and **Close & Apply** returns the
configuration instead of launching a second run.

### Safety

- Local-only; no network port; no arbitrary shell.
- Long runs are asynchronous; ask for status rather than assuming failure.
- Human review remains necessary for biological interpretation.
- Hidden benchmark truth, reference trees and tokens are not agent context.

The full protocol is described in the
[user manual](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/manual.pdf),
Chapter 13.

## 中文

YPhylo Workbench 通过本地 JSONL 文件桥把同一套语义动作暴露给外部 agent。
`commands.jsonl` 写命令，`responses.jsonl`/`events.jsonl` 返回响应和事件；
`control.json` 保存 token，`READY` 表示可以接收命令。桥不开放网络端口、不执行
任意 shell，且必须带 token。

常用动作：`workbench.menu/workspace/sidebar/skills/help_doc` 读取状态；
`plugin.inspect_controls/modify_options/run/stop/inspect_console/export_to_workspace`
驱动插件。workflow 以 `yrmpe.workflow.v1` JSONL 记录，可编译成带占位符的 DAG
并在 Workflow Preview 中编辑。
