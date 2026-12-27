---
title: 两者之中必有一发生。
---

我们可以从 SZ σ-代数出发，通过弱混合扩张或紧扩张向上走。还需证明这两种方式总有一种可行。

::: theorem thm:fmr-dichotomy (弱混合，或中间的紧扩张)
设$(X, \mathcal{B}, \mu, T)$是标准的、可逆且遍历的，设$\mathcal{Y}$是不变 σ-代数。若$X$不是$\mathcal{Y}$的弱混合扩张，则存在不变 σ-代数$\mathcal{Z} \subseteq \mathcal{B}$，满足$\mathcal{Y} \subseteq \mathcal{Z}$和$\mathcal{Y} \ne \mathcal{Z}$，且它是$\mathcal{Y}$的紧扩张。
:::

::: proof
一个新函数。设 $\lambda = \mu \times_{\mathcal{Y}} \mu$。由于 $T \times T$对 $\lambda$不是遍历的，存在一个集合 $W$满足 $0 < \lambda(W) < 1$，该集合在 $T \times T$下不变。函数 $H = 1_W$是不变的且非常数。由 @lem:edc-kernel-detects可知，存在一个有界 $g$和一个在 $T \times T$下不变的有界 $H'$，使得
$$ F = H' * g = H * g - \mathbb{E}[H * g \mid \mathcal{Y}] \ne 0 . $$
所以$F$有界且$\mathbb{E}[F \mid \mathcal{Y}] = 0$。因此$F$不是$\mathcal{Y}$-可测的：否则$F = \mathbb{E}[F \mid \mathcal{Y}] = 0$。由@lem:edc-kernel-compact的第2部分，对$H'$和$g$，函数$F$在$\mathcal{Y}$上是条件几乎周期的。本部分使用了$T$是遍历的这一事实。

*一个σ-代数。* 设$\mathcal{A}$是$\mathcal{Y}$上所有条件几乎周期函数组成的集合，并设$V$是它在$L^2(\mu)$中的闭包。设
$$ \mathcal{Z} = \{ A \in \mathcal{B} : 1_A \in V \} . $$ {#eq:fmr-new-algebra}
设$u, v \in V$有界。选取$u_i \to u$和$v_j \to v$属于$L^2(\mu)$，使$u_i, v_j \in \mathcal{A}$成立。由@lem:fmr-ap-algebra得$u_i v_j \in \mathcal{A}$。对固定的$j$，函数$v_j$有界，因此$u_i v_j \to u v_j$且$u v_j \in V$。函数$u$有界，故$u v_j \to uv$且$uv \in V$。所以$\mathcal{Z}$包含它其中两个集合的交集。它包含$X$以及补集，因为$1 \in \mathcal{A}$。$\mathcal{Z}$中集合的递增并集是$L^2(\mu)$中的极限，因此属于$\mathcal{Z}$。故$\mathcal{Z}$是σ-代数。它包含$\mathcal{Y}$，因为有界的$\mathcal{Y}$-可测函数属于$\mathcal{A}$。

*它的函数（性质）。* 我们证明每个$f \in \mathcal{A}$都是$\mathcal{Z}$-可测的（至多差一个零测集）。由于$\overline{f} \in \mathcal{A}$，可设$f$为实值的，且$\lvert f \rvert \le c$。关于$f$的多项式属于$\mathcal{A}$。由魏尔斯特拉斯定理（@thm:sw-weierstrass），对$[-c, c]$上每个连续函数$\varphi$，都有$\varphi(f) \in V$。对每个实数$s$，函数$1_{\{f > s\}}$是这类函数$\varphi_i(f)$的极限，其中$0 \le \varphi_i \le 1$。因此它属于$V$，且$\{ f > s \} \in \mathcal{Z}$。

*结论。* 算子$U$及其逆是等距映射，把$\mathcal{A}$映到$\mathcal{A}$，因此也把$V$映到$V$。于是对$A \in \mathcal{Z}$，$T^{-1}A$和$TA$属于$\mathcal{Z}$，且$\mathcal{Z}$保持不变。$\mathcal{Z}$的简单函数属于$V$，所以$L^2(X, \mathcal{Z}, \mu) \subseteq V$。集合$\mathcal{A}$包含在$L^2(X, \mathcal{Z}, \mu)$中，且在$V$中稠密。因此$\mathcal{Z}$是$\mathcal{Y}$的紧扩张。函数$F$对$\mathcal{Z}$可测，但对$\mathcal{Y}$不可测，所以$\mathcal{Z} \ne \mathcal{Y}$。
:::

当$\mathcal{Y}$是平凡 σ-代数时，这说明一个不具有弱混合性的系统，其克罗内克因子不是平凡的（@thm:kpm-kronecker）。

## Furstenberg 的定理

::: theorem thm:fmr-multiple-recurrence (Furstenberg 的多重回归定理)
设$(X, \mathcal{B}, \mu, T)$为一个系统，即带有保持测度的可测映射的概率空间。设$A \in \mathcal{B}$，其中$\mu(A) > 0$且$k \ge 1$。则
$$ \liminf_{N \to \infty} \frac1N \sum_{n=0}^{N-1} \mu\big( A \cap T^{-n}A \cap T^{-2n}A \cap \dots \cap T^{-(k-1)n}A \big) > 0 . $$ {#eq:fmr-furstenberg}
特别地，存在一个$n \ge 1$，使得该测度为正。
:::

::: proof
由@prop:fmr-ergodic-reduction可知，可假设该系统是标准的、可逆的且遍历的。设$\mathfrak{S}$为所有SZ σ-代数（@def:fmr-sz）的集合，按包含关系排序。测度为$0$或$1$的集合的σ-代数属于$\mathfrak{S}$。由@lem:fmr-chain知，$\mathfrak{S}$中的每一个非空链在$\mathfrak{S}$中都有上界。由Zorn引理（@thm:fld-zorn）可知，$\mathfrak{S}$存在一个极大元$\mathcal{Y}$。

假设$X$不是$\mathcal{Y}$的弱混合扩张。由@thm:fmr-dichotomy可知，存在$\mathcal{Y}$的一个紧扩张$\mathcal{Z}$，它严格大于$\mathcal{Y}$。由@thm:fmr-compact-extension知它是SZ的。但$\mathcal{Y}$是极大的，这就产生矛盾。所以$X$是$\mathcal{Y}$的弱混合扩张。由@thm:fmr-weak-mixing-extension知$\mathcal{B}$是SZ的，这正是所要证明的结论。
:::

@fig:fmr-proof中的每一步都有本卷或前一卷中的证明。

::: figure fig:fmr-proof {fig=n16-fmr-proof width=0.95}
@thm:fmr-multiple-recurrence与@thm:fmr-szemeredi的证明。编号的方框是@sec:fmr-extremes中计划的步骤。灰色线条标示了本卷中所使用的章节。
:::

## Szemerédi 定理

::: theorem thm:fmr-szemeredi (Szemerédi 定理)
设$E \subseteq \mathbb{Z}$且$d^*(E) > 0$，并设$k \ge 1$。存在$n \ge 1$，使得所有满足$a, a + n, \dots, a + (k-1)n \in E$的$a$组成的集合有正的上巴拿赫密度。特别地，$E$包含任意长度的等差数列。
:::

::: proof
取该系统以及@thm:fmr-correspondence中的集合$A$。则$\mu(A) = d^*(E) > 0$。由@thm:fmr-multiple-recurrence可知，存在$n \ge 1$，使得$\mu(A \cap T^{-n}A \cap \dots \cap T^{-(k-1)n}A) > 0$。命题中的集合是$E \cap (E - n) \cap \dots \cap (E - (k-1)n)$。由@eq:fmr-correspondence可知，它的上巴拿赫密度至少是这个测度。
:::

这就是**Szemerédi 定理**。当$\overline{d}(E) > 0$时，假设成立。因此 Erdős 和 Turán 的猜想成立。

::: corollary cor:fmr-finite (有限形式)
设 $k \ge 1$ 和 $\delta > 0$。存在一个 $N_0$，使得对所有 $N \ge N_0$，每个 $\{1, \dots, N\}$ 的子集若包含至少 $\delta N$ 个元素，则包含一个 $k$ 项的等差数列。换句话说，
$$ \frac{r_k(N)}{N} \to 0 \qquad (N \to \infty) . $$ {#eq:fmr-finite}
:::

::: proof
对于$k \le 2$，只需$\delta N \ge 2$成立即可。设$k \ge 3$，并设命题对某个$\delta$不成立。于是存在数$N_1 < N_2 < \cdots$和集合$A_i \subseteq \{1, \dots, N_i\}$，它们不含$k$项的等差数列，且$\lvert A_i \rvert \ge \delta N_i$。我们把这些集合一个接一个地放，中间留很长的间隔。设$M_1 = 0$和$M_{i+1} = 2(M_i + N_i) + N_{i+1}$。设$E$为各块$E_i = M_i + A_i \subseteq (M_i, M_i + N_i]$的并集。于是$d^*(E) \ge \delta$。由@thm:fmr-szemeredi可知，$E$包含一个$k$项的等差数列。

设$a < b < c$是它的三个相邻项，并设$c$在块$E_{i+1}$中。假设$b$在更靠前的块中。则$c = 2b - a < 2b \le 2(M_i + N_i) < M_{i+1}$，矛盾。所以$b \in E_{i+1}$且$c - b < N_{i+1}$。假设$a$在更靠前的块中。则$b - a > M_{i+1} - (M_i + N_i) \ge N_{i+1}$。这与$b - a = c - b$矛盾。所以$a$、$b$和$c$在同一块中。若$c \in E_1$，则$a$和$b$也在$E_1$中，因为第一块在最前面。

因此所有项都在同一块$E_i$中，并且$A_i$包含一个$k$项的等差数列。这与假设矛盾。
:::

所以@fig:fmr-opening的$r_3(N)/N$趋于$0$，对每个$k$也是如此。速度有多快？这个证明没有给出答案。它在@thm:fmr-correspondence中取极限，并用到 Zorn 引理。

::: check chk:fmr-dichotomy
1. @thm:fmr-dichotomy的证明在哪里用到了$T$的遍历性？
2. 证明@thm:fmr-multiple-recurrence时，哪些步骤用到了空间是标准空间这一条件？
3. 在证明@cor:fmr-finite时，取$k = 3$，并在各块之间留长为$1$的间隔。举例说明：当每块只有一个元素时，$E$可以包含一个等差数列，尽管没有任何一块包含等差数列。
:::
