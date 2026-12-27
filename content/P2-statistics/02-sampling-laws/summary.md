---
title: 本章小结
---

- 统计量是不含未知参数的样本的函数；它的分布称为抽样分布（@def:sdist-statistic，@def:sdist-sampling-distribution）。对于任意独立同分布的样本，$\mathbb{E}[\overline{X}_n] = \mu$，$\operatorname{Var}(\overline{X}_n) = \frac{\sigma^2}{n}$和$\mathbb{E}[S_n^2] = \sigma^2$（@prop:sdist-mean-of-mean，@prop:sdist-unbiased-s2）。
- 正态向量是$\boldsymbol\mu + A\mathbf{Z}$；其分布$\mathcal{N}_p(\boldsymbol\mu, \Sigma)$只取决于$\boldsymbol\mu$和$\Sigma = AA^{\mathsf T}$（@def:sdist-mvn）。正态向量的仿射像仍是正态向量，不相关的块相互独立（@thm:sdist-mvn-affine，@thm:sdist-mvn-independence）。
- 正交变换保持标准正态分布，因此到正交子空间上的投影相互独立（@prop:sdist-orthogonal-invariance，@cor:sdist-independent-projections）。
- $\chi^2(k)$是$\lVert \mathbf{Z} \rVert^2$在$\mathbb{R}^k$中的分布，其均值为$k$，方差为$2k$，并且对于秩为$r$的投影$P$，有$\mathbf{Z}^{\mathsf T}P\mathbf{Z} \sim \chi^2(r)$（@prop:sdist-chi-squared-mgf，@thm:sdist-projection-chi-squared）。它的分布函数是$P(\frac k2, \frac x2)$（@alg:sdist-incomplete-gamma）。
- 对于正态样本，$\overline{X}_n$和$S_n^2$相互独立，$\overline{X}_n \sim \mathcal{N}(\mu, \frac{\sigma^2}{n})$和$\frac{(n - 1)S_n^2}{\sigma^2} \sim \chi^2(n - 1)$（@thm:sdist-normal-sample）。
- $\frac{Z}{\sqrt{V/k}} \sim t(k)$；正态样本的标准化均值服从分布$t(n - 1)$（@def:sdist-t，@cor:sdist-t-normal-sample）。$\frac{U/m}{V/n} \sim F(m, n)$，且$T^2 \sim F(1, k)$（@def:sdist-f，@prop:sdist-t-squared-f）。它们的分布函数是$I_x(a, b)$（@alg:sdist-incomplete-beta）的取值，分位点由@alg:sdist-quantile计算。
- Slutsky定理表明，任何方差有限的样本，其标准化均值近似服从正态分布（@thm:sdist-slutsky，@cor:sdist-studentized-mean）。若$\sqrt n(Y_n - \theta) \xrightarrow{d} \mathcal{N}(0, \tau^2)$，则delta方法给出$\sqrt n(g(Y_n) - g(\theta)) \xrightarrow{d} \mathcal{N}(0, g'(\theta)^2\tau^2)$（@prop:sdist-delta-method）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{N}_p(\boldsymbol\mu, \Sigma)$ | $\mathbb{R}^p$上的正态分布 | @sec:sdist-mvn |
| $\Sigma$ | 随机向量的协方差矩阵 | @sec:sdist-mvn |
| $H$ | 赫尔默特矩阵 | @sec:sdist-orthogonal |
| $z_\alpha$ | $\mathcal{N}(0, 1)$的上侧$\alpha$分位点 | @sec:sdist-chi-squared |
| $\chi^2_{k,\alpha}$ | $\chi^2(k)$的上侧$\alpha$分位点 | @sec:sdist-chi-squared |
| $P(a, x)$, $Q(a, x)$ | 正则化不完全伽马函数 | @sec:sdist-chi-squared |
| $t(k)$ | 自由度为$k$的$t$分布 | @sec:sdist-t |
| $t_{k,\alpha}$ | $t(k)$的上侧$\alpha$分位点 | @sec:sdist-t |
| $F(m, n)$ | 自由度为$m$和$n$的$F$分布 | @sec:sdist-f |
| $F_{m,n,\alpha}$ | $F(m, n)$的上侧$\alpha$分位点 | @sec:sdist-f |
| $I_x(a, b)$ | 正则化不完全贝塔函数 | @sec:sdist-f |
