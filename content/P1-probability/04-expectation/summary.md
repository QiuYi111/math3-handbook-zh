---
title: 本章小结
---

- 离散随机变量的期望是$\mathbb{E}[X] = \sum_x x \, p_X(x)$，当该级数绝对收敛时（@def:expectation-discrete）。绝对收敛使得级数的和与数值的顺序无关。
- 具有密度的随机变量的期望是$\mathbb{E}[X] = \int x \, f_X(x) \, dx$，当$\int |x| f_X(x) \, dx < \infty$时成立（@def:expectation-density）。柯西分布没有均值，其滑动平均不收敛。
- 对于每个随机变量，其期望是将变量向下取整到更细的网格时的平均值的极限。当$\mathbb{E}[|X|] < \infty$（@def:expectation-general）时，该变量是可积的。此定义与两种情形（@thm:exp-general-agrees）一致。
- 期望是线性的且单调的，无需独立性条件（@thm:linearity-expectation）。指示变量的和可得到许多均值，且只需少量工作。$g(X)$的均值为$\sum g(x) p_X(x)$或$\int g(x) f_X(x) \, dx$（@thm:lotus）。
- 方差$\operatorname{Var}(X) = \mathbb{E}[(X - \mu)^2] = \mathbb{E}[X^2] - \mu^2$衡量离散程度，且$\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$（@prop:variance-formula）。标准差是其平方根，各阶矩为$\mathbb{E}[X^k]$。
- 马尔可夫：$\mathbb{P}(X \ge a) \le \mathbb{E}[X]/a$对于$X \ge 0$。切比雪夫：$\mathbb{P}(|X - \mu| \ge k\sigma) \le 1/k^2$（@thm:markov-inequality，@thm:chebyshev-inequality）。
- Jensen 不等式：对凸函数$\varphi$，$\varphi(\mathbb{E}[X]) \le \mathbb{E}[\varphi(X)]$成立（@thm:jensen）。证明在均值处使用支撑线。
- 尾部公式：对取值在$\{0, 1, 2, \ldots\}$中的$N$，有$\mathbb{E}[N] = \sum_{n \ge 1} \mathbb{P}(N \ge n)$；对$X \ge 0$，有$\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > x) \, dx$（@prop:tail-formula）。圣彼得堡游戏的期望值为无穷大。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{E}[X]$ | 随机变量 $X$ 的期望值 | @sec:exp-discrete |
| $\operatorname{Var}(X)$ | 随机变量 $X$ 的方差 | @sec:exp-variance |
| $\sigma$ | 随机变量的标准差，其方差的平方根 | @sec:exp-variance |
