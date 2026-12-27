---
title: 平均值会稳定下来吗？
---

设$Tx = 2x \bmod 1$定义在$[0, 1)$上，并设$f$为$[\frac12, 1)$的指示函数。数$x$的第$n + 1$位二进制数字是$f(T^n x)$。因此，前$N$位数字中数字$1$所占的比例，等于$f$在轨道前$N$个点上的平均值。

::: definition def:bkh-averages (轨道上的和与平均值)
设$f : X \to \mathbb{C}$是系统上的可测函数。对于$N \ge 1$定义
$$ S_N f(x) = \sum_{n=0}^{N-1} f(T^n x) , \qquad A_N f(x) = \frac1N S_N f(x) , $$ {#eq:bkh-average}
且$S_0 f = 0$。数$A_N f(x)$是$f$沿$x$的轨道前$N$个点的时间平均值。
:::

前$M + N$个点中有$M$个点，然后再加上$N$个，所以
$$ S_{M+N} f = S_M f + (S_N f) \circ T^M . $$ {#eq:bkh-cocycle}

@fig:bkh-opening中第四个数的第$n$位数字，若对某个$j \ge 0$有$4^j \le n < 2 \cdot 4^j$，则为$1$；否则为$0$。表中列出了四个数的份额$A_N f(x)$。

| 数字 | $N = 10$ | $N = 100$ | $N = 1000$ | $N = 10^4$ |
| --- | --- | --- | --- | --- |
| $\frac13$ | $0.5$ | $0.5$ | $0.5$ | $0.5$ |
| $\frac17$ | $0.3$ | $0.33$ | $0.333$ | $0.3333$ |
| $\sqrt2 - 1$ | $0.4$ | $0.53$ | $0.493$ | $0.5031$ |
| 块表示的数 | $0.5$ | $0.58$ | $0.341$ | $0.5461$ |

表格无法判断第三行是否有极限，因为极限与前$10^4$位数字无关。对于最后一行，我们可以手动判断。

::: example ex:bkh-blocks (一个没有极限的数)
第四个数前$4^{j+1} - 1$位数字中有$1 + 4 + \dots + 4^j = \frac{4^{j+1} - 1}{3}$个1，所以占比为$\frac13$。前$2 \cdot 4^j - 1$位数字中的1仍是这些，占比为$\frac{4^{j+1} - 1}{3 (2 \cdot 4^j - 1)}$。该占比趋于$\frac23$。因此，$f$的平均值在该点没有极限。
:::

若只在第$10, 10^2, 10^3, \dots$位改变数字，这些数的极限仍然不存在。因此，这样的数有不可数多个。不存在在每一点都成立的定理，即使对倍增映射也是如此。我们改为要求极限几乎处处存在，或者要求在$L^2$中收敛。

极限可以是什么？假设$f$有界，且对几乎每一个$x$有$A_N f(x) \to f^*(x)$。由@eq:bkh-average，
$$ A_N f(Tx) - A_N f(x) = \frac{f(T^N x) - f(x)}{N} \to 0 , $$
所以$f^*(Tx) = f^*(x)$：极限是不变的。设$A$是满足$T^{-1}A = A$的集合。则$1_A \cdot (f \circ T^n) = (1_A f) \circ T^n$，且由@prop:mps-integral，每个$A_N f$在$A$上的积分与$f$相同。由控制收敛定理，$\int_A f^* \, d\mu = \int_A f \, d\mu$。这两个性质只留下一个候选。

::: definition def:bkh-invariant-algebra (不变集)
系统的**不变σ-代数**是$\mathcal{I} = \{ A \in \mathcal{B} : T^{-1}A = A \}$。
:::

这个族对$X$、取补集和可数并封闭，因此是一个σ-代数。极限的候选是概率空间$(X, \mathcal{B}, \mu)$上的条件期望$\mathbb{E}[f \mid \mathcal{I}]$。许多函数只在几乎处处意义下满足$f \circ T = f$。下一个引理说明这没有影响。

::: lemma lem:bkh-invariant (不变性与零测集)
1. 可测函数$g : X \to \mathbb{C}$在每一点都满足$g \circ T = g$，当且仅当它是$\mathcal{I}$-可测的。
2. 若$g \circ T = g$几乎处处成立，则存在$\mathcal{I}$-可测的$g^*$，使得$g = g^*$几乎处处成立。
3. 若$f$可积，则$\mathbb{E}[f \circ T \mid \mathcal{I}] = \mathbb{E}[f \mid \mathcal{I}]$几乎处处成立。
4. 该系统是遍历的，当且仅当对每个可积函数$f$，$\mathbb{E}[f \mid \mathcal{I}] = \int f \, d\mu$几乎处处成立。
:::

::: proof
1. 若$g \circ T = g$，则对每个博雷尔集$E$有$T^{-1}\{ g \in E \} = \{ g \in E \}$。反之，设$g$是$\mathcal{I}$-可测的，且$x \in X$。集合$A = \{ y : g(y) = g(x) \}$属于$\mathcal{I}$且包含$x$。因此$x \in T^{-1}A$，且$g(Tx) = g(x)$。
2. 分别取实部和虚部，使$g$为实值。在有定义且有限处令$g^*(x) = \limsup_n g(T^n x)$，其余处令$g^*(x) = 0$。则每一点都有$g^* \circ T = g^*$。对所有$n \ge 0$都有$g \circ T^{n+1} = g \circ T^n$的集合，其测度为$1$，因为$T$保持$\mu$。在这个集合上$g^* = g$。
3. 两边都是$\mathcal{I}$-可测的。对于$A \in \mathcal{I}$，我们有$\int_A f \circ T \, d\mu = \int (1_A f) \circ T \, d\mu = \int_A f \, d\mu$。
4. 在遍历系统中，$\mathbb{E}[f \mid \mathcal{I}]$是不变的，因此由@thm:mps-ergodic-forms知它几乎处处为常数，其积分为$\int f \, d\mu$。反之，若$A \in \mathcal{I}$，则$1_A = \mathbb{E}[1_A \mid \mathcal{I}] = \mu(A)$几乎处处成立。所以$\mu(A)$等于$0$或$1$。
:::

二倍映射是遍历的（@prop:mps-doubling）。因此，数字$1$的占比候选值是常数$\int f \, dm = \frac12$，而数字$\frac17$和@ex:bkh-blocks是例外。本章分三步证明这一点。@sec:bkh-mean证明在$L^2$中收敛。@sec:bkh-maximal对最大平均值进行估计，@sec:bkh-pointwise由此在几乎每一个点上得到极限。

::: check chk:bkh-opening
1. 数字$\frac15$中数字$1$的占比极限是多少？
2. 求恒等映射的$\mathcal{I}$，以及$\mathbb{E}[f \mid \mathcal{I}]$。
3. 设$T$是$[0, 1]$上的映射$x \mapsto 1 - x$，并配上测度$m$。求$\mathbb{E}[f \mid \mathcal{I}]$在$f(x) = x^2$处的值。
:::
