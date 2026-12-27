---
title: 本章小结
---

- 一个拟合的训练误差是它在自身数据上的平均损失（@def:msel-training-error），测试误差是它在新抽样上的平均损失（@def:msel-test-error）。在50辆训练汽车上，多项式模型的训练误差从25.4降到17.2。在342辆车上测试时，测试误差在2次多项式时最小，为19.1，之后迅速上升。跟随噪声的拟合表现出过拟合。
- 在某一点，期望测试误差等于噪声、偏差的平方与方差之和（@thm:msel-bias-variance）。对线性平滑器，偏差平方和方差的期望都有闭式（@eq:msel-smoother-bv）；k近邻拟合的方差是$\sigma^2/k$（@prop:msel-knn-bias-variance）。
- 对固定设计，训练误差的期望乐观度是$\frac2n \sum_i \operatorname{Cov}(\hat y_i, y_i)$（@thm:msel-optimism）；对线性平滑器$\hat y = Sy$，它是$2\sigma^2 \operatorname{tr}(S)/n$（@prop:msel-smoother-optimism）。Mallows 的 Cp 把这一项加到训练误差上（@def:msel-cp），并且对样本内误差无偏（@thm:msel-cp-unbiased）。
- AIC 在$-2\ell(\hat\theta)$上加$2p$，用来估计期望的 Kullback-Leibler 损失（@def:msel-aic，@thm:msel-aic）。BIC 加$p \log n$，并近似对数边际似然（@def:msel-bic）。在嵌套模型族中，BIC 以趋于 1 的概率找到真实模型，而 AIC 不能（@thm:msel-bic-consistent）。在汽车数据上，AIC 选择7次多项式，BIC 选择2次多项式。
- k折交叉验证拟合$k$次，每次少一个折（@def:msel-kfold，@alg:msel-kfold）。对带二次惩罚的最小二乘，留一残差为$(y_i - \hat y_i)/(1 - S_{ii})$（@thm:msel-smoother-loocv，@alg:msel-loocv-smoother），但对最近邻不成立。GCV 把每个$S_{ii}$替换为它们的均值（@def:msel-gcv，@alg:msel-gcv）。
- 一个标准误规则选择交叉验证误差最小者一个标准误以内的最简单模型。对葡萄酒数据的套索，它保留七个测量值，测试误差为0.434。
- 在交叉验证之前用所有行做选择，会使估计不可信：在1000个特征的纯噪声下，估计值降到0.010，而真实误差是1/2。嵌套交叉验证估计的是包含这一步选择的整个流程的误差。时间顺序和分组需要尊重它们的折。
- 一个自助样本中，某一行被选中的概率为$1 - (1 - 1/n)^n \to 0.632$（@prop:msel-bootstrap-distinct），因此普通自助法的预测误差估计值会偏小。留一法自助法和 .632 估计量对它做了修正；在葡萄酒数据集上，它们与交叉验证的结果一致。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\overline{\operatorname{err}}$ | 训练误差 | @sec:msel-opening |
| $\operatorname{Err}_{\mathcal T}$, $\operatorname{Err}$ | 给定训练数据 $\mathcal T$ 时的测试误差，以及它的均值 | @sec:msel-opening |
| $N_k(x_0)$ | 离$x_0$最近的$k$个设计点 | @sec:msel-bias-variance |
| $\operatorname{Err}_{\text{in}}$ | 训练误差 | @sec:msel-optimism |
| $\omega$ | 训练误差的期望乐观度（expected optimism） | @sec:msel-optimism |
| $S$ | 线性平滑矩阵，满足 $\hat y = Sy$ | @sec:msel-optimism |
| $C_p$ | 马洛斯 Cp | @sec:msel-optimism |
| $\operatorname{AIC}$, $\operatorname{BIC}$ | 赤池信息准则和贝叶斯信息准则 | @sec:msel-criteria |
| $\kappa(i)$ | 第$i$行所属的折 | @sec:msel-cv |
| $\operatorname{CV}$, $\operatorname{GCV}$ | 交叉验证误差和广义交叉验证误差 | @sec:msel-cv |
| $\widehat{\operatorname{Err}}^{(1)}$, $\widehat{\operatorname{Err}}^{(.632)}$ | 留一法自助估计量和 .632 估计量 | @sec:msel-bootstrap |
