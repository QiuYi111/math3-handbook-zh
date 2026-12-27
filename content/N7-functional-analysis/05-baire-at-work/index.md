---
title: Baire 范畴定理的应用：一致有界性、开映射与闭图像
---

设$T_k f = k \big( f(1/k) - f(0) \big)$，这是$f$在$[0, 1/k]$上的割线斜率。对多项式$p$，$T_k p$趋于$p'(0)$，所以数值$T_k p$有界。对$f(x) = \sqrt{x}$则有界不成立：$T_k f = \sqrt{k}$。@fig:omap-opening同时展示这两种情形。在多项式空间上配以上确界范数时，每个$T_k$都有界，且该族在每一点处有界，但其范数增长。在完备空间$C[0, 1]$中这不可能发生，因此必然出现诸如$\sqrt{x}$这样的函数。

::: figure fig:omap-opening {fig=n7-omap-opening width=0.95}
左：$\sqrt{x}$ 及其在 $[0, 1]$、$[0, \frac14]$ 和 $[0, \frac1{16}]$ 上的割线，斜率为 $1$、$2$ 和 $4$。右：斜率 $T_k \sqrt{x} = \sqrt{k}$ 逐渐增大，而 $p(x) = x - x^2$ 的 $T_k p = 1 - 1/k$ 趋于 $p'(0) = 1$。
:::

N3 证明了 Baire 定理和一致有界原理。本章把它们应用于 Banach 空间，得到关于有界算子的三个定理。Banach-Steinhaus 定理判定算子序列何时逐点收敛。开映射定理表明，映满 Banach 空间的有界算子把开集映为开集，因此有界双射的逆也有界。闭图像定理则用一个关于算子图像的较弱条件证明算子有界。

## 目标

学完本章后，你可以：

- 根据范数判断算子序列是否逐点收敛，如求积公式和 Fourier 部分和的情形；
- 用 Baire 定理和逐次逼近法证明开映射定理；
- 用有界逆定理比较完备范数，并证明某个映射不是满射；
- 用闭图像定理证明算子有界，并识别闭但无界的算子；
- 找到到补子空间上的有界投影；
- 用 Newton 法求解非线性积分方程，其中只知道导数是双射。

## 先决条件

从 N3 部分，你需要 Baire 定理（@thm:baire-category、@cor:baire-category）和一致有界原理（@thm:baire-uniform-boundedness）。你还需要 Weierstrass 定理（@thm:sw-weierstrass），以及 Banach 空间中的反函数定理和 Newton 法（@thm:bder-inverse-function、@thm:bder-newton）。第一章需要商空间和补子空间（@def:bsp-quotient-norm、@def:bsp-complemented）。第二章需要正交投影（@prop:hilb-projection-operator）。第三章需要对偶空间和 Volterra 算子（@def:bop-dual、@def:bop-volterra），第四章需要二次对偶（@def:hahn-bidual）。

标量是实数。所有算子都是线性的。赋范空间上的算子都是有界的，除非文中给出了它的定义域。
