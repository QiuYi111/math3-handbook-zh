---
title: 链接：集合的大小
---

本节展望N6测量内容。本书后续任何章节均不依赖于此部分内容。

## 绝对值作为测度的一个因子 {#sec:lcmp-n6-link link=N6}

设$K$是一个局部域，其剩余域有$q$个元素。它的加法群是局部紧的。由N6的一个定理，它有一个哈尔测度$\mu$，即一个满足$\mu(x + E) = \mu(E)$的测度，其中对所有的$x \in K$和所有的博雷尔集$E$都成立。它在紧集上有限，在非空开集上为正。在这些性质下，$\mu$在相差一个常数因子的意义下唯一（@thm:rmk-haar）。我们选择这个因子，使得$\mu(\mathcal{O}_K) = 1$。

环$\mathcal{O}_K$是$q^n$个$\pi^n\mathcal{O}_K$的不相交并集（@exr:lcmp-index）。它们具有相同的测度，所以$\mu(\pi^n\mathcal{O}_K) = q^{-n}$。半径为$p^{-n}$的$\mathbb{Q}_p$的测度是$p^{-n}$。单位的测度是$\mu(U_K) = \mu(\mathcal{O}_K) - \mu(\pi\mathcal{O}_K) = 1 - \frac1q$。

::: proposition prop:lcmp-haar (归一化的绝对值作为因子) {lean="none: Mathlib has the Haar character of a field, but not its equality with the normalized absolute value"}
对于$x \in K^\times$以及每一个贝氏集$E \subseteq K$，都有$\mu(xE) = \lvert x \rvert_K \, \mu(E)$。
:::

::: proof
用 $x$ 乘以是 $K$ 的一个同胚，且是其加法群的自同构。因此 $E \mapsto \mu(xE)$ 也是一个哈拉测度，且它等于 $c\mu$ 乘以一个数 $c > 0$。取 $E = \mathcal{O}_K$ 和 $x = \pi^nu$ 与一个单位 $u$ 相乘。然后得到 $xE = \pi^n\mathcal{O}_K$ 和 $c = \mu(\pi^n\mathcal{O}_K) = q^{-n} = \lvert x \rvert_K$，因为 $n < 0$，而 $\mathcal{O}_K = \pi^{-n}(\pi^n\mathcal{O}_K)$。
:::

该公式对阿基米德局部域成立。在$\mathbb{R}$处，因子是通常的$\lvert x \rvert$。在$\mathbb{C}$处，它是$\lvert x \rvert^2$，因为乘以$x$会使面积扩大$\lvert x \rvert^2$倍。这正是数域在复数域上的乘积公式所需的那个平方因子（@thm:padl-places）。因此，一个定义在所有地方都给出了正确的因子：$x$如何拉伸测度？
