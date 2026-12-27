---
title: Hahn-Banach 定理
---

在平面上，设$M$为第一轴，设$f(t, 0) = t$。对于每种范数$\lVert \cdot \rVert_1$、$\lVert \cdot \rVert_2$和$\lVert \cdot \rVert_\infty$，都有$\lVert (t, 0) \rVert = |t|$，因此$f$在$M$上的范数为$1$。哪些在整个平面上的函数泛$F(x, y) = x + c y$能以相同的范数$1$扩展$f$？答案取决于范数。@fig:hahn-opening展示了这一点。

::: figure fig:hahn-opening {fig=n7-hahn-opening width=0.95}
$\lVert \cdot \rVert_1$、$\lVert \cdot \rVert_2$和$\lVert \cdot \rVert_\infty$的单位球，以及穿过这些单位球一侧的$x + c y = 1$到$(1, 0)$的直线。对于$\lVert \cdot \rVert_1$中的每一个$c \in [-1, 1]$，都对应这样一条直线。而对于另外两个范数，仅有$c = 0$能产生这样的直线。灰色的线条是$c = \pm\frac12$。
:::

函数$F$的范数为$1$，当且仅当直线$F = 1$在$(1, 0)$处与单位球相切且不穿过它。球的一个角允许取值区间$c$的一整段。每种情况下至少存在一个延拓。

本章证明：在每个赋范空间的每个子空间上，都存在具有相同范数的扩张。这就是Hahn-Banach定理。它有两种形式：一种是分析形式，将一个函数在次线性泛函之下进行扩张；另一种是几何形式，通过闭超平面将两个凸集分开。这两种形式构成了后几章大部分对偶理论的基础。它们表明，赋范空间有足够的泛函来分离其点，该空间可以等距地嵌入到它的二共轭空间中，并且$\ell^\infty$有对应的泛函，而$\ell^1$没有提供。

## 目标

学完本章后，你可以：

- 找出在有限维空间中，具有相同范数的函数泛函的所有延拓，通过一步延拓区间的方法。
- 用齐尔诺（Zorn）引理证明哈恩-巴拿赫定理，并在可分空间中不使用该引理进行证明。
- 寻找一个函数，使其在向量的范数上取得极值，并计算从其对偶空间到闭子空间的距离；
- 将赋范空间等距嵌入其二范空间中，并将其完备化视为该空间中的闭包；
- 计算凸集的闵可夫斯基函数，并用一个闭超平面分离两个凸集。
- 构造一个巴拿赫极限，并利用它证明$\ell^\infty$的对偶空间大于$\ell^1$。

## 先决条件

从A2部分你需要Zorn引理（@thm:fld-zorn）、对偶空间以及到双对偶空间的评价值映射（@def:dual-space、@def:dual-evaluation-map），以及 annihilators（@def:dual-annihilator）。从N3部分你需要赋范空间、有界线性映射以及算子范数（@def:nsp-normed-space、@def:nsp-bounded-operator、@def:nsp-operator-norm）。你还需要@cor:nsp-finite-dim中关于有限维空间的性质。从第一章你需要$\ell^p$、$c$和$c_0$这些空间，完备化（@thm:bsp-completion）以及补子空间（@def:bsp-complemented）。从第三章你需要赋范空间的对偶$X^*$（@def:bop-dual），以及$\ell^1$、$\ell^p$和$c_0$的对偶。

标量是实数，如同前几章一样，除了第4.2节关于复空间的部分。在赋范空间上的函数称为线性泛函，当它有界时我们称之为有界的线性泛函。
