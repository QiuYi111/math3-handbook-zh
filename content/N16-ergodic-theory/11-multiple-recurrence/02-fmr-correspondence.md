---
title: 从集合到系统
---

整数集$E$可以看成一串零和一。移位推动这串数，长区间中 1 的占比就是沿轨道的平均。取极限，平均就变成测度。

::: theorem thm:fmr-correspondence (Furstenberg 对应原理)
设$E \subseteq \mathbb{Z}$。存在一个标准可逆系统$(X, \mathcal{B}, \mu, T)$和集合$A \in \mathcal{B}$，满足$\mu(A) = d^*(E)$，使得对所有$k \ge 1$和所有$n_1, \dots, n_k \in \mathbb{Z}$
$$ d^*\big( E \cap (E - n_1) \cap \dots \cap (E - n_k) \big) \ge \mu\big( A \cap T^{-n_1}A \cap \dots \cap T^{-n_k}A \big) . $$ {#eq:fmr-correspondence}
:::

这就是 **Furstenberg 对应原理**。左边的集合包含$a$，当且仅当这些数$a, a + n_1, \dots, a + n_k$都在$E$中。因此，若在某个系统中$A$有许多同时回归，则$E$中有许多构型。

::: proof
*要点。* 设$X = \{0, 1\}^{\mathbb{Z}}$。这是一个紧致度量空间，移位$(Tx)_n = x_{n+1}$是同胚。设$A = \{ x : x_0 = 1 \}$。集合$A$既开又闭。设$\omega \in X$是序列，其中对$m \in E$，$\omega_m = 1$；对$m \notin E$，$\omega_m = 0$。对所有整数$m$和$n$
$$ T^m \omega \in T^{-n}A \iff \omega_{m + n} = 1 \iff m + n \in E \iff m \in E - n . $$ {#eq:fmr-dictionary}

*测度。* 由@eq:fmr-banach-density，存在区间$I_i = [M_i, M_i + N_i)$，满足$N_i \to \infty$和$\frac{1}{N_i} \lvert E \cap I_i \rvert \to d^*(E)$。令
$$ \mu_i = \frac{1}{N_i} \sum_{m \in I_i} \delta_{T^m \omega} . $$
每一个$\mu_i$都是定义在$X$上的概率测度。空间$C(X)$是可分的（@cor:sw-separable）。因此，函数列$f \mapsto \int f \, d\mu_i$在每个$f \in C(X)$处有一个收敛的子列，依据@prop:wtop-sequential。我们沿用子列的记号$\mu_i$。极限是一个正泛函，在函数$1$上取值为$1$。由@thm:rmk-riesz可知，它对应于$X$上的一个博雷尔概率测度$\mu$，且是$f \mapsto \int f \, d\mu$的。

*不变性。* 对$f \in C(X)$，$f(T^{m+1}\omega)$与$f(T^m \omega)$在$m \in I_i$上的和只差两项。因此$\int f \circ T \, d\mu_i - \int f \, d\mu_i$的绝对值至多为$\frac{2}{N_i} \max \lvert f \rvert$。于是对每个$f \in C(X)$，$\int f \circ T \, d\mu = \int f \, d\mu$成立；由@thm:rmk-riesz中的唯一性，$T$保持$\mu$。所以$(X, \mathcal{B}, \mu, T)$是一个标准可逆系统。

*集合。*$W = A \cap T^{-n_1}A \cap \dots \cap T^{-n_k}A$的示性函数是连续的，因为$A$既开又闭。由@eq:fmr-dictionary，
$$ \mu_i(W) = \frac{1}{N_i} \Big\lvert I_i \cap E \cap (E - n_1) \cap \dots \cap (E - n_k) \Big\rvert . $$
左边趋于$\mu(W)$。右边至多为$\frac{s_{N_i}}{N_i}$，其中$s_N$是$E \cap (E - n_1) \cap \dots \cap (E - n_k)$在长度为$N$的区间中元素个数的最大值。这个商趋于上巴拿赫密度。因此@eq:fmr-correspondence成立。去掉集合$E - n_j$后，同一公式给出$\mu(A) = \lim \frac{1}{N_i} \lvert I_i \cap E \rvert = d^*(E)$。
:::

在@fig:fmr-correspondence中，区间有$24$个位置。该定理所取的区间越来越长。

::: figure fig:fmr-correspondence {fig=n16-fmr-correspondence width=0.95}
集合$E$视为移位空间中的一个点。区间$I$中的每个起点$m$，若满足$m \in E$和$m + 2 \in E$，就对应集合$A \cap T^{-2}A$中的一个点$T^m \omega$。这些起点所占的比例，就是平均测度下$A \cap T^{-2}A$的测度。
:::

::: example ex:fmr-odd-even (奇数与随机集合)
对奇数情形，系统有两个测度为$\frac12$的点，$T$交换它们，$A$是其中之一。数$\mu(A \cap T^{-n}A)$在$n$为偶数时是$\frac12$，在$n$为奇数时是$0$。现在把每个整数以概率$\frac12$独立放入$E$。几乎必然地，$E$包含各种长度的块，因此$d^*(E) = 1$，并且$\mu$可以是集中在一全1序列上的点质量。区间$[1, N]$给出伯努利移位，其中$\mu(A) = \frac12$。
:::

## 我们必须证明的内容

设 $k \ge 1$，且设 $A$ 是系统中的一个正测度集合。我们说 $A$ 沿长度为 $k$ 的进展式返回，如果
$$ \liminf_{N \to \infty} \frac1N \sum_{n=0}^{N-1} \mu\big( A \cap T^{-n}A \cap T^{-2n}A \cap \dots \cap T^{-(k-1)n}A \big) > 0 . $$ {#eq:fmr-positive}
福斯特伯格定理指出，对每个系统、每个满足$\mu(A) > 0$的集合$A$和每个$k$，这一结论都成立（@thm:fmr-multiple-recurrence）。

我们来说明这就够了。设$d^*(E) > 0$，取系统以及满足@thm:fmr-correspondence的集合$A$。若@eq:fmr-positive成立，则该级数有无穷多个正项，因此存在一项满足$n \ge 1$。由@eq:fmr-correspondence取$n_j = jn$，可知所有满足$a$且$a, a + n, \dots, a + (k-1)n \in E$的$E$组成的集合具有正的上巴拿赫密度。特别地，它非空，并且它包含一个长度为$k$的等差数列。

对$k = 1$，@eq:fmr-positive中的均值是$\mu(A)$。对$k = 2$，均值遍历定理给出极限$\int \lvert P 1_A \rvert^2 \, d\mu \ge \mu(A)^2$，其中$P$是到不变函数上的投影。从$k = 3$起，仅就$T$的一次幂而言，任何定理都不够用。

为什么我们要求平均值为正，而不只是要求有一个好的$n$？这是因为证明是用小块逐步构建系统，而每一步都需要该小块有许多好的时刻。

::: check chk:fmr-correspondence
1. 设$E$为$5$的倍数组成的集合。描述该系统和$A$，并针对$k = 1$与$n_1 = 1$、$n_1 = 5$分别计算@eq:fmr-correspondence的两边。
2. 证明中在哪里用到了$A$既开又闭这一条件？
3. 设$E$由正偶数以及满足$m \equiv 0$或$1 \pmod 5$的负整数$m$组成。针对$n_1 = 1$，在证明所用的系统中计算$d^*(E)$以及@eq:fmr-correspondence的两边。
:::
