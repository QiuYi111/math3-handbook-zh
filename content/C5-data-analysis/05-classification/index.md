---
title: 分类
---

@fig:clf-opening展示了569个乳腺肿瘤在细胞核的两项测量值上的数据。每个肿瘤要么是恶性，要么是良性，两类有重叠。分类器是一种规则，能根据测量值判断新肿瘤的类别。本章将构建这样的规则，并讨论它们出错的频率。

::: figure fig:clf-opening {fig=c5-clf-opening width=0.95}
威斯康星乳腺癌（WDBC）数据中的569个肿瘤，按细胞核平均半径（横向）和轮廓平均凹点（纵向）绘制。实心点代表212个恶性肿瘤，空心点代表357个良性肿瘤。虚线是@sec:clf-opening的规则：肿瘤值高于0.04846时判为恶性。该规则在169个测试肿瘤中犯了13个错误。
:::

最佳的可能规则是贝叶斯分类器，但它需要数据的分布，而我们并不知道这一分布。本章的每种方法都用自己的方式估计它。高斯类模型给出线性和二次边界。逻辑模型用牛顿法直接拟合各类别的概率。最近邻规则会询问离新样本最近的训练点。最后，我们用错误率和 ROC 曲线在相同的测试肿瘤上比较这四种规则。

程序位于`examples/C5/classify/`中。

## 目标

学完本章后，你能够：

- 证明贝叶斯分类器具有最小错误率，并调整其阈值以适应不等成本；
- 拟合线性判别分析和二次判别分析，并将 Fisher 判别方向作为广义特征值问题求出；
- 用迭代加权最小二乘法拟合逻辑回归模型，并判断估计值是否存在；
- 用牛顿法和 softmax 函数的 Hessian 矩阵拟合多项逻辑模型；
- 按k个最近邻进行分类，并观察k值及数据标准化的影响；
- 绘制 ROC 曲线，并将其面积理解为恶性肿瘤得分高于良性肿瘤的概率。

## 预备知识

从 P1 你需要条件概率和贝叶斯法则（@def:conditional-probability, @thm:bayes）。从 P2 你需要多元正态分布及其密度（@def:sdist-mvn, @prop:sdist-mvn-density）、最大似然估计（@def:mle-mle）和 Fisher 评分法（@alg:mle-newton, @prop:mle-fisher-scoring）。从 C4 你需要牛顿法及其二次收敛性（@def:qnwt-newton-step, @thm:qnwt-local-quadratic）、逻辑损失（@def:sgd-logistic-loss）和用 Hessian 矩阵检验凸性（@prop:cvxf-hessian-test）。从 A1 你需要正定矩阵（@def:positive-definite）、Cholesky 分解（@thm:cholesky）和 Rayleigh 定理（@thm:rayleigh）。从 S21 你需要灵敏度和特异度，从 S24 你需要逻辑函数（@def:twf-logistic）。从本卷你需要第1章的标准化数据和马氏距离（@def:dmx-standardized, @def:dmx-mahalanobis）、第1章关于维度灾难的一节（@sec:dmx-dimension），以及第2章的迭代重加权最小二乘法（@def:linm-irls）。
