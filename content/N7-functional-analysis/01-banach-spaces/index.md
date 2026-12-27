---
title: 赋范空间与巴拿赫空间
---

$f(x) = x^2$ 和 $g(x) = x$ 在 $[0, 1]$ 中相差多远？最大的间隙是 $\frac14$，出现在 $x = \frac12$ 处。两图之间的面积是 $\int_0^1 (x - x^2) \, dx = \frac16$。根均方间隙是 $\big( \int_0^1 (x - x^2)^2 \, dx \big)^{1/2} = \sqrt{1/30} \approx 0.183$。每个数值都是 $f - g$ 的范数，每个范数对应一个不同的函数空间。@fig:bsp-opening 展示了第一个例子：$f$ 保持在以 $g$ 为中心、半宽为 $\frac14$ 的带状区域内，并在 $x = \frac12$ 处触及带状区域的边缘。

::: figure fig:bsp-opening {fig=n7-bsp-opening width=0.7}
$g(x) = x$与$f(x) = x^2$在$[0, 1]$上的图像，以及以$g$为中心、半宽为$\varepsilon = \frac14$的带状区域。抛物线始终在该带状区域内。在$x = \frac12$处的竖直线段是最大间隙$\lVert f - g \rVert_\infty = \frac14$。
:::

本章汇集全书后续使用的赋范空间，并讨论其中哪些是完备的。接着补充 N3 未给出的四个工具：商空间、单位球的形状、基、同构。在有限维中，这四个工具都很简单。在无限维中，每个工具都需要一个定理，或者有反例。

## 目标

学完本章后，你可以：

- 计算$\ell^p$、$c_0$、$C[0, 1]$和$L^p$中的范数，并通过包含关系比较这些空间。
- 证明$\ell^p$是完备的，并构造赋范空间的完备化；
- 计算商范数，并求出从该空间到有限余维闭子空间的有界投影。
- 判断一个空间是否严格凸或一致凸，并求出闭凸集中的最近点。
- 判断一个空间是否可分，并将一个连续函数在Faber-Schauder基底下展开；
- 建立两个赋范空间之间的同构，并利用单位球的极值点来证明这两个空间不等距。

## 预备知识

从 N3 需要：赋范空间和巴拿赫空间（@def:nsp-normed-space、@def:nsp-banach-space），绝对收敛级数判别法（@thm:nsp-absolute-series），有界线性映射（@thm:nsp-bounded-continuous）。还需要：有限维的结果（@cor:nsp-finite-dim、@thm:nsp-riesz-lemma），可分空间（@def:mtop-separable），以及度量空间的完备化（@thm:cmpl-completion-exists）。从 N6 需要：空间$L^p$，霍尔德不等式和闵可夫斯基不等式，以及里斯-菲舍尔定理（@thm:lsp-riesz-fischer）。从 A2 需要：商空间$V/W$（@def:quo-quotient-space）。

与 N3 和 N6 一样，本章所有空间都取实数为数量域。大多数定义和定理略作修改，也适用于复数量。
