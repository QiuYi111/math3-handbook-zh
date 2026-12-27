---
title: 离散谱与本质谱及韦伊定理
---

势阱$-2 \operatorname{sech}^2 x$对$-\frac{d^2}{dx^2} + V$有一个束缚态，更深的势阱$-6 \operatorname{sech}^2 x$有两个。高于$0$时，两个算子的谱都是自由算子的谱$[0, \infty)$，就好像势阱不存在一样（@fig:essp-opening）。

::: figure fig:essp-opening {fig=n12-essp-opening width=0.95}
(a) 势阱$-2 \operatorname{sech}^2 x$，其特征值为$-1$，特征函数为$\operatorname{sech} x$。(b) 势阱$-6 \operatorname{sech}^2 x$，其特征值为$-4$和$-1$，特征函数为$\operatorname{sech}^2 x$和$\operatorname{sech} x \tanh x$。每个特征函数画在其特征值的高度处；$0$上方的阴影带是谱$[0, \infty)$。
:::

本章将自伴算子的谱分为离散部分和本质部分。离散部分是有限重数的孤立特征值。由韦伊定理，本质部分在相对紧扰动下不变。因此，衰减的势不改变$[0, \infty)$，增长的势只留下特征值，周期势给出能带。

## 目标

学完本章后，你可以：

- 由算子的谱投影或韦伊序列求其离散谱与本质谱；
- 证明韦伊定理，并将其应用于$-\Delta + V$，讨论衰减的势，其中包括氢原子；
- 证明束缚势给出紧预解式，并将本质谱与弗雷德霍姆算子联系起来。
- 计算周期雅可比算子和克罗尼格-彭尼模型的能带，以及大盒子中势阱的特征值。

## 预备知识

第1至第7章：谱定理和紧预解式（@thm:spub-spectral、@prop:spub-spectrum-support、@thm:spub-compact-resolvent），闭形式（@thm:qfrm-representation、@lem:qfrm-compact-embedding），以及加藤和雷利希的定理（@thm:krel-kato-rellich、@thm:krel-kato）。N7：紧算子和弗雷德霍姆算子（@prop:fred-weak-to-norm、@def:fred-operator、@thm:fred-index-stable）。N6和N8：科尔莫戈罗夫-里斯定理、普朗歇尔定理和傅里叶级数（@thm:lsp-kolmogorov-riesz、@thm:plch-plancherel、@thm:ltwo-riesz-fischer）。

第7章的约定仍然适用：$\langle x, y \rangle$对$y$线性，$R(z) = (z - A)^{-1}$；$E$是自伴算子$A$的投影值测度，$\mu_x$是$x$的谱测度。$H_0 = -\Delta$是$H^2(\mathbb{R}^n)$上的算子，即傅里叶变换$\hat u(\xi) = \int u(x) e^{-2\pi i x \xi} \, dx$的乘子$4\pi^2 |\xi|^2$。
