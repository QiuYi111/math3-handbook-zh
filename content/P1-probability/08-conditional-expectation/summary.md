---
title: 本章小结
---

- 对满足$p_X(x) > 0$的离散$X$，条件概率质量函数是$p_{Y \mid X}(y \mid x) = p_{X,Y}(x, y) / p_X(x)$，即联合分布表中的一行除以该行的和（@def:conditional-pmf）。它是$y$上的概率质量函数（@prop:ce-conditional-pmf）。
- 对有联合密度且满足$f_X(x) > 0$的随机变量对，条件密度是$f_{Y \mid X}(y \mid x) = f_{X,Y}(x, y) / f_X(x)$，即把联合密度的一个切片重新缩放，使其面积为1（@def:conditional-density）。
- 条件分布的均值是$\mathbb{E}[Y \mid X = x]$（@def:conditional-expectation-value，@def:ce-value-density）。作为$x$的函数，它就是回归函数，用数据的分组均值可以估计它。
- 条件期望$\mathbb{E}[Y \mid X] = g(X)$是一个随机变量，是$X$的函数（@def:conditional-expectation）。塔式法则给出$\mathbb{E}[\mathbb{E}[Y \mid X]] = \mathbb{E}[Y]$，更一般地有$\mathbb{E}[h(X) Y] = \mathbb{E}[h(X) \, \mathbb{E}[Y \mid X]]$（@thm:tower-rule）。
- 条件方差是$\operatorname{Var}(Y \mid X) = \mathbb{E}[Y^2 \mid X] - \mathbb{E}[Y \mid X]^2$（@def:conditional-variance），并且$\operatorname{Var}(Y) = \mathbb{E}[\operatorname{Var}(Y \mid X)] + \operatorname{Var}(\mathbb{E}[Y \mid X])$：组内的离散程度加上组间的离散程度（@thm:total-variance）。
- 在所有函数$h(X)$中，条件期望的均方误差$\mathbb{E}[(Y - h(X))^2]$最小（@thm:best-predictor）。它是$Y$在$X$的函数空间上的正交投影。对二元正态分布，$\mathbb{E}[Y \mid X = x] = \rho x$用标准单位表示，也就是回归到均值。
- 一般而言，$\mathbb{E}[Y \mid X]$是这样的函数$g(X)$：对每个博雷尔集$B$，都有$\mathbb{E}[Y \mathbf{1}_{\{X \in B\}}] = \mathbb{E}[g(X) \mathbf{1}_{\{X \in B\}}]$（@def:ce-general）。它存在，并且在概率为0的事件上唯一（@thm:conditional-expectation-exists）。博雷尔与柯尔莫哥洛夫悖论表明：以概率为0的事件为条件时，结果取决于我们观测哪个变量。
- 对于由$N$个相互独立的项组成的随机和，各项的均值为$\mu$，方差为$\sigma^2$，且项数$N$与这些项相互独立，则其和$S$的均值为$\mathbb{E}[S] = \mathbb{E}[N] \mu$，方差为$\operatorname{Var}(S) = \mathbb{E}[N] \sigma^2 + \mu^2 \operatorname{Var}(N)$（@thm:wald-identity）。当$N$是具有有限均值的停时时，均值公式仍然成立。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $p_{Y \mid X}(y \mid x)$ | $Y$在$X = x$条件下的条件概率质量函数 | @sec:ce-discrete |
| $f_{Y \mid X}(y \mid x)$ | $Y$在$X = x$条件下的条件密度 | @sec:ce-densities |
| $\mathbb{E}[Y \mid X]$ | $Y$在$X$条件下的条件期望 | @sec:ce-tower |
| $\operatorname{Var}(Y \mid X)$ | $Y$在$X$条件下的条件方差 | @sec:ce-variance |
