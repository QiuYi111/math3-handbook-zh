---
title: 可测映射
---

为了测量 @fig:mfn-opening 中阶梯的各步，我们必须测量使 $f$ 的值介于两个高度之间的集合。本节正是讨论这个问题，并说明只需少数几个这样的集合就够了。

## 一个例子

设 $f$ 在 $[0, 3)$ 上取值为 $1$ 于 $[0, 1)$ 上，取值为 $3$ 于 $[1, 2)$ 上，取值为 $2$ 于 $[2, 3)$ 上。对高度集合 $B$，原像 $f^{-1}(B) = \{x : f(x) \in B\}$ 是取值落在 $B$ 中的那些部分的并。于是 $f^{-1}([2, 5]) = [1, 3)$、$f^{-1}(\{1\}) = [0, 1)$ 和 $f^{-1}((3.5, 4)) = \emptyset$。每个原像都是这三部分的 $8$ 种并之一，且都是博雷尔集。

集合 $\{f > t\} = f^{-1}((t, \infty))$ 更少：
$$ \{f > t\} = \begin{cases} [0, 3) & t < 1, \\ [1, 3) & 1 \le t < 2, \\ [1, 2) & 2 \le t < 3, \\ \emptyset & t \ge 3. \end{cases} $$
它们不会直接给出各部分的所有并，但其余的并可由集合运算得到。例如 $f^{-1}(\{1\}) = \{f > 0\} \setminus \{f > 1\}$，以及 $f^{-1}(\{2\}) = [2, 3) = \{f > 1\} \setminus \{f > 2\}$。下面说明这种做法总是可行。

## 可测映射

::: definition def:mfn-measurable (可测映射)
设$(X, \mathcal{A})$和$(Y, \mathcal{B})$为可测空间。映射$f : X \to Y$称为**可测映射**，当且仅当$f^{-1}(B) \in \mathcal{A}$对每一个$B \in \mathcal{B}$成立。当$Y = \mathbb{R}$配备博雷尔集时，称$f$为可测函数。当$X$是带有其博雷尔集$\mathcal{B}(X)$和$Y = \mathbb{R}$的拓扑空间时，称$f$为**博雷尔可测**的。
:::

所以可测性取决于两个 σ-代数。若 $X$ 上的 σ-代数是幂集，则每个映射都可测。若它是 $\{\emptyset, X\}$，则只有常值实函数可测。集合 $E \subseteq X$ 的示性函数 $\mathbf{1}_E$ 可测，当且仅当 $E \in \mathcal{A}$：它的原像为 $\emptyset$、$E$、$E^c$ 和 $X$。

我们最常使用的事实是：原像保持σ-代数的操作：
$$ f^{-1}(Y \setminus B) = X \setminus f^{-1}(B), \qquad f^{-1}\Big(\bigcup_n B_n\Big) = \bigcup_n f^{-1}(B_n) . $$
因此，对于任意映射 $f : X \to Y$，家族 $\{B \subseteq Y : f^{-1}(B) \in \mathcal{A}\}$ 是定义在 $Y$ 上的 σ-代数。这给出了我们最常使用的检验方法。

::: proposition prop:mfn-test-sets (生成元就够了)
设 $f : X \to Y$ 是一个可测空间的映射，设 $\mathcal{B} = \sigma(\mathcal{C})$ 是 $\mathcal{C}$ 家族中 $Y$ 的子集。则 $f$ 是可测的，当且仅当 $f^{-1}(C) \in \mathcal{A}$ 对每个 $C \in \mathcal{C}$ 成立。特别地，一个函数 $f : X \to \mathbb{R}$ 是可测的，当且仅当 $\{f > t\} \in \mathcal{A}$ 对每个有理数 $t$ 成立，且将 $\{f \ge t\}$、$\{f < t\}$ 或 $\{f \le t\}$ 代替 $\{f > t\}$ 时，结论同样成立。
:::

::: proof
族$\mathcal{D} = \{B : f^{-1}(B) \in \mathcal{A}\}$是$Y$上的一个σ-代数。若它包含$\mathcal{C}$，则由@def:salg-generated可知它包含$\sigma(\mathcal{C}) = \mathcal{B}$。对于实值函数，由@prop:salg-borel-generators可知，带有理数$t$的半直线$(-\infty, t]$生成$\mathcal{B}(\mathbb{R})$。它们的补集$(t, \infty)$生成同一个σ-代数。因此，集合$\{f > t\}$已经足够，集合$\{f \le t\}$也同样足够。对于另外两种形式，注意$\{f \ge t\} = \bigcap_{k} \{f > t - 1/k\}$和$\{f < t\} = \{f \ge t\}^c$，反过来也有$\{f > t\} = \bigcup_k \{f \ge t + 1/k\}$。
:::

@fig:mfn-preimage展示了二元函数的判别准则。集合$\{f > t\}$是平面上这样一部分：图形在此部分上位于高度$t$之上。对于连续的$f$，它是水平曲线内部的区域。

::: figure fig:mfn-preimage {fig=n6-mfn-preimage width=0.95}
左：函数$f(x, y) = e^{-(x^2 + 2y^2)} + 0.6 e^{-((x - 1.8)^2 + y^2)/0.3}$沿直线$y = 0$的图像，被高度$t = 0.5$截开。右：平面中的集合$\{f > 0.5\}$，即水平曲线$f = 0.5$的内部；这里该集合由两部分组成。
:::

## 连续且单调的函数

::: proposition prop:mfn-continuous-borel (连续映射是博雷尔可测的。)
设$X$和$Y$为拓扑空间，各自赋以博雷尔σ-代数。每个连续映射$f : X \to Y$都是可测的。每个单调函数$f : \mathbb{R} \to \mathbb{R}$都是博雷尔可测的。
:::

::: proof
对于开集$U \subseteq Y$，原像$f^{-1}(U)$在$X$中是开集，因此是博雷尔集。开集生成$\mathcal{B}(Y)$，所以@prop:mfn-test-sets适用。若$f$递增且$f(x) > t$，则对所有$y \ge x$有$f(y) > t$。因此$\{f > t\}$是空集、整个$\mathbb{R}$，或是半直线$(a, \infty)$或$[a, \infty)$。这些都是博雷尔集。对于递减的$f$，用$-f$；其集合$\{-f > t\} = \{f < -t\}$通过同样的判别准则给出结论。
:::

所以，N1中的连续函数是博雷尔可测的。一个递增函数即使在无穷多个点处跳跃，仍可以是博雷尔可测的。

可测映射的复合与连续映射的复合方式相同。

::: proposition prop:mfn-composition (复合)
设$f : X \to Y$和$g : Y \to Z$是可测空间之间的可测映射。则$g \circ f : X \to Z$是可测的。特别地，若$f : X \to \mathbb{R}$可测且$g : \mathbb{R} \to \mathbb{R}$博雷尔可测，则$g \circ f$可测。
:::

::: proof
对于可测集$C \subseteq Z$，集合$g^{-1}(C)$在$Y$中可测，且$(g \circ f)^{-1}(C) = f^{-1}(g^{-1}(C))$在$X$中可测。
:::

所以$|f|$、$f^2$、$e^f$和$\arctan f$在$f$可测时也是可测的。

映入$\mathbb{R}^n$的映射可归结为其坐标。映射$F = (f_1, \dots, f_n) : X \to \mathbb{R}^n$关于$\mathcal{B}(\mathbb{R}^n)$可测，当且仅当每个$f_i$都可测。一个方向成立，因为每个坐标都是$f_i = \pi_i \circ F$，其中投影$\pi_i$是连续的。对另一个方向，盒子$(a_1, b_1] \times \dots \times (a_n, b_n]$由@prop:salg-dyadic生成$\mathcal{B}(\mathbb{R}^n)$，而这类盒子的$F^{-1}$是$\bigcap_i \{a_i < f_i \le b_i\}$。

::: check chk:mfn-measurable
1. 设$X = \{1, 2, 3, 4\}$，赋以σ-代数$\{\emptyset, \{1, 2\}, \{3, 4\}, X\}$。函数$f = \mathbf{1}_{\{1\}}$、$g = 5 \cdot \mathbf{1}_{\{3, 4\}}$和$h(x) = x$中哪些是可测的？
2. 对$f(x) = x^2$在$\mathbb{R}$上求集合$\{f > t\}$，并验证每个集合都是博雷尔集。
3. 设$E \subseteq \mathbb{R}$是一个非博雷尔集。$\mathbf{1}_E$是博雷尔可测的吗？$\mathbf{1}_E - \mathbf{1}_E$呢？
:::
