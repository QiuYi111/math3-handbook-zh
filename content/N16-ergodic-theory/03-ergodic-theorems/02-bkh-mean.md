---
title: 均值遍历定理
---

$L^2(\mu)$上的算子$U_T f = f \circ T$是线性的，并保持范数，且$A_N f = \frac1N \sum_{n<N} U_T^n f$。在$L^2$中收敛只需这些。设$H$是希尔伯特空间，$U : H \to H$是线性算子，且对所有$f$有$\lVert Uf \rVert \le \lVert f \rVert$。我们称这样的$U$为$H$上的压缩算子，这里也用记号$A_N f = \frac1N \sum_{n=0}^{N-1} U^n f$。

有两类向量很容易处理。若$Uf = f$，则$A_N f = f$。若$f = g - Ug$，求和可相消，于是
$$ A_N f = \frac{g - U^N g}{N} , \qquad \lVert A_N f \rVert \le \frac{2 \lVert g \rVert}{N} . $$ {#eq:bkh-telescope}
证明表明，这些向量在取极限后填满$H$。为此需要伴随算子$U^*$，它满足$\langle Uf, g \rangle = \langle f, U^*g \rangle$。

::: lemma lem:bkh-fixed (压缩算子的不动向量)
设$U$是$H$上的压缩算子，且$f \in H$。则$Uf = f$当且仅当$U^*f = f$。
:::

::: proof
伴随算子具有相同的范数，因此是一个压缩算子。设$Uf = f$。则
$$ \lVert U^*f - f \rVert^2 = \lVert U^*f \rVert^2 - 2 \operatorname{Re} \langle f, U^*f \rangle + \lVert f \rVert^2 \le 2 \lVert f \rVert^2 - 2 \operatorname{Re} \langle Uf, f \rangle = 0 . $$
由于$U^{**} = U$，对$U^*$的相同论证可得其逆命题。
:::

::: theorem thm:bkh-von-neumann (均值遍历定理)
设$U$是希尔伯特空间$H$上的压缩算子，$P$是到闭子空间$H^U = \{ f : Uf = f \}$的正交投影。则对每个$f \in H$，$\lVert A_N f - Pf \rVert \to 0$。这一收敛对起始时间是一致的：对所有$M \ge 0$和$N \ge 1$，"
$$ \Big\lVert \frac1N \sum_{n=M}^{M+N-1} U^n f - Pf \Big\rVert \le \lVert A_N f - Pf \rVert . $$ {#eq:bkh-uniform}
:::

这是冯·诺依曼的**平均遍历定理**。

::: proof
设$R = \{ g - Ug : g \in H \}$。向量$f$与$R$正交，当且仅当对所有$g$都有$\langle g - Ug, f \rangle = \langle g, f - U^*f \rangle = 0$，即$U^*f = f$。由@lem:bkh-fixed，这等价于$Uf = f$。所以$R^\perp = H^U$，且由@prop:hilb-perp-perp得$(H^U)^\perp = \overline{R}$。

由@thm:hilb-decomposition可知，可将$f = Pf + h$表示为$h \in \overline{R}$。然后$A_N f - Pf = A_N h$。设$\varepsilon > 0$，并选取$r \in R$满足$\lVert h - r \rVert \le \varepsilon$。算子$A_N$是压缩算子的平均，因此$\lVert A_N h \rVert \le \varepsilon + \lVert A_N r \rVert$，且由@eq:bkh-telescope得$A_N r \to 0$。所以对每个$\varepsilon > 0$都有$\limsup_N \lVert A_N h \rVert \le \varepsilon$。

@eq:bkh-uniform中的向量是$U^M(A_N f - Pf)$，而$U^M$是压缩算子。
:::

@fig:bkh-mean展示了$\mathbb{R}^3$中旋转的分解。

::: figure fig:bkh-mean {fig=n16-bkh-mean width=0.9}
设$U$是$\mathbb{R}^3$绕轴$H^U$的旋转。$f$的轨道保持在一个圆上。平均值$A_N f$从$f$逐渐变为轴上的投影$Pf$。
:::

对于系统，取$U = U_T$，不动向量就是$L^2$中的不变函数。由@lem:bkh-invariant，它们是$L^2(X, \mathcal{I}, \mu)$中的函数，而到该空间的投影是条件期望（@thm:cexp-l2-projection）。因此对每个$f \in L^2$，在$L^2$中$A_N f \to \mathbb{E}[f \mid \mathcal{I}]$。该映射不必可逆，因为无论哪种情况$U_T$都是压缩算子。

::: corollary cor:bkh-lp ($L^p$中的均值遍历定理)
设 $1 \le p < \infty$ 和 $f \in L^p(\mu)$。则 $\lVert A_N f - \mathbb{E}[f \mid \mathcal{I}] \rVert_p \to 0$。在遍历系统中，极限为 $\int f \, d\mu$。
:::

证明将$f$截断到高度$K$，并对有界部分使用情形$p = 2$。这道题（@exr:bkh-lp）附有解答。该命题对$p = \infty$不成立：对倍增映射，取$f = 1_{[1/2, 1)}$，对每个$N$，函数$A_N f$在正测度区间$[0, 2^{-N})$上等于$0$，因此$\lVert A_N f - \frac12 \rVert_\infty = \frac12$。

## 保持有界的和

@eq:bkh-telescope中的和并不随$N$增长。在$L^2$中，没有任何其他函数会出现这种情况。

::: definition def:bkh-coboundary (上边界)
系统的**上边界**是一个函数$f$，它满足：存在可测函数$h$，使$f = h \circ T - h$几乎处处成立。若存在这样的$h$属于$L^2(\mu)$，则称$f$是$L^2$中的上边界。
:::

如果 $f = h \circ T - h$，那么 $S_N f = h \circ T^N - h$。

::: proposition prop:bkh-coboundary ($L^2$中的有界和)
设$f \in L^2(\mu)$。对所有$N \ge 1$，范数$\lVert S_N f \rVert_2$有界，当且仅当$f$是$L^2$中的上边界。
:::

::: proof
若$f = h \circ T - h$与$h \in L^2$，则$\lVert S_N f \rVert_2 \le 2 \lVert h \rVert_2$。

反之，设对所有$N$有$\lVert S_N f \rVert_2 \le C$，并令$U = U_T$。设$H_0$是$f, Uf, U^2f, \dots$张成空间的闭包。它是可分希尔伯特空间，且$U H_0 \subseteq H_0$。平均$G_N = \frac1N \sum_{n=1}^{N} S_n f$属于$H_0$，且范数不超过$C$。

映射$u \mapsto \langle u, G_N \rangle$在$H_0$的对偶空间中构成有界序列。由于$H_0$是可分的，@prop:wtop-sequential给出一个子列$(N_j)$以及一个有界线性泛函$\varphi$，满足对每个$u \in H_0$都有$\langle u, G_{N_j} \rangle \to \varphi(u)$。由@thm:hilb-riesz-frechet可知存在一个$g \in H_0$，使得$\varphi(u) = \langle u, g \rangle$成立。令$V$为$U$在$H_0$上的限制，其伴随泛函为$V^*$，定义在$H_0$上。则
$$ \langle u, U G_{N_j} \rangle = \langle V^*u, G_{N_j} \rangle \to \langle V^*u, g \rangle = \langle u, Ug \rangle . $$
每个 $u \in H_0$ 对应一个 $\langle u, G_{N_j} - U G_{N_j} \rangle \to \langle u, g - Ug \rangle$。另一方面是 $U S_n f = S_{n+1} f - f$，因此
$$ G_N - U G_N = \frac1N \sum_{n=1}^{N} \big( S_n f - S_{n+1} f + f \big) = f - \frac{S_{N+1} f - f}{N} . $$
最后一项的范数至多为$\frac{C + \lVert f \rVert_2}{N}$，因此$G_N - U G_N \to f$在范数意义下成立。两个极限一致：$f = g - Ug$。取$h = -g$。
:::

::: example ex:bkh-interval (一个旋转效果良好的区间)
设$R_\alpha$是旋转无理数$\alpha \in (0, 1)$的旋转，且对$x \in [0, 1)$有$h(x) = x$。从$x$到$R_\alpha x$的一步加$\alpha$，若$x \ge 1 - \alpha$则还减$1$。因此$h \circ R_\alpha - h = \alpha - 1_{[1 - \alpha, 1)}$。设$J = [a, a + \alpha)$是圆上长度为$\alpha$的半开区间，它由$[1 - \alpha, 1)$旋转得到。因此对$J$的到访满足
$$ \lvert S_N 1_J(x) - N\alpha \rvert < 1 \qquad \text{for all } x \text{ and all } N , $$ {#eq:bkh-interval}
由于左边在点$x'$处等于$\lvert h(x') - h(R_\alpha^N x') \rvert$。
:::

对于另一个长度的区间，这些和的行为方式可能不同。设$\alpha = \frac{\sqrt5 - 1}{2}$，从$x = 0$开始。下表给出了$\lvert S_n 1_J(0) - n \, m(J) \rvert$在$n \le N$中的最大值，其中$J = [0, \ell)$。

| $\ell$ | $N = 10^2$ | $N = 10^4$ | $N = 10^6$ |
| --- | --- | --- | --- |
| $\alpha$ | $0.6099$ | $0.6180$ | $0.6180$ |
| $\frac12$ | $1.5$ | $2$ | $3$ |

有限的表格无法证明第二行是无界的。它只能说明这两行不同。

::: check chk:bkh-mean
1. 设$U$是$\ell^2$上的平移，$U(x_0, x_1, \dots) = (0, x_0, x_1, \dots)$。求$H^U$及$A_N f$的极限。
2. 兰兰证明@lem:bkh-fixed时为何使用$U$是压缩映射？用行$(1, 1)$和$(0, 1)$检验该矩阵。
3. 对无理数$\alpha$对应的旋转$R_\alpha$，$e_k$（其中$k \ne 0$）在$L^2$中是否为上边界？
:::
