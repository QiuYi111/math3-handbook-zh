---
title: 混合
---

::: definition def:wmx-mixing (混合系统)
若对所有$A, B \in \mathcal{B}$都有（下式）成立，则称该系统为**混合系统**。
$$ \mu(A \cap T^{-n}B) \to \mu(A)\mu(B) \qquad \text{as } n \to \infty . $$ {#eq:wmx-mixing}
我们还说 $T$ 是混合的，或强混合的。
:::

由@prop:wmx-cesaro的形式4可知，混合系统是遍历的。如果$\mu(A) > 0$，那么@eq:wmx-mixing说明$\mu(T^{-n}B \cap A) / \mu(A) \to \mu(B)$：从$A$出发的点云，经过长时间后，无论$A$是什么，在$B$中所占的比例都是$\mu(B)$。

混合也具有拓扑形式。设$X$为紧致度量空间，设$T$连续且混合，且每个非空开集都有正测度。对于非空开集$V, W$，有$\mu(V \cap T^{-n}W) \to \mu(V)\mu(W) > 0$。因此，$V$与$T^{-n}W$对所有足够大的$n$相交，且$T$是拓扑混合的。

## 检验哪些集合

::: proposition prop:wmx-dense-family (在稠密族上检验混合)
对每个系统，以下条件等价。

1. 系统是混合的。
2. 对于所有 $f, g \in L^2$，我们有 $\langle U^n f, g \rangle \to \int f \, d\mu \int \overline{g} \, d\mu$。
3. 极限2对某个族中的所有$f, g$成立，且该族的线性张成在$L^2$中稠密。
:::

证明是@exr:wmx-dense-family。这就是@prop:wmx-cesaro中从3到2的步骤，但不取平均。因此只需检验柱集、矩形或波。下一个检验每次只用一个集合。

::: proposition prop:wmx-renyi (勒尼伊)
设 $A \in \mathcal{B}$ 和 $\mu(A \cap T^{-n}A) \to \mu(A)^2$。则对每个 $C \in \mathcal{B}$，有 $\mu(C \cap T^{-n}A) \to \mu(C)\mu(A)$。因此，若对每个 $A \in \mathcal{B}$都有 $\mu(A \cap T^{-n}A) \to \mu(A)^2$，则该系统是混合的。此映射不必可逆。
:::

::: proof
设 $f = 1_A - \mu(A)$。则 $\int f \, d\mu = 0$ 且 $\langle U^n f, f \rangle = \mu(A \cap T^{-n}A) - \mu(A)^2 \to 0$。设 $G$ 为所有满足 $\langle U^n f, g \rangle \to 0$ 的 $g \in L^2$ 的集合。它是一个线性空间。它封闭，因为对所有 $n$ 都有 $\lvert \langle U^n f, g \rangle - \langle U^n f, g' \rangle \rvert \le \lVert f \rVert \lVert g - g' \rVert$。

常数项在$G$中，因为$\int U^n f \, d\mu = 0$。每一个$U^j f$都在$G$中：算子$U$保持内积，所以$\langle U^n f, U^j f \rangle = \langle U^{n-j} f, f \rangle \to 0$对$n \ge j$成立。设$H$为常数项以及所有满足$j \ge 0$的$U^j f$的闭包。则$H \subseteq G$。若$g$与$H$正交，则$\langle U^n f, g \rangle = 0$对所有$n$成立，因此$g \in G$。由@thm:hilb-decomposition可知，每个向量都是来自$H$和来自$H^\perp$的一个向量之和，所以$G = L^2$。对于$g = 1_C$，这就是所要证明的结论。
:::

## 平移映射与环面映射

::: theorem thm:wmx-mixing-examples (例子中的混合)
1. $P$ 和 $\pi$ 的马尔可夫移位（单侧或双侧）是混合的，当且仅当 @thm:wmx-markov 的矩阵 $P_S$ 是本原的。所以每个伯努利移位都是混合的。
2. 环面映射 $Tx = Mx$（其中 $\det M \ne 0$）是混合的，当且仅当它是遍历的。
3. $\mathbb{T}^d$ 的任何平移都不是混合的。
:::

::: proof
1. 如前，可设 $P_S = P$。设 $P^m$ 的所有元素都为正。其转置矩阵的列和均为 $1$，所以由 @thm:perron-positive，当 $q \to \infty$ 时，$P^{mq}$ 的各行趋于 $\pi$。于是对 $r = 0, \dots, m - 1$，$P^{mq+r} = P^r P^{mq}$ 的各行趋于 $\pi$，因为 $P^r$ 的行和均为 $1$。所以 $(P^n)_{ij} \to \pi_j$，由 @eq:wmx-markov-correlation 得 $\mu([u] \cap \sigma^{-n}[v]) \to \mu[u] \mu[v]$。在双侧移位中，集合 $\sigma^s[u]$ 和 $\sigma^t[v]$ 有相同的极限。@lem:wmx-pi-dense 和 @prop:wmx-dense-family 完成这一半。反之，设该移位是混合的。则对有限多个配对，都有 $\pi_i (P^n)_{ij} = \mu([i] \cap \sigma^{-n}[j]) \to \pi_i \pi_j > 0$，所以当 $n$ 充分大时，$P^n$ 的所有元素都为正。在伯努利移位中，$P_S$ 的所有元素都为正。
2. 设 $T$ 是遍历的且满足 $B = M^{\mathsf T}$。由 @thm:wmx-toral 的证明可知，对于 $k \ne 0$，所有的 $k, Bk, B^2k, \dots$ 都是不同的。因此，$\langle U^n e_k, e_l \rangle = \langle e_{B^n k}, e_l \rangle$ 在至多一个 $n$ 处等于 $1$，而在其余所有情况下等于 $0$，并趋于 $0 = \int e_k \, dm \int \overline{e_l} \, dm$。对于 $k = 0$，两边相等。现在使用 @prop:wmx-dense-family。
3. 对 $k \ne 0$，数 $\langle U^n e_k, e_k \rangle = e^{2 \pi i n \, k \cdot \alpha}$ 的模对每个 $n$ 都为 $1$，但 $\int e_k \, dm = 0$。
:::

::: example ex:wmx-markov (马尔可夫移位的误差)
取 @ex:mps-markov 中行为 $(0.9, 0.1)$ 和 $(0.5, 0.5)$ 的矩阵，令 $\pi = (\frac56, \frac16)$。其特征值为 $1$ 和 $0.4$。两行都等于 $\pi$ 的矩阵 $\Pi$ 满足 $P\Pi = \Pi P = \Pi^2 = \Pi$，且 $P - \Pi = 0.4 \, (1 - \Pi)$。所以 $P^n = \Pi + 0.4^n (1 - \Pi)$，且
$$ \mu([0] \cap \sigma^{-n}[0]) = \pi_0 (P^n)_{00} = \tfrac56 \left( \tfrac56 + \tfrac16 \, 0.4^n \right) = \tfrac{25}{36} + \tfrac{5}{36} \, 0.4^n . $$ {#eq:wmx-markov-error}
误差是常数乘以$0.4^n$，在对数尺度上表现为斜率为$\log 0.4$的直线（@fig:wmx-markov-error）。经过$25$步后，其值约为$1.6 \cdot 10^{-11}$。
:::

::: figure fig:wmx-markov-error {fig=n16-wmx-markov-error width=0.8}
@ex:wmx-markov 的误差 $\mu([0] \cap \sigma^{-n}[0]) - \mu[0]^2$ 的对数图。这些点来自浮点计算中 $P$ 的幂。当误差达到接近 $10^{-15}$ 的舍入误差时，这些点就偏离直线。
:::

::: example ex:wmx-brownian (布朗运动的增量)
设 $C$ 是连续路径 $w : [0, \infty) \to \mathbb{R}$ 的空间，赋予 Wiener 测度 $\mathbb{W}$（@def:brown-wiener-measure），并设 $(Tw)(t) = w(t + 1) - w(1)$。由 @thm:brown-invariance，路径 $Tw$ 仍是一个布朗运动，且在 $[0, 1]$ 上与 $w$ 独立。所以 $T$ 保持 $\mathbb{W}$。路径的各段 $\xi_n(s) = w(n + s) - w(n)$（其中 $0 \le s \le 1$，$n \ge 0$）相互独立且同分布，且 $T$ 将 $(\xi_0, \xi_1, \dots)$ 映射到 $(\xi_1, \xi_2, \dots)$。这是一个以路径为符号的伯努利移位。

它是混合的。设 $A$ 和 $B$ 只依赖于路径在 $[0, N]$ 上的取值。对 $n \ge N$，集合 $T^{-n}B$ 只依赖于时刻 $n$ 之后的增量，所以它与 $A$ 独立。对所有的 $N$，这类集合构成一个 π 系，它生成 $C$ 的 σ 代数。
:::

::: check chk:wmx-mixing
1. 设 $\mu(A) = 0$ 或 $\mu(A) = 1$。对这个 $A$ 和每个 $B$，验证 @eq:wmx-mixing。
2. 一个系统的恒等映射可能是混合的吗？
3. 求 @ex:wmx-markov 的马尔可夫移位的 $\mu([0] \cap \sigma^{-n}[1])$ 及其极限。
:::
