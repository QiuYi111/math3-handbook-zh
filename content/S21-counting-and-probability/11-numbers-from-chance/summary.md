---
title: 本章小结
---

1. 一个随机变量$X$是给样本空间中每个结果$\omega$分配一个数$X(\omega)$的规则。它是一个固定函数；只有结果是随机的。每个值对应一个事件$X = x$，即具有$X(\omega) = x$的所有结果的集合。
2. $X$的概率分布是其取值与其对应概率的列表 $P(X = x)$。这些概率至少为0，且总和为1。不同的随机变量可以具有相同的分布。
3. $X$的期望值是$E(X) = \sum_i x_i P(X = x_i)$，即条形图的平衡点。它也可以写成$\sum_\omega X(\omega)\, p(\omega)$，即对所有结果求和。它不一定等于$X$的某个取值。
4. $E(aX + b) = aE(X) + b$，但一般而言$E(X^2) \ne E(X)^2$且$E(XY) \ne E(X)E(Y)$。
5. 期望的线性性质：$E(X + Y) = E(X) + E(Y)$对同一样本空间上的所有随机变量均成立，无需条件。
6. 指示变量$I_A$在$A$发生时取1，否则取0，且$E(I_A) = P(A)$。事件的个数是若干指示变量之和，所以它的均值等于各事件概率之和。
7. 把$n$张卡片随机分给它们的$n$位主人时，对于每个$n$，拿到自己卡片的主人数量的期望都是1。
8. 方差$\operatorname{Var}(X) = E\big((X - E(X))^2\big) = E(X^2) - E(X)^2$和标准差$\sigma = \sqrt{\operatorname{Var}(X)}$衡量$X$在其均值附近的离散程度。$\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$，且当$p = P(A)$时$\operatorname{Var}(I_A) = p(1 - p)$。
9. 对于独立的随机变量，$E(XY) = E(X)E(Y)$和$\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y)$。没有独立性时，方差的规则可能失效：$\operatorname{Var}(X + X) = 4\operatorname{Var}(X)$。

## 记号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $P(.)$ | 事件的概率，例如$P(X = 2)$ | @sec:rvr-numbers |
| $E(.)$ | 随机变量的期望值 | @sec:rvr-expected |
| $\operatorname{Var}(.)$ | 随机变量的方差 | @sec:rvr-spread |
| $\sigma$ | 随机变量的标准差 | @sec:rvr-spread |
