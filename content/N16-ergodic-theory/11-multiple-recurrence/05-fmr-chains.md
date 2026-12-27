---
title: 因数链
---

从这里到 @sec:fmr-dichotomy，系统 $(X, \mathcal{B}, \mu, T)$ 是标准、可逆且遍历的。每个 σ-代数 $\mathcal{Y} \subseteq \mathcal{B}$ 包含 $\mathcal{B}$ 的所有零测集。如 @sec:edc-factors 中一样，若 $T^{-1}\mathcal{Y} = \mathcal{Y}$ 在模零测集意义下成立，则它是不变的。我们也把这种读法用到 $TC$ 上，其中集合 $C$，且允许相差零测集。如果某个结果所需更少，我们会说明。

::: definition def:fmr-sz (SZ σ-代数)
不变 σ-代数 $\mathcal{Y} \subseteq \mathcal{B}$ 称为 *SZ σ-代数*，如果对每个 $A \in \mathcal{Y}$、每个 $k \ge 1$，在 $\mu(A) > 0$ 时都有 @eq:fmr-positive 成立。
:::

这些字母代表 Szemerédi（塞迈雷迪）。该性质有函数形式：*$\mathcal{Y}$ 是 SZ 的，当且仅当对每个有界的 $\mathcal{Y}$-可测函数 $f \ge 0$，有 $\int f \, d\mu > 0$，且对每个 $k \ge 1$*
$$ \liminf_{N \to \infty} \frac1N \sum_{n=0}^{N-1} \int f \cdot U^n f \cdot U^{2n} f \cdots U^{(k-1)n} f \, d\mu > 0 . $$ {#eq:fmr-sz-functions}
当 $f = 1_A$ 时，这就是 @eq:fmr-positive。反过来，设 $\mathcal{Y}$ 是 SZ 的，并设 $f$ 如上所述。存在某个 $c > 0$，使集合 $A = \{ f > c \}$ 的测度为正。此时 $f \ge c 1_A$，所以 @eq:fmr-sz-functions 中的积分至少为 $c^k \mu(A \cap T^{-n}A \cap \dots \cap T^{-(k-1)n}A)$。

测度为 $0$ 或 $1$ 的集合组成的 σ-代数是 SZ 的，因为此时所有集合 $T^{-jn}A$ 的测度都是 $1$。这是计划的第一步。我们的目标是 $\mathcal{B}$ 是 SZ 的。

::: example ex:fmr-odometer (里程表上的链)
在2进整数$x = \sum_i x_i 2^i$上，以数字$x_i \in \{0, 1\}$（@def:uqe-odometer）为位数，将$T$加上$1$。设$\mathcal{Y}_m$为前$m$位数字所构成的σ-代数，包含零测集。前$m$位数字形成一个周期为$2^m$的循环。因此，对于$A \in \mathcal{Y}_m$及每个$2^m$的倍数$n$，在@eq:fmr-positive中的测度为$\mu(A)$。下界至少为$2^{-m} \mu(A)$，且$\mathcal{Y}_m$是SZ。该上界随$m \to \infty$趋近于$0$。然而，下一个引理表明$\mathcal{B}$是SZ，因为$\mathcal{Y}_m$的并集生成了$\mathcal{B}$。
:::

::: lemma lem:fmr-chain (SZ σ-代数的链)
取一个非空的SZ σ-代数族，使得对其中任意两个成员，其中一个包含另一个。由该族生成的σ-代数$\mathcal{Y}$是不变的且为SZ型。该空间不必是标准空间，且$T$也不必是遍历的。
:::

::: proof
*不变性。* 设$\mathcal{U}$为并集。对于$C \in \mathcal{U}$，集合$T^{-1}C$和$TC$属于$\mathcal{U}$。具有$T^{-1}C \in \mathcal{Y}$和$TC \in \mathcal{Y}$的集合$C$构成一个σ-代数，且包含$\mathcal{U}$，因此也包含$\mathcal{Y}$。故得$T^{-1}\mathcal{Y} = \mathcal{Y}$。

一人足以构成一组。令$A \in \mathcal{Y}$与$\mu(A) > 0$，且令$k \ge 1$。任意两个$\mathcal{U}$的集合都包含于该族的一个成员中，因此$\mathcal{U}$包含它们的交集。由@lem:wmx-pi-dense可知，函数$1_C$与$C \in \mathcal{U}$的线性组合在$L^2(X, \mathcal{Y}, \mu)$中是稠密的。取这样的组合$g$与$\lVert 1_A - g \rVert^2 < \frac{\mu(A)}{8k^2}$。它仅使用有限个集合，因此对某个成员$\mathcal{Y}'$而言是可测的。函数$f = \mathbb{E}[1_A \mid \mathcal{Y}']$是$L^2(X, \mathcal{Y}', \mu)$上距离$1_A$最近的点。所以
$$ \lVert 1_A - f \rVert^2 \le \lVert 1_A - g \rVert^2 < \frac{\mu(A)}{8 k^2} . $$ {#eq:fmr-chain-near}

*一个成员集合。* 设 $B = \{ f > 1 - \frac{1}{2k} \}$。此集合属于 $\mathcal{Y}'$。在 $A \setminus B$ 上有 $\lvert 1_A - f \rvert \ge \frac{1}{2k}$。因此 $\mu(A \setminus B) \le 4k^2 \lVert 1_A - f \rVert^2 \le \frac12 \mu(A)$，且 $\mu(B) \ge \frac12 \mu(A) > 0$。

*返回。* 设$n \ge 0$和$W = B \cap T^{-n}B \cap \dots \cap T^{-(k-1)n}B$是$\mathcal{Y}'$的一个集合。由@prop:edc-equivariance得$\mathbb{E}[1_{T^{-jn}A} \mid \mathcal{Y}'] = f \circ T^{jn}$。在$W$上，对每个$j < k$，这大于$1 - \frac{1}{2k}$。因此$\mu(W \setminus T^{-jn}A) = \int_W (1 - f \circ T^{jn}) \, d\mu \le \frac{1}{2k} \mu(W)$。$k$个集合$W \setminus T^{-jn}A$合起来至多具有$W$的一半测度。因此
$$ \mu\big( A \cap T^{-n}A \cap \dots \cap T^{-(k-1)n}A \big) \ge \tfrac12 \, \mu\big( B \cap T^{-n}B \cap \dots \cap T^{-(k-1)n}B \big) . $$ {#eq:fmr-chain-half}
σ-代数 $\mathcal{Y}'$是SZ，因此右边均值的下限为正。
:::

这个集合可能是不可数的。成员$\mathcal{Y}'$依赖于$A$和$k$，且对所有$A$我们无法得到一个共同的下界。这就是为什么定义只要求一个正的下限。

::: check chk:fmr-chains
1. 假设$A$本身在$\mathcal{Y}'$中。$f$和$B$是什么？@eq:fmr-chain-half说了什么？
2. 在@ex:fmr-odometer中，设$A$为$x$中的$x_0 = 1$。对每个$k \ge 2$，计算@eq:fmr-positive中的极限。
3. 若取$B = \{ f > \frac12 \}$，则$k = 3$的证明在哪一步失败？
:::
