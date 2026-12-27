---
title: 本章小结
---

- 分类器根据测量值给出一个类别。它在测试集上的错误可以排成混淆矩阵，用来衡量它（@sec:clf-opening）。
- 贝叶斯分类器选择后验概率最大的类别，它的错误率最小，即贝叶斯错误率（@thm:clf-bayes-optimal）。当成本不相等时，阈值变为$c_0 / (c_0 + c_1)$（@prop:clf-cost-threshold）。
- 具有共同协方差的高斯类给出线性边界（@thm:clf-lda-linear）。LDA 和 QDA 将估计值代入贝叶斯公式（@def:clf-lda，@alg:clf-lda）。
- Fisher 方向满足$B w = \lambda S_W w$，正特征值至多有$K - 1$个（@thm:clf-fisher）。对于两个类别，它们给出 LDA 的法向量（@prop:clf-fisher-lda）。
- 逻辑回归模型使对数几率线性化（@def:clf-logistic-model）。其对数似然函数是凹的，其海森矩阵为$-X^T W X$（@prop:clf-concave），且当类别未被分离时，其最大值存在（@thm:clf-logistic-existence）。
- 用于逻辑模型的牛顿法就是 IRLS，并且二次收敛（@thm:clf-irls-newton，@alg:clf-irls）。从$\beta = 0$出发的第一步就已经指向 LDA 方向（@prop:clf-first-step）。岭惩罚使得类别分离时也有唯一的估计。多项模型使用 softmax 函数及其 Hessian 矩阵（@def:clf-softmax，@prop:clf-softmax-hessian，@alg:clf-softmax-newton）。
- k-NN 分类器在最近的训练点中投票决定类别（@def:clf-knn，@alg:clf-knn）。在极限情况下，1-NN 的错误率不超过贝叶斯错误率的两倍（@prop:clf-cover-hart）。缩放会改变它的距离。
- 受试者工作特征曲线（ROC曲线）显示了所有阈值下的敏感度与假阳性率的关系，其面积是正例得分高于负例的概率（@def:clf-roc，@thm:clf-auc）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\pi_k$ | 类$k$的先验概率 | @sec:clf-bayes |
| $p_k(x)$ | 类$k$在$x$的后验概率 | @sec:clf-bayes |
| $R^*$ | 贝叶斯误差，贝叶斯分类器的错误率 | @sec:clf-bayes |
| $\sigma(t)$ | 对数函数 $1 / (1 + e^{-t})$ | @sec:clf-logistic |
| $\operatorname{softmax}(\eta)$ | 向量的softmax函数，其元素$e^{\eta_k}$除以其总和 | @sec:clf-irls |
