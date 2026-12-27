# 历史实验图表

[返回首页](../README.md) · **[A3 & B2 完整结果分析](../notebooks/A3_B2_results_analysis.ipynb)**

以下四幅图来自相应原始实验 Notebook 的历史已保存 PNG 输出，按原图导出；未重新绘图、修改画面、计算新结果或训练模型。

## A3 · 均值校正前后 PCA

![A3校正前后PCA](A3_pca_before_after.png)

左列校正前，右列校正后；上排按批次着色，下排按供体着色。图来自 A3 早期执行版本的实际保存输出；最终学习记录没有保存该输出。

## A3 · 平均欧氏距离

![A3距离对比](A3_distance_comparison.png)

同供体跨批次与同批次不同供体距离；历史数值见 [A3 CSV](../results/A3_mean_batch_correction.csv)。

## B2 · 统一 PCA 对照

![B2三方法PCA](B2_pca_comparison.png)

上排按批次着色，下排按供体着色，对照 Original、Mean correction 与 Autoencoder 的留出集表示。

## B2 · 训练重构损失

![B2训练MSE](B2_training_loss.png)

相关历史代码和保存输出见 [B2 Notebook](../notebooks/B2_autoencoder_comparison.ipynb)；定量实测见 [B2 CSV](../results/B2_autoencoder_comparison.csv)。

A3 与 B2 的数据集合和尺度不同，不能直接比较两阶段的绝对距离或降幅；方法公平对照应集中于 B2。
