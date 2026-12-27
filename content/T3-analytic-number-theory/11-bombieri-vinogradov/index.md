---
title: Bombieri-Vinogradov 定理
---

到$x = 10^6$为止共有78498个质数。对于模数$q$，它们属于$\varphi(q)$个剩余类，每个类应包含约$\frac{\operatorname{li}(x)}{\varphi(q)}$个质数。其中一类是最差的。@fig:anbv-opening显示了每个$q \le 300$的误差。

::: figure fig:anbv-opening {fig=t3-anbv-opening width=0.98}
点：对$x = 10^6$和每个$q \le 300$，在$a$与$q$互素的类中，$|\pi(x; q, a) - \frac{\operatorname{li}(x)}{\varphi(q)}|$的最大值。短横线：小于180的$\frac{\sqrt x}{\varphi(q)}$。
:::

所有这些误差都很小，广义黎曼假设说它们总是很小。该假设尚未证明，甚至对一个模数也未证明。本章证明这些误差在模数上平均起来很小。对直到接近$\sqrt x$的所有$q$，最大误差之和小于$x$除以$\log x$的任意固定次幂。在许多应用中，这起到了假设的作用。

## 目标

学完本章后，你可以：

- 用本原特征表示类中的误差，并说明每一步的代价；
- 用沃恩恒等式和大筛法证明$\psi(y, \chi)$的平均值定理；
- 证明Bombieri-Vinogradov定理，并指出证明中哪一步无法给出常数的计算方法；
- 求模数不超过$x$时的误差平方平均值，以及$p - 1$的平均约数个数；
- 说明什么是分布水平，并计算所有不超过$Q$的模数的误差。

## 先决条件

本章结合了三个工具：沃恩的恒等式（@thm:anex-vaughan）、带最大值函数的双线性大筛法（@thm:anls-bilinear）以及西格尔-瓦尔菲什定理（@thm:ansg-siegel-walfisz）。我们还使用了本原特征（@thm:anch-primitive）、波利亚-维诺格拉多夫不等式（@thm:anch-polya-vinogradov）以及布伦-蒂奇马什不等式（@thm:anls-brun-titchmarsh）。

如同第8章一样，$\operatorname{li}(x) = \int_2^x \frac{dt}{\log t}$。求和$\sum^*_{\chi \bmod q}$遍历模$q$的所有本原特征。在本章中，不带下标的$C$表示@lem:anbv-phi-sum的$\frac{\zeta(2)\zeta(3)}{\zeta(6)} = 1.9436\ldots$。
