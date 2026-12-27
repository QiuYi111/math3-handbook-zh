---
title: 点态遍历定理
---

我们有一个在$L^2$中的极限，一个点处的极限候选值，以及最大平均值的上界。下一个定理将它们结合起来。后续大部分章节都会使用它。

::: theorem thm:bkh-birkhoff (点态遍历定理)
设$(X, \mathcal{B}, \mu, T)$是一个系统，且$f \in L^1(\mu)$。则
$$ A_N f(x) \to \mathbb{E}[f \mid \mathcal{I}](x) \quad \text{for almost every } x , \qquad \text{and} \qquad \lVert A_N f - \mathbb{E}[f \mid \mathcal{I}] \rVert_1 \to 0 . $$ {#eq:bkh-birkhoff}
:::

这是**点态遍历定理**（Birkhoff）。该映射不必可逆，空间不必是标准空间，系统也不必是遍历系统。

::: proof
我们可以取$f$为实数。设$g$是$\mathbb{E}[f \mid \mathcal{I}]$的一个版本，它在每一点处都是$\mathcal{I}$-可测且有限的。由@lem:bkh-invariant知，$g \circ T = g$处处成立，因此$A_N g = g$成立。我们把$f$替换为$f - g$，并需证明：对这个新的$f$，在$\mathbb{E}[f \mid \mathcal{I}] = 0$下，有$A_N f \to 0$。

*几乎每一个点。* 设$\varepsilon > 0$和$F = \{ x : \limsup_N A_N f(x) > \varepsilon \}$。由
$$ A_N f(Tx) = \frac{N + 1}{N} A_{N+1} f(x) - \frac{f(x)}{N} $$
可知，上极限在$Tx$处和在$x$处相同。所以$T^{-1}F = F$，即$F \in \mathcal{I}$。

将@thm:bkh-maximal应用于$f' = (f - \varepsilon) 1_F$。由于$F$是不变集，$A_N f' = 1_F \cdot (A_N f - \varepsilon)$成立。此式在$F$之外为$0$，并且在$F$的每一点处，对某个$N$都是正的。因此，定理中的集合$E$就是$F$，且
$$ 0 \le \int_F (f - \varepsilon) \, d\mu = \int_F \mathbb{E}[f \mid \mathcal{I}] \, d\mu - \varepsilon \mu(F) = - \varepsilon \mu(F) . $$
因此$\mu(F) = 0$。取$\varepsilon = 1, \frac12, \frac13, \dots$，得$\limsup_N A_N f \le 0$几乎处处成立。对$-f$同样处理，得$\liminf_N A_N f \ge 0$几乎处处成立。

*在$L^1$中收敛。* 回到第一个$f$。对$K > 0$，令$f_K = f$，其中$\lvert f \rvert \le K$，其余处$f_K = 0$。映射$T$保持积分，因此$\lVert A_N(f - f_K) \rVert_1 \le \lVert f - f_K \rVert_1$。条件期望是$L^1$上的压缩映射（@prop:cexp-contraction）。因此
$$ \lVert A_N f - \mathbb{E}[f \mid \mathcal{I}] \rVert_1 \le 2 \lVert f - f_K \rVert_1 + \lVert A_N f_K - \mathbb{E}[f_K \mid \mathcal{I}] \rVert_1 . $$
对固定的$K$，最后一个函数几乎处处趋于$0$，且其绝对值至多为$2K$。由控制收敛定理，其范数趋于$0$。所以左边上极限至多为$2 \lVert f - f_K \rVert_1$，而当$K \to \infty$时，它趋于$0$。
:::

@fig:bkh-pointwise展示了倍增映射的定理。

::: figure fig:bkh-pointwise {fig=n16-bkh-pointwise width=0.95}
兰佩兰计算了$A_N f$沿二倍映射的二十条轨道对$f = 1_{[0, 1/2)}$取的平均值，$N$用对数刻度表示。它们都趋于$\frac12$，只是到达的时间各不相同。
:::

这个系统是遍历的，几乎所有的轨道都有相同的极限。下一个例子有两个。

::: example ex:bkh-two-parts (两个遍历部分)
设$T$把$[0, 1)$的每一半都映到自身，方式是加倍：在$[0, \frac12)$上为$Tx = 2x \bmod \frac12$，在$[\frac12, 1)$上为$Tx = \frac12 + \big( 2(x - \frac12) \bmod \frac12 \big)$。每一半都带有缩放$\frac12$倍后的二倍映射。因此$T$保持$m$，且每个不变集在每一半中要么为零测集，要么占该半的几乎全部。在忽略零测集的意义下，$\mathcal{I}$由$\emptyset$、两个半区间和$[0, 1)$组成。条件期望是包含$x$的那一半上的平均值。对于$f(x) = x^2$，这给出
$$ \lim_{N \to \infty} A_N f(x) = 2 \int_0^{1/2} t^2 \, dt = \frac{1}{12} \ \text{ for almost every } x < \tfrac12 , \qquad 2 \int_{1/2}^{1} t^2 \, dt = \frac{7}{12} \ \text{ for almost every } x \ge \tfrac12 . $$
$f$在整个空间上的积分是$\frac13$，且没有典型的轨道具有这个平均值（@fig:bkh-two-parts）。
:::

::: figure fig:bkh-two-parts {fig=n16-bkh-two-parts width=0.95}
@ex:bkh-two-parts的系统。左：该映射。右：每一半中五条轨道上$x^2$的平均值，极限为$\frac{1}{12}$和$\frac{7}{12}$。虚线是积分$\frac13$。
:::

第10章表明，这个例子是典型的：每个标准系统都由遍历部分组成，而$A_N f$在$x$处的极限，就是$f$在$x$所在部分上的积分。

::: pitfall pit:bkh-null-set (零测集依赖于$f$)
该定理对每个$f$给出一个零测集，而不是对所有$f$共用一个零测集。设$x$是$[0, 1)$中的一点，$f$是其在二倍映射下的轨道的指示函数。该轨道可数，所以$\int f \, dm = 0$。但对所有$N$都有$A_N f(x) = 1$。因此每一点对某个$f$来说都是例外点。对可数多个函数，一个零测集就够了，因为可数个零测集的并仍是零测集。
:::

::: check chk:bkh-pointwise
1. 设$T$是有限集合上的一种排列，每个点具有相同的测度。@thm:bkh-birkhoff说明了什么？
2. 证明中使用了@thm:bkh-von-neumann吗？
3. 设$f \ge 0$可积。证明：若$\mathbb{E}[f \mid \mathcal{I}] = 0$几乎处处成立，则$\int f \, d\mu = 0$。
:::
