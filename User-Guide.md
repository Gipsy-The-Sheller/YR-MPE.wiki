# Installation and first launch / 安装与首次启动

**English** | [中文](#中文)

## English

### Requirements

- 64-bit Windows 10/11 for the packaged binaries.
- Python 3.8+ with PyQt5 (including QtWebEngine), Biopython, NumPy, pandas and
  matplotlib for source use.
- A persistent writable workspace for MrBayes/PhyloBayes and long runs.
- 8 GB RAM for single-gene work; 16 GB or more for partitioned phylogenomics
  and Bayesian analyses.

Linux and macOS can run the Python plugins and user-supplied binaries, but the
bundled Windows executables and the MPI/BEAGLE setup are Windows-specific.

### Windows release (recommended)

1. Download the [YRTools](https://github.com/Gipsy-The-Sheller/YRTools)
   release and extract it to a writable folder.
2. Download the YR-MPE **v1.1.0 source archive** from the
   [release page](https://github.com/Gipsy-The-Sheller/YR-MPE/releases/tag/v1.1.0).
   Extract it so the repository root is
   `<YRTools_root>/plugins/YR-MPE/`.
3. Either extract `YR-MPE-bins-win64.zip` at the `YR_MPE/` level so its `bin/`
   directory merges into `YR_MPE/bin`, or let the Initializer download it.
4. Run `launcher.vbs` in the YRTools root. If VBScript is blocked, run
   `python main.py`.
5. Open **YPhylo Workbench** from the YR-MPE sidebar.

The `YR-MPE` folder must keep its internal structure (`YR_MPE/`, `bin/`,
`settings.json`, `config.json`). Do not move individual binaries out of
`YR_MPE/bin`.

### Initializer

On first launch, YR-MPE checks whether `YR_MPE/config.json` exists and every
configured executable resolves. If not, the Initializer opens:

1. **License** — GPL-3.0.
2. **Installation path** — usually `YR-MPE`.
3. **Bundled Windows binaries** — choose GitHub, Gitee or a custom URL. The
   archive is extracted into `YR_MPE/bin`; `.zip` and `.tar.gz` are accepted.
4. **Tool configuration** — Auto Config checks bundled tools first, then PATH;
   Manual Config lets you browse to each executable.
5. **Finish & Install** — writes `settings.json` and `YR_MPE/config.json`.

The default mirrors are in `binary_sources.json`; edit that file to add an
institutional mirror. A pre-built release may already include a working
`config.json`, so the wizard may not appear.

### From source

```bash
git clone https://github.com/Gipsy-The-Sheller/YRTools.git
git clone https://github.com/Gipsy-The-Sheller/YR-MPE.git YRTools/plugins/YR-MPE
cd YRTools
python main.py
```

Then run the Initializer and configure external binaries. The bundled
binaries are not required to start the workbench, but analysis plugins need
their executables.

### First workspace

Choose **WORKSPACE → Select Workspace → Select Folder**. A persistent
workspace stores `workspace.json`, imports, runs and artifacts; reopening the
project restores the analysis state. Temporary mode is convenient for a quick
look but is not suitable for Bayesian runs or provenance.

### Troubleshooting

- **Executable not found** — run Auto Config, or edit the entry in
  `YR_MPE/config.json`. Verify the binary with `--version`.
- **Bayesian run refuses to start** — select a persistent workspace first.
- **Long run appears frozen** — the window is non-modal; check the Console and
  the `.mcmc`/`.trace` file before stopping.
- **MPI oversubscription** — set Runs × Chains to a number the CPU can serve.
- **DecentTree failure on a matrix** — use the IQ-TREE NJ tree as a fallback
  and record which program produced the figure.

## 中文

Windows 用户建议直接使用 v1.1.0 release：把源码解压到
`<YRTools_root>/plugins/YR-MPE/`，把 `YR-MPE-bins-win64.zip` 解压到
`YR_MPE/`（使其中的 `bin/` 与 `YR_MPE/bin` 合并），然后运行 YRTools 的 `launcher.vbs`。首次启动时 Initializer
可从 GitHub/Gitee/自定义 URL 下载 binaries，并写入 `config.json`。

源码运行需要 Python 3.8+、PyQt5、Biopython、NumPy、pandas 和 matplotlib。
MrBayes/PhyloBayes 必须使用持久 workspace。完整步骤见 PDF 用户手册。
