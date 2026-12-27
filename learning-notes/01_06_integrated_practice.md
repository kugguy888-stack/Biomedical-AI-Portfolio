# 1.6 综合编程练习｜2026-12-19 至 20

**快速导览**

- [知识检查](#section-1)
- [综合任务与证据](#section-2)
- [终测和补测](#section-3)
- [复习整理版](#section-4)


旧1.6模拟练习已收尾，函数封装、外部标签分组及数据结构验证已实践。终测83/100，综合指导修正95/100，非独立能力分。补测能区分聚合与映射、识别同对象引用，最终选对校正前BRCA1及Batch，纵轴上限40仍截断B组。实际用时未知。A3继续验证独立应用，下一任务仍为A1论文导入。

本机主仓库 notebooks/01_python_basics.ipynb 的零基385–404共20单元，10个代码单元，7个有输出，8幅PNG、1条历史异常。原样提取，未执行、未制作复习版。 原始快照保存在学习记录中

<a name="section-1" id="section-1"></a>

## 知识检查

- 函数封装（encapsulation）以参数传入表达表、分组标签和基因名。局部变量在函数外不能直接访问。示例按组织统计TP53得Series (2,)，Liver 12、Lung 22，元素dtype为float64。print只展示，return传递结果，两个函数示例依次输出10、None、10。基因列数增加仍可传入任意列名。阶段一95/100。
- 数据流（data flow）和接口（interface）按对象与阶段命名。校正输入(100,20000)输出同形DataFrame。行列顺序分别用index.equals和columns.equals检查。职责分离便于逐个测试并定位错误。阶段二65/100，反向切片补测100/100，DataFrame (3,2)、单列float64，形状/行/列检查True、False、True。
- 本人提问绘图要返回Figure吗？直接展示可默认返回None，后续编辑可返回fig或fig, ax。两张表如何关联？按样本索引传外部Series给groupby或先join，先核对标签唯一性和缺失。

<a name="section-2" id="section-2"></a>

## 综合任务与证据

复用1.4模拟数据，封装统计25、绘图25、验证20、主程序20、科研分析10。比较TP53按批次和组织分组的校正前后均值，输出四图、检查形状与行列顺序，支持更换基因。输入见快照398。本人最初验证函数如下，初交未调用。

```python
def equal(before,after):
    a = before.index.equals(after.index)
    b = before.columns.equals(after.columns)
    return a,b
```

本人Notebook版本（含修改，保留旧调用）

```python
import pandas as pd
import matplotlib.pyplot as plt

def calculate_group_mean(data, group_col, gene_col):
    group_mean = data.groupby(group_col)[gene_col].mean()
    return group_mean

def draw_bar(group_col,title,expression_mean):
            plt.figure(figsize=(8,5))
            plt.bar(expression_mean.index,expression_mean.values)
            plt.title(title)
            plt.xlabel(group_col)
            plt.ylabel('expression')
            plt.ylim(0,30)
            plt.tight_layout()
            plt.show()
            return None

def validate_structure(before, after):
    shape_equal = before.shape == after.shape
    index_equal = before.index.equals(after.index)
    columns_equal = before.columns.equals(after.columns)

    return shape_equal, index_equal, columns_equal

tp53_batch = calculate_group_mean(expression_clean,metadata_aligned['Batch'],'TP53')
tp53_batch_corrected = calculate_group_mean(expression_corrected,metadata_aligned['Batch'],'TP53')
tp53_tissue = calculate_group_mean(expression_clean,metadata_aligned['Tissue'],'TP53')
tp53_tissue_corrected = calculate_group_mean(expression_corrected,metadata_aligned['Tissue'],'TP53')
print(tp53_batch,tp53_batch_corrected,tp53_tissue,tp53_tissue_corrected)

draw_bar('TP53','TP53 Batch Expression',tp53_batch)
draw_bar('TP53','TP53 Batch Expression Corrected',tp53_batch_corrected)
draw_bar('TP53','TP53 Tissue Expression',tp53_tissue)
draw_bar('TP53','TP53 Tissue Expression Corrected',tp53_tissue_corrected)

print(equal(expression_clean,expression_corrected))
```

初交75/90，分析未交。历史输出中旧函数对元组调用shape.equals报AttributeError，当前代码仍调用equal。应使用==并调用validate_structure。横轴写Batch或Tissue。以下为AI参考版，快照401保存三项True及四图。

```python
import pandas as pd
import matplotlib.pyplot as plt


# 模块一：分组统计
def calculate_group_mean(data, group_labels, gene_col):
    group_mean = data.groupby(group_labels)[gene_col].mean()
    return group_mean


# 模块二：绘制柱状图
def draw_bar(expression_mean, title, xlabel, ylabel, ylim):
    plt.figure(figsize=(8, 5))
    plt.bar(expression_mean.index, expression_mean.values)
    plt.title(title)
    plt.xlabel(xlabel)
    plt.ylabel(ylabel)
    plt.ylim(ylim)
    plt.tight_layout()
    plt.show()


# 模块三：验证数据结构
def validate_structure(before, after):
    shape_equal = before.shape == after.shape
    index_equal = before.index.equals(after.index)
    columns_equal = before.columns.equals(after.columns)

    return shape_equal, index_equal, columns_equal


# 主程序
gene = "TP53"

# 1. 分组统计
batch_mean_before = calculate_group_mean(
    expression_clean, metadata_aligned["Batch"], gene
)

batch_mean_after = calculate_group_mean(
    expression_corrected, metadata_aligned["Batch"], gene
)

tissue_mean_before = calculate_group_mean(
    expression_clean, metadata_aligned["Tissue"], gene
)

tissue_mean_after = calculate_group_mean(
    expression_corrected, metadata_aligned["Tissue"], gene
)

# 2. 输出统计结果
print("校正前批次均值：", batch_mean_before)
print("校正后批次均值：", batch_mean_after)
print("校正前组织均值：", tissue_mean_before)
print("校正后组织均值：", tissue_mean_after)

# 3. 绘制图表
draw_bar(
    batch_mean_before,
    f"{gene} Before Batch Correction",
    "Batch",
    f"{gene} Expression",
    (0, 30)
)

draw_bar(
    batch_mean_after,
    f"{gene} After Batch Correction",
    "Batch",
    f"{gene} Expression",
    (0, 30)
)

draw_bar(
    tissue_mean_before,
    f"{gene} Before Batch Correction",
    "Tissue",
    f"{gene} Expression",
    (0, 30)
)

draw_bar(
    tissue_mean_after,
    f"{gene} After Batch Correction",
    "Tissue",
    f"{gene} Expression",
    (0, 30)
)

# 4. 数据验证
shape_equal, index_equal, columns_equal = validate_structure(
    expression_clean, expression_corrected
)

print("数据形状一致：", shape_equal)
print("样本标签一致：", index_equal)
print("基因标签一致：", columns_equal)
```

本人判断批次均值一致、组织差保留、担心过度校正。TP53批次16.3333/19.3333变为17.8333/17.8333，Kidney/Liver/Lung保持18.5/13.5/21.5。均值不能验证方差、相关结构或全部生物学信息。

<a name="section-3" id="section-3"></a>

## 终测和补测

本人原答见402–404。终测17+20+20+6+20=83。参考答案如下。

1. data为DataFrame，gene为str，均值是标量，内外result作用域不同。
2. 按组织聚合返回DataFrame (3,3)，组织为索引、基因为列。transform("mean")映射回(12,3)。
3. 操作前用expression_snapshot=expression_clean.copy()，之后检查expression_snapshot.equals(expression_clean)。只验证检查时一致，普通赋值共享对象。403依赖前文336的函数，保存输出未显示快照比较结果。
4. 校正后EGFR应按组织分组。原答未引用Batch字符串，目标基因未指定，403仍按批次。参考调用见下。
5. 批次差8→0但组织差12→1，提示过度校正。

补测五批次输出(5,20000)和(100,20000)，本人两题概念正确。第三题从校正后改为校正前，修正标题。404开头含自然语言，不能整格作为Python执行。以下为AI参考，使用401的五参数接口，未执行。

```python
group_mean = calculate_group_mean(expression_corrected, metadata_aligned["Tissue"], "EGFR")
draw_bar(group_mean, "EGFR After Batch Correction", "Tissue", "EGFR expression", (0, 40))
group_mean = calculate_group_mean(expression_clean, metadata_aligned["Batch"], "BRCA1")
draw_bar(group_mean, "BRCA1 Before Batch Correction", "Batch", "BRCA1 expression", (0, 45))
```

BRCA1批次理论均值36.3333、40.3333。本人最终范围(0,40)会截顶。保留历史输出与源码差异，不声称重跑成功。


<a name="section-4" id="section-4"></a>

## 复习整理版

[1.6 Notebook 复习整理版](01_06_integrated_practice_notebook_annotated.ipynb)。共 50 个单元，保留全部 20 个原单元（10 个代码，7 个代码单元有保存输出，含 8 幅 PNG 和 1 条历史异常）；新增 25 个 Markdown 和 5 个未执行的 AI 参考代码单元。 原单元、输出、计数和元数据逐项核验一致；新增 Python 代码通过语法静态检查，未执行。
