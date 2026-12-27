---
title: 弱混合
---

在均值的极限与所有项的极限之间，有一种中间情形：除去一个很稀疏的时刻集合。集合 $J \subseteq \{0, 1, 2, \dots\}$ 的密度为 $0$，如果 $\frac1N \lvert J \cap [0, N) \rvert \to 0$。平方数的密度为 $0$，因为小于 $N$ 的平方数至多有 $\sqrt N + 1$ 个。两个密度为 $0$ 的集合之并的密度为 $0$。

::: definition def:wmx-density (密度收敛)
一个复数序列$(a_n)$在**密度收敛**意义下具有极限$a$，如果存在一个密度为$0$的集合$J$，使得当$n \to \infty$趋于$n \notin J$时，有$a_n \to a$。
:::

::: lemma lem:wmx-density-one (均值与密度)
设 $(a_n)$ 是一个复数序列。

1. 若 $\frac1N \sum_{n<N} \lvert a_n \rvert \to 0$，则 $a_n \to 0$ 在密度意义下成立。
2. 若 $(a_n)$ 有界，且 $a_n \to 0$ 在密度意义下成立，则 $\frac1N \sum_{n<N} \lvert a_n \rvert \to 0$。
3. 若$(a_n)$有界，则两者等价于$\frac1N \sum_{n<N} \lvert a_n \rvert^2 \to 0$。
:::

::: proof
1. 对 $m \ge 1$，令 $D_m = \{ n : \lvert a_n \rvert \ge \frac1m \}$。则 $\frac1N \lvert D_m \cap [0, N) \rvert \le m \cdot \frac1N \sum_{n<N} \lvert a_n \rvert$，所以 $D_m$ 的密度为 $0$。又 $D_1 \subseteq D_2 \subseteq \cdots$。选整数 $0 < N_1 < N_2 < \cdots$，使对所有的 $N \ge N_m$ 都有 $\lvert D_m \cap [0, N) \rvert \le N/m$。令 $J$ 为各集合 $D_m \cap [N_m, N_{m+1})$ 之并。若 $N_m \le N < N_{m+1}$，则 $J \cap [0, N) \subseteq D_m$，所以 $N$ 以下 $J$ 至多有 $N/m$ 个元素。因此 $J$ 的密度为 $0$。若 $n \notin J$ 且 $n \ge N_m$，则 $n$ 属于某个 $[N_j, N_{j+1})$，其中 $j \ge m$，且不在 $D_j$ 中，所以 $\lvert a_n \rvert < \frac1j \le \frac1m$。
2. 设 $\lvert a_n \rvert \le C$，并令 $J$ 为密度 $0$ 的集合。含 $n \in J$ 的项对均值的贡献至多为 $\frac{C}{N} \lvert J \cap [0, N) \rvert$。其余各项趋于 $0$，它们的均值也是如此。
3. $a_n \to 0$ 按密度成立，当且仅当 $\lvert a_n \rvert^2 \to 0$ 按密度成立。把 1 和 2 用于这两个序列。
:::

@fig:wmx-density 中的序列只在密度意义下收敛到 $0$。第 2 部分需要一个界。若在平方数处 $a_n = n$，在别处 $a_n = 0$，则在 $n < N$ 上的均值约为 $\frac13 \sqrt N$。

::: figure fig:wmx-density {fig=n16-wmx-density width=0.9}
在平方数处 $a_n = 1$、在别处 $a_n = 0$ 的序列（$n < 100$）。图中的线表示它的均值 $\frac1N \sum_{n<N} a_n$。
:::

::: definition def:wmx-weak (弱混合系统)
一个系统是**弱混合系统**，如果对所有$A, B \in \mathcal{B}$
$$ \frac1N \sum_{n=0}^{N-1} \lvert \mu(A \cap T^{-n}B) - \mu(A)\mu(B) \rvert \to 0 . $$ {#eq:wmx-weak}
我们还说 $T$ 是弱混合的。
:::

混合系统是弱混合的，因为趋于 $0$ 的序列，其均值也趋于 $0$。由 @prop:wmx-cesaro 的第 4 种形式，弱混合系统是遍历的。

::: theorem thm:wmx-forms (弱混合的五种形式)
对每个系统，无论可逆与否，也无论标准与否，下列条件等价。

1. $T$是弱混合的。
2. 对所有 $A, B \in \mathcal{B}$，都有 $\mu(A \cap T^{-n}B) \to \mu(A)\mu(B)$ 按密度成立。
3. $T \times T$ 对 $\mu \times \mu$ 是弱混合的。
4. $T \times S$ 对每个遍历系统 $(Y, \mathcal{C}, \nu, S)$ 都是遍历的。
5. $T \times T$对$\mu \times \mu$是遍历的。
:::

::: proof
*从 1 到 2。*这是 @lem:wmx-density-one 的第 1 部分。

*从 2 到 3。*集合 $(A \times B) \cap (T \times T)^{-n}(C \times D)$ 的测度为 $\mu(A \cap T^{-n}C) \, \mu(B \cap T^{-n}D)$。两个因子都在一个密度为 $0$ 的集合之外收敛。在这两个集合之并以外，乘积趋于 $\mu(A)\mu(C)\mu(B)\mu(D)$。设 $V = U_{T \times T}$。由引理的第 2 部分，取 $F = 1_{C \times D}$ 和 $G = 1_{A \times B}$ 时，$\lvert \langle V^n F, G \rangle - \int F \int \overline{G} \rvert$ 的均值趋于 $0$，其中积分关于 $\mu \times \mu$。这可推广到线性组合。矩形张成稠密子空间（@lem:wmx-pi-dense），并且如同 @prop:wmx-cesaro 的证明，极限对所有 $F, G \in L^2(\mu \times \mu)$ 成立。

*从 3 到 4。*对集合 $A \times X$ 和 $C \times X$，形式 3 给出 @eq:wmx-weak，所以 $T$ 是弱混合的。对 $A, C \in \mathcal{B}$ 和 $B, D \in \mathcal{C}$，设 $a_n = \mu(A \cap T^{-n}C)$ 和 $a = \mu(A)\mu(C)$，并设 $c_n = \nu(B \cap S^{-n}D)$ 和 $c = \nu(B)\nu(D)$。则 $\frac1N \sum_{n<N} a_n c_n - ac$ 是 $\frac1N \sum_{n<N} (a_n - a) c_n$ 与 $a \big( \frac1N \sum_{n<N} c_n - c \big)$ 之和。第一项趋于 $0$，因为 $0 \le c_n \le 1$ 且 $T$ 是弱混合的。第二项趋于 $0$，因为 $S$ 是遍历的。由 @lem:wmx-pi-dense 和 @prop:wmx-cesaro 的形式 3，映射 $T \times S$ 是遍历的。

从4到5。具有一个点的系统是遍历的，因此4首先指出$T$是遍历的。现在考虑$S = T$。

从5到1。设$a_n = \mu(A \cap T^{-n}B)$和$a = \mu(A)\mu(B)$。对$T \times T$和集合$A \times X, B \times X$应用@prop:wmx-cesaro的第4项，得到$\frac1N \sum_{n<N} a_n \to a$。对集合$A \times A, B \times B$，得到$\frac1N \sum_{n<N} a_n^2 \to a^2$。展开平方：$(a_n - a)^2$的均值趋于$a^2 - 2a \cdot a + a^2 = 0$。由@lem:wmx-density-one的第3部分，$\lvert a_n - a \rvert$的均值趋于$0$。
:::

如果$F$和$G$仅依赖于第一个点，那么从2到3的步骤说明在弱混合系统中
$$ \frac1N \sum_{n=0}^{N-1} \Big\lvert \langle U^n f, g \rangle - \int f \, d\mu \int \overline{g} \, d\mu \Big\rvert \to 0 \qquad \text{for all } f, g \in L^2(\mu) . $$ {#eq:wmx-weak-functions}

这一步对两个不同的弱混合系统同样成立，因此它们的乘积是弱混合的。

::: example ex:wmx-rotation-square (旋转与自身的乘积)
设$\alpha$为无理数。映射$R_\alpha \times R_\alpha$保持差$x - y$不变，因此每条轨道都留在环面上斜率为$1$的直线上（@fig:wmx-product）。集合$\{ (x, y) : x - y \in [0, \frac12) \}$是不变的，测度为$\frac12$。因此$R_\alpha$是遍历的，但不是弱混合的，正如@pit:mps-product用一个函数所表明的那样。
:::

::: figure fig:wmx-product {fig=n16-wmx-product width=0.95}
环面上一条轨道的前 $120$ 个点。左图：在 $R_\alpha \times R_\alpha$ 作用下，取 $\alpha = \sqrt2 - 1$，这些点都留在直线 $x - y = 0.3$ 上。右图：在 $R_\alpha \times R_\beta$ 作用下，取 $\beta = \sqrt3 - 1$，这些点分散到整个环面。
:::

::: example ex:wmx-swap (两个交替的状态)
设$P$的行是$(0, 1)$和$(1, 0)$，因此$\pi = (\frac12, \frac12)$成立。测度集中在两个序列$0101\dots$和$1010\dots$上，且平移交换这两个序列。$P$是不可约的，因此系统是遍历的。但$\mu([0] \cap \sigma^{-n}[0])$在偶数$n$时为$\frac12$，在奇数$n$时为$0$。到$\frac14$的距离始终为$\frac14$，因此系统不是弱混合的。几乎处处有$f(x) = (-1)^{x_0}$满足$f \circ \sigma = -f$。
:::

::: proposition prop:wmx-markov-weak (弱混合马尔可夫移位)
马尔可夫移位是弱混合的，当且仅当它是混合的。
:::

::: proof
设它是弱混合的，设$S$为满足$\pi_i > 0$的状态组成的集合。对$i, j \in S$，有$\pi_i (P^n)_{ij} = \mu([i] \cap \sigma^{-n}[j]) \to \pi_i \pi_j > 0$，其中极限是在密度意义下的。因此对所有$n$，除去一个密度为$0$的集合外，有$(P^n)_{ij} > 0$。这样的对只有有限个，因此存在一个$n$对所有对都成立，于是$P_S$是本原的。@thm:wmx-mixing-examples给出混合性。
:::

在@fig:wmx-implications中，三个系统中的第一个来自@sec:wmx-chacon。

::: figure fig:wmx-implications {fig=n16-wmx-implications width=0.95}
系统的性质，从强到弱。每个箭头下方是一个具有右侧性质而没有左侧性质的系统。
:::

::: check chk:wmx-weak
1. 数列$2^j$（$j \ge 0$）组成的集合的密度是否为$0$？首位小数位是$1$的$n$组成的集合呢？
2. 设$a_n \to a$和$b_n \to b$在密度意义下成立。$a_n + b_n \to a + b$在密度意义下是否成立？
3. 设$T \times S$是遍历的。$T$和$S$是遍历的吗？
:::
