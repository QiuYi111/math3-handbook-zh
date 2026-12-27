---
title: 黎曼猜想：目前已知的内容
---

@fig:anrh-opening展示了临界带内ζ函数的前30个零点。它们全在中线上。黎曼在1859年写道，这可能对所有零点都成立[@riemann1859]。至今无人证明这一点，也无人找到不在该直线上的零点。

::: figure fig:anrh-opening {fig=t3-anrh-opening width=0.95}
条带$0 < \sigma < 1$，横轴$t$向右。点：$\frac12 \pm i\gamma$是前30个高度$\gamma$对应的零点，直到$\gamma_{30} = 101.3179$。方块：四个对称点作为示例。若有一个零点不在线上，就会伴随另外三个这样的点。
:::

直线上有无穷多个零点，而远离直线的零点很少。本章证明这两个结论，并说明它们对素数意味着什么。本章还解释计算机如何证明某个高度以内没有漏掉零点。

## 目标

学完本章后，你可以：

- 把黎曼猜想转化为关于$\mu(n)$、素数和最小公倍数的陈述；
- 证明$\zeta(s)$有无穷多个实部为$\frac12$的零点；
- 用利特伍德引理统计不在线上的零点，并将这一计数用于短区间内的素数；
- 由黎曼假设推导出林德勒夫假设。
- 用计算机证明一份零点列表完整。
- 对每个主要结论，说明它是已证明的、猜想还是条件性的。

## 预备知识

你需要临界带内的 ζ 函数（第 2 章）、@thm:anxf-riemann-von-mangoldt、显式公式（@thm:anxf-explicit）、利特伍德的无零点区域（@thm:anex-littlewood）以及均值定理（@thm:anls-mean-value）。复分析部分用到最大模原理（@cor:cif-maximum-boundary）和 Jensen 公式（@thm:ent-jensen）。

和前面一样，$\operatorname{li}(x) = \int_2^x \frac{dt}{\log t}$。而$\rho = \beta_\rho + i\gamma_\rho$是一个非平凡零点，按重数计。字母$\varepsilon$表示任意正数，常数可以依赖于它。
