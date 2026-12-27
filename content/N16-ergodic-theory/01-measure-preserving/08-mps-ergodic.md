---
title: 遍历系统
---

绕$\frac13$的旋转把集合$E = [0, \frac16) \cup [\frac13, \frac12) \cup [\frac23, \frac56)$映到自身（@fig:mps-ergodic）。因此$E$中的点永远留在$E$内，其补集中的点也是如此。该系统由两个更小的系统组成。本节研究不能这样拆分的系统。

集合$A \in \mathcal{B}$称为不变的，如果$T^{-1}A = A$：点属于$A$当且仅当它的像属于$A$。

::: definition def:mps-ergodic (遍历系统)
系统$(X, \mathcal{B}, \mu, T)$称为**遍历系统**，如果对每个不变集$A \in \mathcal{B}$，有$\mu(A) = 0$或$\mu(A) = 1$成立。我们也称$T$或$\mu$是遍历的。
:::

::: theorem thm:mps-ergodic-forms (遍历性的五种形式)
对于每一个系统，无论是否可逆，无论是否为标准形式，下列条件是等价的。

1. 这个系统是遍历的。
2. 如果$\mu(A \mathbin{\triangle} T^{-1}A) = 0$，那么$\mu(A)$是$0$或$1$。
3. 若$\mu(A) > 0$，则$\mu \big( \bigcup_{n \ge 1} T^{-n}A \big) = 1$：几乎每条轨道都会在某个时刻$n \ge 1$访问$A$。
4. 若$f : X \to \mathbb{C}$可测且$f \circ T = f$几乎处处成立，则$f$几乎处处为常数。
5. 若$\mu(A) > 0$和$\mu(B) > 0$，则$\mu(T^{-n}A \cap B) > 0$对某个$n \ge 1$成立。
:::

::: proof
*从1到2。* 集合$T^{-j}A \mathbin{\triangle} T^{-j-1}A = T^{-j}(A \mathbin{\triangle} T^{-1}A)$是零测集，因此对每个$n$，$A \mathbin{\triangle} T^{-n}A$都是零测集。故访问$A$无限次的点构成的集合$A^* = \bigcap_{N} \bigcup_{n \ge N} T^{-n}A$与$A$相差一个零测集。但$T^{-1}A^* = A^*$，所以$\mu(A) = \mu(A^*)$是$0$或$1$。

*从2到3。* 设 $B = \bigcup_{n \ge 1} T^{-n}A$。则 $T^{-1}B \subseteq B$ 和 $\mu(T^{-1}B) = \mu(B)$，所以 $\mu(B \mathbin{\triangle} T^{-1}B) = 0$。由于 $\mu(B) \ge \mu(T^{-1}A) > 0$，得 $\mu(B) = 1$。

*从3到5。* 由3可知，满足$n \ge 1$的集合$T^{-n}A \cap B$覆盖$B$，至多相差一个零测集，因此其中有一个集合具有正测度。

从5到1。如果$A$不变，所有集合$T^{-n}A \cap (X \setminus A)$都是空集。由5可知，$\mu(A) = 0$或$\mu(X \setminus A) = 0$。

*从2到4。* 取实部和虚部，因此让 $f$ 为实数。对于 $q \in \mathbb{Q}$，集合 $\{ f > q \}$ 与其原像 $\{ f \circ T > q \}$ 相差一个零测集，因此 $\mu \{ f > q \}$ 等于 $0$ 或 $1$。它在某个 $q$ 下为 $1$，在另一个 $q$ 下为 $0$。令 $c$ 为满足$1$的$q$的上确界。则 $f = c$ 几乎处处成立。

从4到2。将4应用于$f = 1_A$。
:::

根据形式4，一个系统是遍历的，当且仅当方程$U_T f = f$在$L^2$中只有常数解：在最后一步，函数$1_A$属于$L^2$。傅里叶级数可以检验这一点。

::: theorem thm:mps-rotation (旋转)
以勒贝格测度定义的圆的旋转 $R_\alpha$ 是遍历的，当且仅当 $\alpha$ 是无理数。
:::

::: proof
设$f \in L^2$的傅里叶级数为$\sum_n c_n e_n$。$U_T f$的级数为$\sum_n c_n e^{2 \pi i n \alpha} e_n$。因此$U_T f = f$说明对每个$n$有$c_n (e^{2 \pi i n \alpha} - 1) = 0$。若$\alpha$是无理数，则对$n \ne 0$，括号内部分不为$0$，所以$f = c_0$。若$\alpha = \frac pq$，则$e_q$不变且不是常数。
:::

::: figure fig:mps-ergodic {fig=n16-mps-ergodic width=0.95}
集合$A = [0, \frac16)$及其原像$R_\alpha^{-n}A$，每行对应一个$n$，从$0$到$11$。左图，$\alpha = \frac13$：各行重复，其并集为$E$，测度为$\frac12$。右图，$\alpha = \sqrt2 - 1$：这$12$行覆盖整个圆。
:::

::: proposition prop:mps-doubling (二倍映射)
带勒贝格测度的二倍映射是遍历的。
:::

::: proof
设 $f \in L^2$，其中满足 $f \circ T = f$，系数为 $c_n$。$f \circ T$ 的级数为 $\sum_n c_n e_{2n}$。我们将 $e_{2n}$ 的系数进行比较，得到 $c_{2n} = c_n$。因此，对 $n \ne 0$ 有 $c_n = c_{2n} = c_{4n} = \cdots$。由 @thm:hilb-parseval 知系数趋于 $0$，所以对 $n \ne 0$ 有 $c_n = 0$。
:::

::: proposition prop:mps-bernoulli-ergodic (伯努利移位)
每一个伯努利移位，无论是单边还是双边，都是遍历的。
:::

::: proof
设 $\sigma^{-1}A = A$。在单边移位中，对每个 $n$，$A = \sigma^{-n}A$仅依赖于 $x_n, x_{n+1}, \dots$。因此 $A$是独立随机变量的尾事件，由 @thm:indep-kolmogorov-01 可知 $\mu(A)$是 $0$或 $1$。

在双边移位中，令$\varepsilon > 0$。由@lem:indep-approximation可知，存在一个集合$C$，它依赖于有限多个坐标$x_{-N}, \dots, x_N$，且满足$\mu(A \mathbin{\triangle} C) < \varepsilon$。令$n = 2N + 1$。集合$C$和$\sigma^{-n}C$依赖于不相交的坐标块，因此$\mu(C \cap \sigma^{-n}C) = \mu(C)^2$。现在$A = A \cap \sigma^{-n}A$与$C \cap \sigma^{-n}C$相差一个测度小于$2 \varepsilon$的集合，且$\lvert \mu(A)^2 - \mu(C)^2 \rvert < 2 \varepsilon$。所以对每个$\varepsilon > 0$，有$\lvert \mu(A) - \mu(A)^2 \rvert < 4 \varepsilon$，且$\mu(A) = \mu(A)^2$。
:::

::: pitfall pit:mps-product (遍历系统的乘积)
两个遍历系统的乘积不必是遍历的。设$\alpha$为无理数。在$\mathbb{T}^2$上，映射$R_\alpha \times R_\alpha$保持差值$x - y$，因此函数$e^{2 \pi i (x - y)}$是不变的且非常数。第四章研究那些与每个遍历系统相乘后仍为遍历的系统。
:::

这四个系统贯穿全书各个部分。

| 系统 | 测度 | 可逆 | 遍历 |
| --- | --- | --- | --- |
| 以无理数$\alpha$旋转 | $\mathbb{T}$上的$m$ | 是 | 是，@thm:mps-rotation |
| 二倍映射 | $[0, 1)$ 上的 $m$ | 否 | 是，@prop:mps-doubling |
| 伯努利移位，对所有$j$都有$p_j < 1$ | $\mu_p$ | 双边：是；单边：否 | 是，@prop:mps-bernoulli-ergodic |
| 猫映射 | $\mathbb{T}^2$ 上的 $m$ | 是 | 是，第4章有证明 |

::: check chk:mps-ergodic
1. $\{1, \dots, n\}$的映射中，哪些在每点测度为$\frac1n$的测度下是遍历的？
2. 帐篷映射是遍历的吗？将一个不变函数表示为级数 $\sum_{n \ge 0} a_n \cos(\pi n x)$。
3. 一个马尔可夫移位具有矩阵$P = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$和$\pi = (\frac12, \frac12)$。求一个测度为$\frac12$的不变集。
:::
