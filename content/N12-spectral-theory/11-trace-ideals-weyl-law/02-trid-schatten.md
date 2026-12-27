---
title: 施特拉滕类
---

设$\mathcal{H}$是可分希尔伯特空间，$A$是其上的紧算子。按照@def:cst-singular-values列出其奇异值$s_1(A) \ge s_2(A) \ge \cdots$，当正奇异值少于$n$个时令$s_n(A) = 0$。由@thm:cst-min-max应用于$A^* A$，其瑞利商为$\lVert Ax \rVert^2 / \lVert x \rVert^2$，
$$ s_n(A) = \max_{\dim E = n} \; \min_{x \in E, \, \lVert x \rVert = 1} \lVert A x \rVert . $$ {#eq:trid-max-min}
若$A^* A$的正特征值少于$n$，每个$E$的维数为$n$，与$\ker A$相交，且两边均为$0$。

::: definition def:trid-schatten (施特拉登类)
设 $1 \le p < \infty$。**Schatten类** $\mathcal{S}_p$是具有 $\sum_n s_n(A)^p < \infty$且满足 $\lVert A \rVert_{\mathcal{S}_p} = (\sum_n s_n(A)^p)^{1/p}$的紧算子 $A$的集合。
:::

所以$\mathcal{S}_1$是迹类（@def:cst-trace-class），而$\mathcal{S}_2$是希尔伯特-施密特类，具有$\lVert A \rVert_{\mathcal{S}_2} = \lVert A \rVert_{HS}$（@prop:cst-hs-compact）。我们用$\mathcal{S}_\infty$表示带有算子范数的紧算子，其范数为$s_1$。对于$p < p'$，$s_n^{p'} \le s_1^{p' - p} s_n^p$和$s_1 \le \lVert A \rVert_{\mathcal{S}_p}$给出$\lVert A \rVert_{\mathcal{S}_{p'}} \le \lVert A \rVert_{\mathcal{S}_p}$，因此$\mathcal{S}_p \subset \mathcal{S}_{p'}$。这些类也称为**迹理想**（@thm:trid-ideal）。对于矩阵，$\lVert A \rVert_{\mathcal{S}_p}$是C3的施瓦茨范数。

::: example ex:trid-volterra (Volterra算子)
Volterra 算子$J f(x) = \int_0^x f(y) \, dy$在$L^2[0, 1]$上，其奇异值为$s_k(J) = \frac{2}{(2k - 1)\pi}$（@exr:trid-volterra）。因此，恰好当$p > 1$时，$J \in \mathcal{S}_p$成立：它是希尔伯特-施密特算子，但不是迹类算子。另外，$\lVert J \rVert_{\mathcal{S}_2}^2 = \frac{4}{\pi^2} \sum_k \frac{1}{(2k - 1)^2} = \frac12$等于其核$\mathbf{1}_{y < x}$的平方的积分。@fig:trid-singular-values将它和一个迹类核作了比较。
:::

::: figure fig:trid-singular-values {fig=n12-trid-singular-values width=0.95}
奇异值$s_k$对$k$的双对数图，精确值（线条）和来自大小为$400$的矩阵的值（点）。(a) Volterra 算子，斜率$-1$。(b) N7 的核$\min(x, y) - xy$，满足$s_k = 1/(k^2 \pi^2)$，斜率为$-2$。
:::

由@eq:trid-max-min推出两条规则。对于有界的$B$和$C$，
$$ s_n(BAC) \le \lVert B \rVert \, s_n(A) \, \lVert C \rVert . $$ {#eq:trid-sn-ideal}
对于$B$而言，只需$\lVert BAx \rVert \le \lVert B \rVert \lVert Ax \rVert$成立即可。对于$C$，设$E$的维数为$n$。若$C$在$E$上不是单射，则$AC$的最小值为$0$。否则$CE$的维数为$n$，且在$CE$中存在一个单位向量$y = Cx$满足$\lVert Ay \rVert \le s_n(A)$，从而得到$\lVert ACx \rVert \le s_n(A) \lVert C \rVert \lVert x \rVert$。

::: theorem thm:trid-ky-fan (Ky Fan 不等式)
设$A$和$B$是紧算子，且$k \ge 1$。则
$$ \sum_{n \le k} s_n(A) = \sup \Big| \sum_{n \le k} \langle y_n, A x_n \rangle \Big| , $$ {#eq:trid-ky-fan-sup}
其中$(x_n)$和$(y_n)$取遍由$k$个向量组成的正交族，且
$$ \sum_{n \le k} s_n(A + B) \le \sum_{n \le k} s_n(A) + \sum_{n \le k} s_n(B) . $$ {#eq:trid-ky-fan}
:::

::: proof
写 $Ax = \sum_m s_m \langle e_m, x \rangle \tilde e_m$ 由 @thm:cst-schmidt 得到。选择 $x_n = e_n$ 或 $y_n = \tilde e_n$ 得到和 $\sum_{n \le k} s_n$（若 $A$ 的秩为 $r < k$，则取 $x_n \in \ker A$ 作为 $n > r$）。反之，$\sum_{n \le k} \langle y_n, A x_n \rangle = \sum_m s_m c_m$ 与 $c_m = \sum_{n \le k} \langle e_m, x_n \rangle \langle y_n, \tilde e_m \rangle$。令 $a_m = \sum_n |\langle e_m, x_n \rangle|^2$ 和 $b_m = \sum_n |\langle \tilde e_m, y_n \rangle|^2$。由 $m$ 中的贝塞尔不等式（@prop:hilb-bessel），在 $\sum_m a_m \le k$ 和 $\sum_m b_m \le k$ 中；在 $n$ 中，$a_m \le 1$ 和 $b_m \le 1$。由柯西-施瓦茨不等式，得 $w_m = |c_m| \le \sqrt{a_m b_m} \le \frac12 (a_m + b_m)$。因此 $0 \le w_m \le 1$ 和 $\sum_m w_m \le k$，且由于 $s_m$ 递减，
$$ \sum_m s_m w_m - \sum_{m \le k} s_m = \sum_{m \le k} s_m (w_m - 1) + \sum_{m > k} s_m w_m \le s_k \Big( \sum_m w_m - k \Big) \le 0 . $$
这就证明了@eq:trid-ky-fan-sup。@eq:trid-ky-fan-sup的右边关于$A$是次可加的，这正是@eq:trid-ky-fan。
:::

这就是 C3 的 Ky Fan 范数的 **Ky Fan 不等式** [@fan1951]（@fig:trid-ky-fan）。要从部分和过渡到$p$次幂，我们用一个关于序列的引理。

::: figure fig:trid-ky-fan {fig=n12-trid-ky-fan width=0.95}
两个随机的$8 \times 8$实矩阵。(a)$A$、$B$和$A + B$的奇异值。(b)$s_n(A + B)$的部分和（实线）始终低于$s_n(A) + s_n(B)$的部分和（虚线）。
:::

::: lemma lem:trid-majorization (部分和与凸函数)
设$x_1 \ge \cdots \ge x_N$和$y_1, \ldots, y_N$为实数，且满足$\sum_{n \le k} x_n \le \sum_{n \le k} y_n$对于$k = 1, \ldots, N$。设$\varphi$在包含所有$x_n$和$y_n$的区间上是凸且非减的。则$\sum_{n \le N} \varphi(x_n) \le \sum_{n \le N} \varphi(y_n)$。
:::

::: proof
设$g_n = \varphi'_+(x_n)$，右导数是$\varphi$在$x_n$处的支撑线的斜率。则$g_n \ge 0$，且$g_1 \ge \cdots \ge g_N$，因为$\varphi'_+$是非减的，而$x_n$在减少，且$\varphi(y_n) \ge \varphi(x_n) + g_n (y_n - x_n)$。利用$D_k = \sum_{n \le k} (x_n - y_n) \le 0$及求和由部分法，
$$ \sum_{n \le N} \big( \varphi(x_n) - \varphi(y_n) \big) \le \sum_{n \le N} g_n (x_n - y_n) = \sum_{k < N} (g_k - g_{k + 1}) D_k + g_N D_N \le 0 . $$
:::

::: theorem thm:trid-ideal (Schatten 类是理想)
设 $1 \le p < \infty$。则 $\mathcal{S}_p$是向量空间，$\lVert \cdot \rVert_{\mathcal{S}_p}$是其上的范数。若 $A \in \mathcal{S}_p$和$B, C$有界，则 $BAC \in \mathcal{S}_p$和$\lVert BAC \rVert_{\mathcal{S}_p} \le \lVert B \rVert \lVert A \rVert_{\mathcal{S}_p} \lVert C \rVert$。
:::

::: proof
第二个结论是把@eq:trid-sn-ideal取$p$次幂后求和。由@eq:trid-max-min和$s_n(cA) = |c| s_n(A)$可知，$\lVert A \rVert_{\mathcal{S}_p} = 0$只对$A = 0$成立。设$A, B \in \mathcal{S}_p$。由@eq:trid-ky-fan可知，@lem:trid-majorization适用于$x_n = s_n(A + B)$和$y_n = s_n(A) + s_n(B)$，其中$\varphi(s) = s^p$在$[0, \infty)$上。由序列的闵可夫斯基不等式（@thm:lsp-minkowski），
$$ \Big( \sum_{n \le N} s_n(A + B)^p \Big)^{1/p} \le \Big( \sum_{n \le N} \big( s_n(A) + s_n(B) \big)^p \Big)^{1/p} \le \lVert A \rVert_{\mathcal{S}_p} + \lVert B \rVert_{\mathcal{S}_p} . $$
设$N \to \infty$。所以由三角不等式得$A + B \in \mathcal{S}_p$。
:::

::: lemma lem:trid-horn (Horn 不等式)
对于紧致的$A$，$B$以及每一个$k$，$\prod_{n \le k} s_n(AB) \le \prod_{n \le k} s_n(A) s_n(B)$。
:::

::: proof
首先，设$C$、$\prod_{n \le k} s_n(C) = \sup |\det M|$是紧算子，$M = (\langle y_i, C x_j \rangle)_{i, j \le k}$在正交族$(x_j)$、$(y_i)$上取上确界。施密特对给出一个对角矩阵$M$，其行列式等于此值。对任意正交族，$M = Y^* C X$，其中$X, Y \colon \mathbb{C}^k \to \mathcal{H}$是等距映射，所以由@eq:trid-sn-ideal得$s_n(M) \le s_n(C)$，该结论对两个希尔伯特空间之间的映射同样成立，其证明相同；再由极分解（@thm:spec-polar）得$|\det M| = \prod_n s_n(M)$。现在设$C = AB$。选取正交族$(z_l)_{l \le k}$，使其张成空间包含$B x_1, \ldots, B x_k$。则$\langle y_i, ABx_j \rangle = \sum_l \langle y_i, A z_l \rangle \langle z_l, B x_j \rangle$，它是两个$k \times k$矩阵的乘积，并且
$$ |\det (\langle y_i, AB x_j \rangle)| = |\det (\langle y_i, A z_l \rangle)| \, |\det (\langle z_l, B x_j \rangle)| \le \prod_{n \le k} s_n(A) \prod_{n \le k} s_n(B) . $$
取上确界。
:::

::: theorem thm:trid-holder (Schatten 类的 Hölder 不等式)
设$1 \le p, q, r < \infty$，其中$\frac1r = \frac1p + \frac1q$。若$A \in \mathcal{S}_p$且$B \in \mathcal{S}_q$，则$AB \in \mathcal{S}_r$且$\lVert AB \rVert_{\mathcal{S}_r} \le \lVert A \rVert_{\mathcal{S}_p} \lVert B \rVert_{\mathcal{S}_q}$。
:::

::: proof
设$N$满足$s_N(AB) > 0$。由@lem:trid-horn知，所有满足$n \le N$的$s_n(A) s_n(B)$都是正的，且@lem:trid-majorization适用于$x_n = \log s_n(AB)$、$y_n = \log (s_n(A) s_n(B))$和$\varphi(x) = e^{rx}$。用指数为$p/r$和$q/r$的 Hölder 不等式（@thm:lsp-holder），
$$ \sum_{n \le N} s_n(AB)^r \le \sum_{n \le N} s_n(A)^r s_n(B)^r \le \Big( \sum_n s_n(A)^p \Big)^{r/p} \Big( \sum_n s_n(B)^q \Big)^{r/q} . $$
让$N$增长到$AB$的秩或趋于无穷。
:::

对于$p = q = 2$：两个希尔伯特-施密特算子的乘积是迹类算子。

::: check chk:trid-schatten
1. 对于哪些$p$，对角元为$k^{-1/2}$的对角算子属于$\mathcal{S}_p$？
2. 证明对每一个$p$都成立$\lVert A \rVert \le \lVert A \rVert_{\mathcal{S}_p}$。
:::
