# Biomedical AI Portfolio｜生物医学 AI 科研实践

**Quartet RNA-seq 批次效应校正 · Autoencoder 对照 · DeepAdapter 方法研读**

本项目以公开转录组数据开展科研驱动的跨学科学习实践，研究如何减弱技术批次相关差异，同时尽可能保留供体相关的生物学差异。

## 阅读入口

| 阅读时间 | 推荐材料 |
|---|---|
| 1 分钟 | 本页核心发现和实际实验图 |
| 3–5 分钟 | **[A3 & B2 实验结果分析（原图与分析结论）](notebooks/A3_B2_results_analysis.ipynb)** · [研究成果概览](docs/RESEARCH_OVERVIEW.md) |
| 详细科研报告 | [C2 科研成果整理（含真实图表与复现核验）](learning-notes/C2_research_summary_notebook_reviewed.ipynb) |
| 深入核查 | [A3 均值校正代码](notebooks/A3_mean_batch_correction.ipynb) · [B2 AE 实验代码](notebooks/B2_autoencoder_comparison.ipynb) · [数据与复现](docs/DATA_AND_REPRODUCIBILITY.md) |
| 完整学习过程 | **[全部学习笔记与优化 Notebook](learning-notes/README.md)**（基础编程、A1–C2） |

## 核心发现｜普通 AE 在本次实验中未优于简单均值校正

在 Quartet 84 个留出测序文库、相同 1000 个标准化基因上：

| 方法 | 同供体跨批次距离 ↓ | 同批次异供体距离 | 技术相关距离降低率 ↑ | 供体距离保留率 |
|---|---:|---:|---:|---:|
| Original | 36.69 | 31.77 | 0.00% | 100.00% |
| Mean correction | **16.18** | **31.77** | **55.90%** | **100.00%** |
| Autoencoder | 29.88 | 28.17 | 18.56% | 88.66% |

![B2 三方法统一 PCA 投影](figures/B2_pca_comparison.png)

*上排按批次着色，下排按供体着色。原始实验 Notebook 历史保存图，未修改画面。PCA 仅用未校正训练数据拟合。*

- AE 训练重构 MSE 从 1.0237 降至 0.1720，留出测试 MSE 为 0.1956；较好的重构不保证较好的批次校正。
- 均值校正显著降低当前技术相关距离，而 100% 供体距离保留是同批次共同平移的数学性质，不表示全部生物学信号无损。
- 当前实验提示：模型表达能力、训练目标和科研评价目标必须区分。

## 实践范围

| 工作 | 内容 |
|---|---|
| 数据 | Quartet（OMIX002254）；4 位供体、21 批次、252 个测序文库（非 252 名独立患者） |
| A3 | 全量数据探索：CPM/log、高方差基因、均值校正、共享 PCA 和高维距离 |
| B2 | 168/84 联合分层；训练数据拟合特征选择、标准化、均值统计、PCA 与 AE；同一留出集对照 |
| DeepAdapter | 研读对抗学习、MNN、Triplet loss 及联合优化；未训练完整 DeepAdapter |

> 本项目是受 DeepAdapter 启发的基础方法对照与科研学习实践，不是完整论文复现，也不声称原创算法。距离是代理指标；尚未验证未知批次或供体泛化。

## 完整学习过程

[学习档案总目录](learning-notes/README.md) 按基础编程、数据分析、模型实验、论文方法和科研总结组织。老师可从核心实验进入完整记录，也可按阶段查看实际代码、历史输出、练习作答和批注。

- **[A1 论文导入](learning-notes/A1_deepadapter_paper_intro_notebook_annotated.ipynb)** · [A2 PCA 与评价指标](learning-notes/A2_pca_and_metrics_notebook_annotated.ipynb)
- **[A3 Quartet 完整学习记录](learning-notes/A3_quartet_batch_correction_notebook.ipynb)** · [B1 PyTorch 基础](learning-notes/B1_pytorch_fundamentals.md) · **[B2 AE 对照优化笔记](learning-notes/B2_autoencoder_comparison_notebook_annotated.ipynb)**
- **[C1 DeepAdapter 方法笔记](learning-notes/C1_deepadapter_methods_notebook_annotated.ipynb)** · **[C2 科研成果总结](learning-notes/C2_research_summary_notebook_reviewed.ipynb)**

## 研究证据

- **[A3 & B2 实验结果分析 Notebook](notebooks/A3_B2_results_analysis.ipynb)**：原图内嵌、两项实验的分析原文、预测复盘及科研反思
- [A3 历史结果 CSV](results/A3_mean_batch_correction.csv) · [B2 历史结果 CSV](results/B2_autoencoder_comparison.csv)
- [实验图表与来源](figures/README.md)
- [数据与可复现性说明](docs/DATA_AND_REPRODUCIBILITY.md)
- [科研反思与贡献说明](docs/CONTRIBUTION_AND_REFLECTION.md)
- [DeepAdapter 原论文](https://www.nature.com/articles/s41551-025-01466-w) · [官方代码](https://github.com/mjDelta/DeepAdapter)

本展示仓库的 `notebooks/` 为原始实验核心代码提取版；`learning-notes/` 保存完整学习笔记及优化版。原有实验代码和历史输出保持原样，未将 AI 整理及辅助工作视为本人独立实验。
