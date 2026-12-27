---
title: 保持测度的映射
---

::: definition def:mps-system (保测映射与系统)
设$(X, \mathcal{B}, \mu)$和$(Y, \mathcal{C}, \nu)$为测度空间。可测映射$T : X \to Y$是一个**保测映射**，如果
$$ \mu(T^{-1}C) = \nu(C) \qquad \text{for each } C \in \mathcal{C} , $$ {#eq:mps-keep}
也就是说，如果 $T_*\mu = \nu$。一个**保测系统**，简称系统，是 $(X, \mathcal{B}, \mu, T)$ 与 $\mu(X) = 1$ 和一个保测映射 $T : X \to X$。
:::

我们还说 $T$ 保持 $\mu$，也说 $\mu$ 在 $T$ 下是不变的。我们用 $T$ 表示映射，用 $f, g$ 表示定义在 $X$ 上的函数；这里，N10 写作 $f$ 和 $\varphi$。该映射不必是满射或单射。由归纳法可知，对每个 $n \ge 0$，$T^n$ 都保持 $\mu$，并且 $T^{-n}A$ 是所有满足 $T^n x \in A$ 的 $x$ 组成的集合。如果两个集合的对称差 $A \mathbin{\triangle} B$ 是零测集，就说它们在零测集意义下相等。

没有人能对所有可测集检验 @eq:mps-keep。一个 π 系统已足够。

::: proposition prop:mps-pi-system (检验几组集合)
设 $\mu(X) = \nu(Y) < \infty$，并设 $\mathcal{P}$ 是 $Y$ 上的一个 π-系统，且它生成 $\mathcal{C}$。设 $T : X \to Y$ 是满足 $T^{-1}C \in \mathcal{B}$ 的映射，并且对每个 $C \in \mathcal{P}$ 都有 $\mu(T^{-1}C) = \nu(C)$。那么 $T$ 是保测映射。
:::

::: proof
集合$C$与$T^{-1}C \in \mathcal{B}$构成一个σ-代数，且包含$\mathcal{P}$，因此$T$是可测的。有限测度$T_*\mu$与$\nu$在$\mathcal{P}$和$Y$上一致。由@thm:salg-uniqueness可知它们相等。
:::

区间 $[a, b) \subseteq [0, 1)$ 与空集构成一个 π-系统，它生成博雷尔集。因此，由 @eq:mps-preimage 可以推出二倍映射保持 $m$。

::: proposition prop:mps-integral (检验函数)
设$T : X \to X$可测。则$T$保持$\mu$当且仅当
$$ \int f \circ T \, d\mu = \int f \, d\mu $$ {#eq:mps-integral}
对于每个可测$f : X \to [0, \infty]$，则对每个可积$f$，@eq:mps-integral成立。若$X$是带有其贝氏集的紧度量空间，且$\mu$为有限值，则只需检验连续函数$f : X \to \mathbb{R}$。
:::

::: proof
由@prop:lint-translation可知左边为$\int f \, d(T_*\mu)$。若$T_*\mu = \mu$，则得到@eq:mps-integral。反之，$f = 1_A$推出$\mu(T^{-1}A) = \mu(A)$。现在设$X$为紧致度量空间。每个开集都是可数个紧集的并，因此有限测度$\mu$和$T_*\mu$是Radon测度（@thm:rmk-regular）。若它们对连续函数的积分相同，则由@thm:rmk-riesz可知二者相等。
:::

所以 $\lVert f \circ T \rVert_p = \lVert f \rVert_p$ 对 $1 \le p \le \infty$ 成立。若 $f = g$ 几乎处处成立，则 $f \circ T = g \circ T$ 也几乎处处成立，因为零测集在 $T^{-1}$ 下的原像仍是零测集。

## 标准空间

本书中的大多数定理对任意概率空间都成立。有些定理则需要更多的结构。

::: definition def:mps-standard (标准空间)
一个**标准概率空间**是$(X, \mathcal{B}, \mu)$，其中$X$是紧度量空间$K$中的一个Borel子集，$\mathcal{B}$是$X$的Borel集合族，$\mu$是定义在$\mathcal{B}$上的概率测度。若一个空间通过一个双射且在两个方向上均可测，转化为这样的空间，则该空间也是标准的。在标准概率空间上的系统称为标准系统。
:::

区间 $[0, 1)$ 和环面都是标准空间。$\mathbb{R}$ 在其博雷尔集上带有一个概率测度，它也是标准空间，因为它与 $(0, 1)$ 同胚。可数个标准空间的乘积是标准空间，因为可数个紧度量空间的乘积仍是紧度量空间（@thm:metz-countable-product，@thm:tych-tychonoff）。我们用到两个性质。

- 一个可数的开球族生成 $\mathcal{B}$，并且它能分离点：对于 $x \ne y$，该族中恰有一个球包含这两个点中的一个。取有理半径，并把中心放在一个可数稠密集里。
- 在$K$上的测度$E \mapsto \mu(E \cap X)$是Radon测度。因此，每一个$B \in \mathcal{B}$都包含测度可以无限接近$\mu(B)$的紧集（@thm:rmk-regular）。

我们的σ-代数并不完备。一个零测集的子集不一定属于$\mathcal{B}$。

## 可逆系统

::: definition def:mps-invertible (可逆系统)
一个系统$(X, \mathcal{B}, \mu, T)$若存在一个$X' \in \mathcal{B}$满足$\mu(X') = 1$，使得$T$将$X'$单射映射到$X'$，且其逆映射$X' \to X'$是可测的，则称该系统为可逆的（简称“可逆”）。
:::

我们则可以省略空集 $X \setminus X'$，并把 $T$ 视为一个双射。逆映射也保留 $\mu$：对于可测集 $A \subseteq X'$，集合 $TA$ 是可测的，且 $\mu(TA) = \mu(T^{-1}(TA) \cap X') = \mu(A)$。

二倍映射不可逆。设$\mu(X') = 1$。则几乎每一个$x \in [0, \frac12)$都同时包含$x$和$x + \frac12$在$X'$中，且这两个点的像相同。

::: check chk:mps-systems
1. 设$X = \{1, \dots, n\}$对每个点具有测度$\frac1n$。哪些映射$T : X \to X$保持它？
2. 为什么@prop:mps-pi-system需要$\mu(X) = \nu(Y)$？用$\mathcal{P} = \{\emptyset\}$举个例子。
3. 让$T$保持$\mu$，并让$\mu(A) = 0$。证明几乎没有任何轨道会访问$A$。
:::
