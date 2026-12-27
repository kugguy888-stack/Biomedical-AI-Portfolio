# B1 · 神经网络与 PyTorch 基础

AI根据教学对话整理的学习记录；不是本人原始Notebook。学习起止：2026-12-24—25；计划4h，B1.1计划30分钟，实际用时未知。原Notebook未提供，待后续归档。

## 快速导览
- [B1.1 神经元、全连接层、ReLU、MLP](#b11-神经元全连接层relumlp)
- [诊断与纠错](#诊断与纠错)
- [术语与计算公式](#术语与计算公式)
- [本人独立编程](#本人独立编程)
- [最终验收](#最终验收)
- [后续任务](#后续任务)
- [B1.2 损失、梯度、链式法则与反向传播](#b12-损失梯度链式法则与反向传播)
  - [术语与核心公式](#术语与核心公式)
  - [两层线性网络手算](#两层线性网络手算)
  - [原理验收与纠正](#原理验收与纠正)
  - [B1.2 后续任务](#b12-后续任务)
- [B1.3 Tensor、Autograd 与自定义模型](#b13-tensorautograd-与自定义模型)
  - [原理与即时验收](#原理与即时验收)
  - [本人综合练习代码](#本人综合练习代码)
  - [输出与验收纠正](#输出与验收纠正)
- [B1.4 优化器与训练循环](#b14-优化器与训练循环)
  - [B1.4 即时验收](#b14-即时验收)
  - [本人初版训练代码](#本人初版训练代码)
  - [B1.4 调试与实际结果](#b14-调试与实际结果)
- [B1.5 Autoencoder 自编码器](#b15-autoencoder-自编码器)
  - [结构、损失与原理](#结构损失与原理)
  - [B1.5 验收与纠正](#b15-验收与纠正)
- [B1.6 数据划分与数据泄漏](#b16-数据划分与数据泄漏)
  - [本人代码与纠错](#本人代码与纠错)
  - [B1.6 终测与阶段收尾](#b16-终测与阶段收尾)

## B1.1 神经元、全连接层、ReLU、MLP

计划30分钟。L2核心通过。通过已学NumPy矩阵乘法连接输入、参数形状及网络数据流；使用随机张量演示，不把它认定为Quartet真实实验。

### 诊断与纠错

- 初诊：x=[2,4,3], w=[0.5,-1,2], b=-1，正确输出2；本人答权重/偏置作用“降维”，纠正为权重调节输入影响方向和程度、偏置整体平移。单层Linear(1000,64)输出(252,64)正确，参数数量误答252、1000，纠正为64000权重、64偏置；所有样本共享参数。
- 形状题Linear(500,32)：本人最初写(500,32)权重，随后自主更正为(32,500)；输出(100,32)、偏置(32,)、16032总参数、增样本不改变参数均正确。
- ReLU即时测试：x=[2,3], w=[1,-2], b=1，本人答-3,3，纠正为-3,0。其余三题正确（shape不变、多层Linear可合并、输出ReLU使负值变0）。终测再次正确答[0,2,0,3]且无可训练参数。
- 本人要求所有教学表格及计算公式可一键复制（Markdown及LaTeX）。

### 术语与计算公式

| 术语 | 实际用途 |
|---|---|
| Artificial Neuron 人工神经元 | 加权输入并加偏置 |
| Weight 权重 | 决定输入对当前模型输出的方向与程度，不等于真实生物学因果重要性 |
| Bias 偏置 | 调整仿射变换截距 |
| Fully Connected Layer / Linear 全连接层 | 每个输出与所有输入相连 |
| ReLU 修正线性单元 | 逐元素取max(0,z)，形状不变，无可训练参数 |
| MLP 多层感知机 | 组合全连接和非线性激活，表达复杂映射 |
| nn.Sequential | 按声明顺序应用模块 |

单神经元：

$$
z=\sum_i w_i x_i+b
$$

PyTorch Linear(in_features,out_features) 权重形状(out_features,in_features)，偏置(out_features,)：

$$
Z=XW^\top+b
$$

$$
N_{param}=d_{in}d_{out}+d_{out}
$$

ReLU：

$$
\operatorname{ReLU}(z)=\max(0,z)
$$

无非线性时两层仿射可合并：

$$
W_2(W_1x+b_1)+b_2=(W_2W_1)x+W_2b_1+b_2
$$

PCA以保留投影方差为目标，MLP可含非线性，训练目标取决于损失函数；当前参数随机初始化，不能判断生物学信息保留。

### 本人独立编程

题意：用Sequential构建1000→128→32→5，隐藏层ReLU，输出层不加激活。本人对话提交原代码：

```python
import torch
import torch.nn as nn

X = torch.rand(252, 1000)

model = nn.Sequential(
    nn.Linear(1000,128),
    nn.ReLU(),
    nn.Linear(128,32),
    nn.ReLU(),
    nn.Linear(32,5)
)

Y = model(X)

print(Y.shape)
```

本人报告输出：`torch.Size([252, 5])`；参数数量132421；“PCA是线性变化，这个模型加入了非线性变换”。4/4。AI认可并解释参数/目标差异，没有复跑。

| 层 | 输出shape | 参数数 |
|---|---|---:|
| Linear(1000,128) | (252,128) | 128128 |
| ReLU | (252,128) | 0 |
| Linear(128,32) | (252,32) | 4128 |
| ReLU | (252,32) | 0 |
| Linear(32,5) | (252,5) | 165 |
| 合计 | — | 132421 |

AI拓展参考（未证实本人执行）：
```python
total_params = sum(p.numel() for p in model.parameters())
print(total_params)
```

预期132421。

### 最终验收

本人原答：“0203，没有；不能，只是行进了数据变化；不够，不清楚”。

1. ReLU([-4,2,-1,3])=[0,2,0,3]，无可训练参数。正确。
2. 仅前向未训练，不能断定保留重要生物学信号。判断正确；理由应补充随机初始化、未用训练目标优化、没有信号评价。
3. 仅改层数/神经元数不够。判断正确；训练目标、损失函数、评价规则尚不清楚，为B1.2/C1所学，不把提示当独立掌握。核心L2通过，不另造百分制成绩。

### 后续任务

B1.2（45分钟预算）：损失、梯度、链式法则、反向传播、优化器。B1.1无模型训练、无真实数据实验，只验证结构和前向计算。原Notebook未提供，待整个B1后续上传。

## B1.2 损失、梯度、链式法则与反向传播

计划45分钟，实际用时未知。本人要求完成本节并进入B1.3；单步手算全部正确，部分原理表述经AI纠正，学习完成但口头解释待巩固。

### 术语与核心公式

| 术语 | 含义与作用 |
|---|---|
| Loss（损失） | 衡量预测与目标之间的差异 |
| Gradient（梯度） | 损失对参数的偏导数 |
| Chain Rule（链式法则） | 将复合函数的导数分解相乘 |
| Backpropagation（反向传播） | 从损失向前逐层计算各参数的梯度 |
| Gradient Descent（梯度下降） | 沿梯度反方向更新参数 |
| Learning Rate（学习率） | 控制参数更新的步长 |

### 两层线性网络手算

设输入 $x=3$、初始权重 $w_1=2,\ w_2=1$、真实值 $y=10$，学习率 $\eta=0.01$，不含偏置。

$$
h=xw_1=6,\qquad \hat y=hw_2=6
$$

$$
L=(\hat y-y)^2=16
$$

根据链式法则：

$$
\frac{\partial L}{\partial w_1}
=2(\hat y-y)w_2x=-24
$$

$$
\frac{\partial L}{\partial w_2}
=2(\hat y-y)h=-48
$$

梯度下降：

$$
w_i^{new}=w_i-\eta\frac{\partial L}{\partial w_i}
$$

$$
w_1^{new}=2.24,\quad w_2^{new}=1.48
$$

$$
\hat y^{new}=3\times2.24\times1.48=9.9456
$$

$$
L^{new}=(9.9456-10)^2=0.00295936
$$

本人原答：“6，6；16；-24，-48；2.24，1.48；预测值9.9456，损失0.00296，更新有效”。全部正确，损失由16下降至约0.00296。

### 原理验收与纠正

本人原答：“因为梯度更新是通过梯度下降的方式；因为经过不同数量的中间计算；不一定，要看前向计算损失”。

1. 梯度为负且学习率为正时，减去负数使权重增大。
2. 权重梯度不同源于损失对各参数的敏感程度不同；本例偏导中分别包含另一个权重，不由经过的计算步骤数直接决定。
3. 学习率增大不保证下降更快，过大的步长可能越过最优点，导致震荡或损失增大。

AI补充参考（本人未作答）：若学习率为0.1，则新权重4.4、5.8，预测76.56，损失4430.2336，更新未降低损失。此为理论计算，不是实际代码运行。

### B1.2 后续任务

进入B1.3：Tensor、dtype、shape、autograd、nn.Module、nn.Linear。尚未独立训练模型，也未提交B1原始Notebook。

## B1.3 Tensor、Autograd 与自定义模型

计划45分钟，实际用时未知。核心L3实践通过。

### 原理与即时验收

- Tensor的shape、dtype及requires_grad。本人诊断(2,3)、float正确，requires_grad初答不知道；浮点默认dtype通常torch.float32。
- requires_grad=True允许追踪计算，不代表已有梯度；loss.backward()计算并累积梯度，不会更新参数。本人Autograd即时题3/3：−24、−48；不会；None。
- 梯度累积：同一权重重复前向和反向时，梯度4、8；使用w.grad.zero_()后4、4。本人3/3。
- nn.Module是模块基类，nn.Linear、nn.ReLU、nn.Sequential均为模块。Linear(3,2)权重(2,3)、偏置(2,)、参数8、requires_grad均True、反传前grad=None，本人5/5。
- 构建自定义Module：__init__定义/注册层；forward描述数据流；model(X)调用forward；不重复初始化。本人4/4。
- 本人再次要求图解不用白色字体，表格与公式一键复制。

### 本人综合练习代码

题意：随机张量252×1000映射至252×5，隐藏层128、32，使用MSE并执行反向传播；检查梯度形状和参数数目。本人对话原代码（参数数目部分注明AI辅助）：

```python
# 构建基因表达编码网络
import torch
import torch.nn as nn

class MyModel(nn.Module):

    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(1000,128)
        self.relu1 = nn.ReLU()
        self.fc2 = nn.Linear(128,32)
        self.relu2 = nn.ReLU()
        self.fc3 = nn.Linear(32,5)

    def forward(self,x):
        x = self.fc1(x)
        x = self.relu1(x)
        x = self.fc2(x)
        x = self.relu2(x)
        x = self.fc3(x)

        return x

X = torch.rand(252, 1000)
target = torch.rand(252, 5)

# 实例化模型，完成前向传播
model = MyModel()
Y_pred = model(X)
print(Y_pred.shape)

# MSE 计算预测值与 target 的损失
mse = nn.MSELoss()
mse_loss = mse(Y_pred,target)
print(mse_loss)

# 执行反向传播，计算模型参数的梯度
mse_loss.backward()
print(
    model.fc1.weight.requires_grad,  # True
    model.fc1.bias.requires_grad,    # True
    model.fc2.weight.requires_grad,  # True
    model.fc2.bias.requires_grad,    # True
)

# 打印第一个全连接层的权重梯度形状
print(model.fc1.weight.grad.shape)

# 计算模型的总可训练参数数量(AI辅助，忘记完整语句)
total_params = sum(
    p.numel() for p in model.parameters()
    if p.requires_grad
)

print(total_params)
```

### 输出与验收纠正

本人报告三项实际输出：

```text
torch.Size([252, 5])
torch.Size([128, 1000])
132421
```

静态审查均正确；未报告损失数值，AI未复跑。requires_grad不证明已有梯度，应检查weight.grad is not None；访问grad.shape可证明该参数已获得梯度。参数统计可拆成循环遍历model.parameters()、判断requires_grad、累加numel()。原理题本人原答：“没有；在初始化处定义全连接层计算不会重复生成参数”。判断正确；后半句解释了为何参数不重复初始化，而未直接解释为何未更新。真正原因是backward只计算梯度，没有optimizer.step()或手动参数更新。后续B1.4巩固。此为教学随机数据，原Notebook未提供、不声称模型训练或实际生物学成果。

下一任务：B1.4 优化器、epoch与独立训练循环（计划60分钟）。

## B1.4 优化器与训练循环

计划60分钟，实际用时未知。核心实践经纠错后通过。

### B1.4 即时验收

- SGD([w1,w2],lr=0.01)更新2.24和1.48；原loss仍为16，需重新前向并计算损失。本人3/3。
- Epoch完整遍历训练集，batch为单次输入样本，iteration通常为一次更新。252/63×10=40次更新。本人理解权重和优化器在循环外、梯度清零在循环内、10个损失、第一个16，5/5。AI补充某些优化器有状态。
- train()设置训练模式、eval()设置评估模式但不禁用自动微分；no_grad()禁用梯度追踪。评估一般不反向或更新；训练损失下降不能证明泛化。本人4/4。
- loss.item()将标量Tensor转为Python数值，便于记录。每轮一次全批量训练，记录更新前损失，最终损失需重新前向。

### 本人初版训练代码

教学数据：torch.manual_seed(42)，X=torch.rand(252,10)，true_weights=torch.rand(10,1)，target=X @ true_weights。随机数据，不是Quartet真实实验。本人提交原始代码：

```python
class MyModel(nn.Module):

    def __init__(self):
        super().__init__()
        self.cf1 = nn.Linear(10,16)
        self.relu = nn.ReLU()
        self.cf2 = nn.Linear(16,1)

    def forward(self,x):
        x = self.cf1(x)
        x = self.relu(x)
        x = self.cf2(x)

        return x

model = MyModel()

model.train()

loss_history = []

# optimizer
optimizer = torch.optim.SGD(
    true_weights,
    lr = 0.01
)

# weight
w1 = model.cf1.weight
w2 = model.cf2.weight

# epcho
epcho = 100

for epcho in range(epcho):
    #梯度清零
    optimizer.zero_grad()
    
    # 前向计算
    y_pred = model(X)

    # MSELoss
    mse = nn.MSELoss()
    mse_loss = mse(y_pred,target)

    # 反向计算
    mse_loss.backward()

    #更新参数
    optimizer.step()

    #记录损失
    loss_history.append(mse_loss('item'))

print(loss_history)

# 损失曲线
import matplotlib.pyplot as plt

plt.plot(range(1, epochs + 1), loss_history)
plt.xlabel('Epoch')
plt.ylabel('Loss')
plt.title('Training Loss')
plt.show()

model.eval

with torch.no_grad():
    y_pred = model(X)
    mse_loss = mse(y_pred,target)
print(y_pred,mse_loss)
```

### B1.4 调试与实际结果

AI纠正：优化器使用model.parameters()，统一epochs与epoch；mse_loss.item()；model.eval()；MSELoss对象可置循环外。本人随后上传报错截图，明确ValueError: x and y must have same first dimension, but have shapes (10,) and (100,)。推断旧Notebook变量epochs=10，实际损失100；建议重启/统一命名，或按len(loss_history)生成横坐标。本人未再次提交完整修正源码。

本人报告运行结果：

```text
Initial Loss: 11.298604011535645
Final Loss: 0.1370496153831482
```

本人附损失曲线截图，前约20轮快速下降、后期趋平。AI根据报告数值计算降低98.79%；未复跑、未归档图像原文件或本地Notebook。本人原答：“model.parameters()是模型参数，true_weights不是模型参数，是用来生成目标矩阵的”。正确。已实现小模型训练，核心验收经AI纠错后通过，不能称完全独立代码无误。评估仍为训练数据，不证明泛化或去批次成功。下一任务B1.5 Autoencoder（30分钟）。

## B1.5 Autoencoder 自编码器

计划30分钟，实际用时未知；核心L2通过。

### 结构、损失与原理

Encoder 将输入 X 映射为 Z，Decoder 将 Z 映射为重构矩阵；普通AE以自身输入为训练目标，不要求批次/供体标签。教学示例为252×1000→64→5→64→1000，AI提供nn.Module及nn.Sequential参考代码，未证实本人执行。

PCA是线性投影，也可用inverse_transform近似重构；AE可以非线性映射，使用训练目标与反向传播优化。输出激活应匹配目标取值，标准化后可能为负值时通常选线性输出，不是为结构对称而选。

$$
L_{\mathrm{MSE}}=\frac{1}{N}\sum_{i=1}^{N}(\hat x_i-x_i)^2
$$

$$
L_{\mathrm{MAE}}=\frac{1}{N}\sum_{i=1}^{N}|\hat x_i-x_i|
$$

MSE对大误差平方惩罚，MAE相对稳健。B2暂按既定计划选MSE作普通AE基线，不意味着普遍更优。

### B1.5 验收与纠正

- 结构诊断：本人“（252.5）；（252.1000）; 输入；pca也是进行矩阵降维，然后通过可视化图像展示结果，但是没有重构的部分”。前三项正确（逗号表示维度），PCA可以inverse_transform，已纠正。
- 自定义AE结构：本人“（252，5）（252，1000）；不需要；不清楚，可能是为了和编码器对称；不能”。3/4（最后一层不加ReLU是为允许负值等，AI纠正）。
- 普通AE局限：本人“尽可能恢复原始数据；重构损失有可能很低；不能”。3/3；低重构损失无法独立证明去批次。
- 终测原答：“不需要；16，4；mae；pca，欧氏距离”。4/4。评价需进一步按A3定义同供体跨批次距离及同批次供体间距离、统一PCA投影；降维图只能辅助。
- 核心L2通过；没有独立AE训练、代码或真实实验结果。下一任务B1.6训练/测试划分、过拟合与数据泄漏。

## B1.6 数据划分与数据泄漏

计划30分钟，实际用时未知。跨日收尾2026-12-25。核心实践经指导通过。

- 训练/验证/测试集：训练集优化参数，验证集选模型，测试集最终评价。本人的诊断2/3，误将测试集用于模型选择，AI纠正。
- 欠拟合/过拟合、比较验证损失，4/4；数据泄漏四题4/4。测试样本不得参与特征筛选、预处理的拟合、均值校正统计、PCA拟合、模型优化或选择；全数据探索性A3与B2留出评价不同。
- train_test_split同时划分表达和元数据，固定random_state，Donor分层尽可能保持类别比例，不能保证所有batch均覆盖；B2检查具体标签。

### 本人代码与纠错

题意：100×20随机数据，D1/D2各50，80/20分层划分。本人初版：

```python
from sklearn.model_selection import train_test_split

x_train,x_test,metadata_train,metadata_test = train_test_split(
    X,
    metadata,
    test_size = 0.2,
    random_state = 42,
    stratify = metadata['Donor']
)

# 验证索引是否一致
assert X_train.index.equals(meta_train.index)
assert X_test.index.equals(meta_test.index)
```

AI指出变量大小写和命名不一致；应使用x_train、metadata_train等实际变量。本人随后提交：

```python
# 统计各供体的样本数量
import pandas as pd

a = meta_train.groupby(['Donor']).size()
b = meta_test.groupby(['Donor']).size()

print(a+b)

# 数据标准化
from sklearn.preprocessing import StandardScaler

# 实例化标准化器
scaler = StandardScaler()

# 计算训练集的均值、标准差，并转换训练集
x_train_scaled = scaler.fit_transform(x_train)

# 使用训练集的均值、标准差转换测试集
x_test_scaled = scaler.transform(x_test)

print(scaler.mean_)
print(scaler.scale_)
```

AI说明a+b仅给供体合计，应分别查看或pd.concat([a,b],axis=1)，示范set(x_train.index).intersection(set(x_test.index))验证无重叠。标准化只拟合训练集，每基因mean_/scale_形状(20,)。本人正确判断测试均值/标准差不一定0/1；理由经纠正：共用转换尺度和参考标准，维度未变。

### B1.6 终测与阶段收尾

本人最终报告D1训练40/测试10、D2训练40/测试10；共同样本0（本人更正此前误写50）；提交代码：

```python
x_test_scaled = pd.DataFrame(
    x_test_scaled,
    index=x_test.index,
    columns=x_test.columns
)
```

本人报告标准化矩阵shape为(80,20)、(20,20)。核心实践经指导通过；索引assert未单独报告运行结果，完整修正代码未贴，AI未复跑。未提供真实科研实验新结果。B1全部子节结束，B2将用真实Quartet留出集评估。本人提供B1_pytorch_fundamentals.ipynb并要求优化归档，附件读取工具无法建立工作目录，未读取字节、未上传原快照或annotated版本；待补档。
