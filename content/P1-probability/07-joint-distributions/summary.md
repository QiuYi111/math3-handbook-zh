---
title: 本章小结
---

- 随机向量$(X, Y)$是同一个概率空间上的一对随机变量。它的联合分布$\mu_{X,Y}$给出平面内每个博雷尔集的概率，联合分布函数$F_{X,Y}(x, y) = \mathbb{P}(X \le x, Y \le y)$则决定它（@def:random-vector、@def:joint-cdf、@thm:jd-joint-cdf-determines）。
- 离散随机变量对具有联合概率质量函数$p_{X,Y}$，连续的随机变量对可以具有联合密度$f_{X,Y}$。边缘分布可由按行求和或沿直线积分得到（@def:jd-joint-pmf、@def:joint-density、@prop:jd-marginal-pmf、@prop:jd-marginal-density）。边缘分布不能决定联合分布（@pit:jd-marginals-not-enough）。
- $X$和$Y$相互独立，当且仅当事件$\{X \in A\}$和$\{Y \in B\}$相互独立；对于有密度的随机变量对，当且仅当联合密度等于两个边缘密度的乘积（@def:independent-random-variables、@thm:independence-product-density）。独立变量的函数仍然相互独立（@prop:jd-functions-independent）。
- 独立变量之和的分布是它们各自分布的卷积（@prop:jd-convolution-pmf、@thm:convolution-density）。独立的泊松变量之和仍为泊松分布，独立的正态变量之和仍为正态分布（@thm:jd-poisson-sum、@ex:jd-normal-sum）。
- 对于独立变量，$\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$（@thm:expectation-product-independent）。协方差$\operatorname{Cov}(X, Y)$衡量两个变量一同变化的程度；和的方差等于两两协方差之和，对于不相关的变量，方差可以直接相加（@def:covariance、@thm:variance-of-sum）。由此可得$\operatorname{Var} \operatorname{NegBin}(r, p) = r(1-p)/p^2$（@ex:jd-negative-binomial-variance）。
- 由柯西-施瓦茨不等式，相关系数$\rho(X, Y)$位于$[-1, 1]$内，且$|\rho| = 1$当且仅当两个变量有线性关系时成立（@def:correlation、@thm:cauchy-schwarz-expectation、@prop:correlation-bounds）。不相关的变量也可能相互依赖（@fig:jd-zero-correlation-dependent）。
- 平面上的变量替换会使密度乘以雅可比行列式的绝对值。伯特兰的三个随机弦模型分别给出$\frac13$、$\frac12$和$\frac14$，模拟结果与每个模型都相符（@sec:jd-change-of-variables）。
- 双变量正态分布的边缘分布都是正态分布，相关系数为$\rho$，它由两个独立的正态变量经线性变换得到。对于这种分布，不相关的变量相互独立（@def:bivariate-normal、@prop:jd-bivariate-normal、@thm:jd-bivariate-normal-independence）。它的等高线是椭圆（@fig:jd-bivariate-normal-contours）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $F_{X,Y}(x, y)$ | 变量对$(X, Y)$的联合分布函数 | @sec:jd-random-vectors |
| $\mu_{X,Y}$ | 变量对$(X, Y)$的联合分布 | @sec:jd-random-vectors |
| $p_{X,Y}(x, y)$ | 离散二维随机变量的联合概率质量函数 | @sec:jd-joint-densities |
| $f_{X,Y}(x, y)$ | 一对变量的联合密度 | @sec:jd-joint-densities |
| $p * q$, $f * g$ | 两个概率质量函数或两个密度函数的卷积 | @sec:jd-sums |
| $\operatorname{Cov}(X, Y)$ | $X$与$Y$的协方差 | @sec:jd-covariance |
| $\rho(X, Y)$ | $X$与$Y$的相关系数 | @sec:jd-covariance |
