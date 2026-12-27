---
title: Liouville 数与$e$和$\pi$的超越性
---

如何证明一个数不是任何非零整系数多项式的根？在@fig:dliu-constant中，一个小数展开就能说明这一点：这些分数太好了。对于$e$和$\pi$，没有任何分数足够好。这里的证明需要为多个数找一个共同的分母。

::: figure fig:dliu-constant {fig=t8-dliu-constant width=0.95}
Liouville 常数的前$30$位小数，以及分母为$10$、$10^2$、$10^6$和$10^{24}$的分数。每一段连续的零都给出一个分数，它比其分母所表明的还要好得多。
:::

## 目标

学完本章后，你可以：

- 说明 Liouville 数集在哪些意义下是“大”的，在哪些意义下是“小”的；
- 把一列好分数转化为对所有分数的下界；
- 用 Hermite 积分证明$e$和$\pi$是超越数；
- 说出超越性证明的四个步骤；
- 证明$\pi$不是 Liouville 数。

## 预备知识

从 A5 需要代数数、Liouville 定理（@thm:aclo-liouville）和对称多项式（@thm:splf-symmetric-fundamental）。从 N3 需要 Baire 定理（@cor:baire-category），从 N6 需要 Hausdorff 维数（@def:haus-dimension），从 N5 需要线段上的积分（@thm:cint-primitive-integral）。@sec:dliu-zeta-two用到 T1 中的 Chebyshev 函数（@def:cheb-theta-psi）和 N2 中的反常二重积分。从本卷第 2 章需要无理性指数（@def:dcfr-irrationality-exponent）。
