---
title: 本章小结
---

- 计数变量$X$的 pgf 是$G_X(s) = \mathbb{E}[s^X] = \sum_k \mathbb{P}(X = k) s^k$（@def:pgf）。它在$|s| \le 1$上收敛，其系数是概率，并且能确定分布。均值为$G'(1)$，且$\operatorname{Var}(X) = G''(1) + G'(1) - G'(1)^2$（@prop:gf-pgf-moments）。
- 独立计数之和的 pgf 是各 pgf 的乘积（@thm:pgf-sum-independent）。项数为随机数$N$的和具有 pgf $G_N \circ G_X$（@prop:gf-random-sum）。
- 在分支过程里，第$n$代的生成函数是$G_n$，即$n$次后代生成函数的迭代（@def:branching-process）。灭绝概率是$G$在$[0, 1]$内的最小不动点，当且仅当$\mu \le 1$时，该概率为1，前提是$p_1 < 1$（@thm:extinction-probability）。
- 随机变量的矩母函数是$M_X(t) = \mathbb{E}[e^{tX}]$（@def:mgf）。对于正态分布，它是$e^{\mu t + \sigma^2 t^2/2}$（@prop:mgf-normal）。
- 若矩母函数在0附近有限，则它等于级数$\sum_n \mathbb{E}[X^n] t^n / n!$，且$M_X^{(n)}(0) = \mathbb{E}[X^n]$（@thm:mgf-moments）。
- 独立随机变量之和的矩生成函数是各个矩生成函数的乘积（@thm:mgf-sum-independent）。在0附近有限的矩生成函数决定了分布律（@thm:mgf-uniqueness），该结论见P3。矩并不总是能唯一确定一个分布律（@ex:gf-lognormal）。
- 矩母函数刻画尾部概率：$\mathbb{P}(X \ge a) \le e^{-ta} M_X(t)$，其中$t > 0$（@sec:gf-forward）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $G_X(s)$ | 一个计数随机变量的概率生成函数 $X$ | @sec:gf-pgf |
| $M_X(t)$ | $X$的矩生成函数 | @sec:gf-mgf |
