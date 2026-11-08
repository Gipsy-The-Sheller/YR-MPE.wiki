> **Legacy page.** This plugin note predates YR-MPE v1.1.0. The current reference is the [tool reference](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/tool-reference.pdf) and [user manual](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/manual.pdf).

# Usage: Clustal Omega

[English](#English) | [中文](#中文)

![](https://img.shields.io/badge/sort-multiple_sequence_alignment-blue.svg)
![](https://img.shields.io/badge/license-GPL_2.0-green.svg)

<img src="../YR_MPE/icons/align.svg" width="auto" height="25"/><img src="../YR_MPE/icons/alignby.svg" width="auto" height="25"/><img src="../YR_MPE/icons/software/clustalo.svg" width="auto" height="25"/>

## English

> [!important]
>
> If you use Clustal Omega in your research, please cite the following article, as you can find it at the plugin's `Citation` tab:
>
> Sievers F, Wilm A, Dineen D, et al. Fast, scalable generation of high-quality protein multiple sequence alignments using Clustal Omega. <i>Mol Syst Biol.</i> 2011;7:539. Published 2011 Oct 11. DOI: <a href="https://doi.org/10.1038/msb.2011.75">10.1038/msb.2011.75</a>
>
> The official web site of Clustal Omega is: http://www.clustal.org/omega/ , where you can get a copy of Clustal Omega binary file.

`Clustal Omega` is the newest version of the [progressive multiple sequence alignment](../algorithms/alignment/progressive) algorithm `Clustal`. To use `Clusta Omega` in `YR-MPE`, 

1. open the `Clustal Omega` plugin in `YR-MPE / Alignment` at `YRTools`' side bar,
2. or at `YR-MPEA`'s `Align / Align by... / Clustal Omega` menu to invoke a pop-up plugin dialog.

To align `DNA / RNA / Protein` sequences in `Clustal Omega`, 

1. click `Browse Files...` button at `Input / Output` group in default `Input & Parameters` group,
2. and then select a [**FASTA file**](../file_format/FASTA) to align. Multiple selection is enabled. In that case `Clustal Omega` plugin will align each file in order.
3. The default `Save to...` strategy will generate an aligned FASTA file in the original directory, with the suffix `_clustal`  (suffix can be customized).
4. Then click `Run Clustal Omega` button. Once the alignments are all completed, you will be informed by a messagebox.

For any bug shoot, refer to the logs in `Console` tab.

## 中文

> [!important]
>
> 若您的研究中使用了 Clustal Omega，请引用以下文章。您也可以在插件的 `Citation` 标签页中找到此信息：
>
> Sievers F, Wilm A, Dineen D, et al. Fast, scalable generation of high-quality protein multiple sequence alignments using Clustal Omega. <i>Mol Syst Biol.</i> 2011;7:539. Published 2011 Oct 11. DOI: <a href="https://doi.org/10.1038/msb.2011.75">10.1038/msb.2011.75</a>
>
> Clustal Omega 的官方网站为：http://www.clustal.org/omega/，您可以在该网站获取 Clustal Omega 的二进制程序文件。

`Clustal Omega` 是[渐进式多序列比对](../algorithms/alignment/progressive)算法 `Clustal` 的最新版本。若要在 `YR-MPE` 中使用 `Clustal Omega`，您可以通过以下两种方式打开插件对话框：
1.  在 `YRTools` 侧边栏的 `YR-MPE / Alignment` 中找到 `Clustal Omega` 插件。
2.  在 `YR-MPEA` 的 `Align / Align by... / Clustal Omega` 菜单中点击。

使用 `Clustal Omega` 比对 `DNA / RNA / 蛋白质` 序列的步骤如下：
1.  在默认的 `Input & Parameters` 分组中，找到 `Input / Output` 组。
2.  点击 `Browse Files...` 按钮，选择一个或多个待比对的 [**FASTA 文件**](../file_format/FASTA)。支持多选，选中多个文件时，插件将按顺序依次对每个文件进行比对。
3.  默认的 `Save to...` 保存策略会在原始文件所在目录生成一个比对后的 FASTA 文件，文件名会添加后缀 `_clustal`（此后缀可自定义）。
4.  点击 `Run Clustal Omega` 按钮开始比对。所有比对任务完成后，系统会通过消息框进行提示。

如需排查任何错误，请查看 `Console` 标签页中的日志信息。