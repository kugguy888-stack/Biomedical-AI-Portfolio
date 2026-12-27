# 完整学习档案｜Learning Notes

从 Python 科研编程基础到真实 Quartet 转录组实验、Autoencoder 对照和 DeepAdapter 方法研读。以下为学习过程中的 Notebook、实际运行输出、个人作答与整理批注。**不是新增实验、也不是完整 DeepAdapter 复现。**

若只想了解科研结果，建议先读 **[A3 & B2 实验结果分析（含原图、分析原文及对比结论）](../notebooks/A3_B2_results_analysis.ipynb)**、[项目主页](../README.md) 或 [C2 科研成果总结](C2_research_summary_notebook_reviewed.ipynb)。

## 1. 科研编程与数据分析基础

| 阶段 | 笔记 | 内容 |
|---|---|---|
| 1.2 | [Python 基础](01_02_python_notebook.ipynb) | 变量、条件、循环、函数与类；原始学习快照 |
| 1.3 | [NumPy 基础](01_03_numpy_notebook.ipynb) | 数组、索引、广播、矩阵运算；原始学习快照 |
| 1.4 | [Pandas · 优化笔记](01_04_pandas_notebook_annotated.ipynb) | 真实数据处理所需的索引、分组、合并、缺失值处理 |
| 1.5 | [Matplotlib · 优化笔记](01_05_matplotlib_notebook_annotated.ipynb) | 折线图、散点图、柱状图、直方图 |
| 1.6 | [综合实践 · 优化笔记](01_06_integrated_practice_notebook_annotated.ipynb) | 函数封装、数据流、结构验证；[详细记录](01_06_integrated_practice.md) |
| 综合 | [Python 与科研数据处理完整 Notebook](01_python_basics.ipynb) | 连续学习记录（含多节优化内容；文件较大，可下载在 Jupyter 中阅读） |

## 2. 真实数据、模型实验与论文方法

| 阶段 | 笔记 | 内容 |
|---|---|---|
| A1 | [DeepAdapter 论文导入 · 优化笔记](A1_deepadapter_paper_intro_notebook_annotated.ipynb) | 批次效应与论文研究问题 |
| A2 | [PCA 与评价指标 · 优化笔记](A2_pca_and_metrics_notebook_annotated.ipynb) | 降维、距离及批次校正评价 |
| A3 | [Quartet 均值校正 · 完整实验 Notebook](A3_quartet_batch_correction_notebook.ipynb) | 真实数据预处理、均值校正、可视化与评价；原始归档学习记录 |
| B1 | [PyTorch 与 AE 基础 · 详细笔记](B1_pytorch_fundamentals.md) | 张量、神经网络、损失、训练循环 |
| B2 | [AE 与均值校正对照 · 优化笔记](B2_autoencoder_comparison_notebook_annotated.ipynb) | 联合分层、避免数据泄漏、同一留出集对照 |
| C1 | [DeepAdapter 核心方法 · 优化笔记](C1_deepadapter_methods_notebook_annotated.ipynb) | 对抗学习、MNN、三元组损失、联合优化及反思 |
| C2 | [科研成果整理 · 审阅版](C2_research_summary_notebook_reviewed.ipynb) | 研究设计、真实图表、定量结果、局限、复现与贡献说明 |

## 阅读说明

- 优化版保留历史代码、输出、作答及 AI 批注标记。历史错误和未执行参考代码也是学习过程的一部分。
- A3 为原始完整学习记录；B1 为原有 Markdown 详细笔记；两者不标称为独立优化 Notebook。
- 1.2、1.3 原始学习快照与综合 Notebook 提供基础学习证据。部分练习采用模拟数据，A3/B2 正式科研实验使用真实公开 Quartet 数据。
- [数据来源、环境及复现说明](../docs/DATA_AND_REPRODUCIBILITY.md) · [科研贡献与反思](../docs/CONTRIBUTION_AND_REFLECTION.md)。
