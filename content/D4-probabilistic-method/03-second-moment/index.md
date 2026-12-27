---
title: 二阶矩法
---

假设随机图中$K_4$的平均出现次数很大。该图是否以接近1的概率包含一个$K_4$？@sec:fmm-limits指出，平均值大并不能决定这一点，因为某个稀有事件上计数可能极大。

@fig:smm-opening在$G(100, p)$的1000个样本中显示出$X$。均值为$2.51$时，大约每十个图就有一个没有$K_4$。均值为$28.59$时，每个图都有一个。

::: figure fig:smm-opening {fig=d4-smm-opening width=1}
$X$是$G(100, p)$的 1000 个样本中$K_4$的个数。（a）当$p = 2 \cdot 100^{-2/3}$时，均值为$2.51$，有 105 个样本满足$X = 0$。（b）当$p = 3 \cdot 100^{-2/3}$时，均值为$28.59$，计数在 5 到 66 之间，没有样本满足$X = 0$。虚线表示均值（Python 随机种子为 3）。
:::

切比雪夫不等式给出了$X$远离其均值的概率的上界，而 0 到均值的距离为$\mathbb{E} X$。因此$\mathbb{P}(X = 0) \le \operatorname{Var} X / (\mathbb{E} X)^2$。当方差相对于均值的平方很小时，计数值以高概率为正。本章将其应用于素因子、互不相同的子集和、$K_4$的阈值以及$G(n, 1/2)$的团数，并说明该方法在哪里失效。

## 目标

学完本章后，你可以：

- 用$\operatorname{Var} X / (\mathbb{E} X)^2$给出$\mathbb{P}(X = 0)$的上界，并用$\Delta$之和来估计计数的方差；
- 对满足$X \ge 0$的变量使用 Paley–Zygmund 不等式；
- 证明几乎所有整数$n \le N$都约有$\ln \ln N$个素因子；
- 证明$[n]$中$k$个整数构成的集合若子集和互不相同，则$k \le \log_2 n + \frac12 \log_2 \log_2 n + O(1)$；
- 证明$n^{-2/3}$是$G(n, p)$中出现$K_4$的阈值；
- 证明$G(n, 1/2)$的团数以高概率只取两个值之一；
- 给出一个图$H$，它使得平均副本数趋于无穷，而存在副本的概率趋于 0。

## 预备知识

从第 1 章中你需要一阶矩方法（@eq:fmm-first-moment）和计数的均值（@eq:fmm-mean-count）。从 P1 中你需要方差和协方差（@def:variance、@def:covariance）。你还需要和的方差（@thm:variance-of-sum）、切比雪夫不等式（@thm:chebyshev-inequality）以及柯西–施瓦茨不等式（@thm:cauchy-schwarz-expectation）。从 P3 中你需要知道两两独立的随机变量方差可加（@prop:indep-variance-pairwise）。从 D1 中你需要了解团（@def:col-clique-independent）和错排（@thm:derangement-count），从 F1 中需要了解整数的素因数分解。@sec:smm-k4和@sec:smm-clique用到前言中的随机图$G(n, p)$。
