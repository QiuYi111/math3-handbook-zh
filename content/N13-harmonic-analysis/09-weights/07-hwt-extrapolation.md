---
title: 外推
---

仅知道$L^2(dx)$有界，并不能得到$L^p$有界，除非有更多信息。但对所有$w \in A_2$都成立的$L^2(w)$的界，已经包含了对所有$p$的界。鲁比奥·德·弗朗西亚算法用来选取权。

::: theorem thm:hwt-extrapolation (鲁比奥·德·弗朗西亚外推法) {lean="none: new; Mathlib has no classes of weights"}
设$1 < r < \infty$，设$\varphi : [1, \infty) \to [0, \infty)$递增。设$\mathcal{F}$是$\mathbb{R}^n$上一族可测函数对$(f, g)$（其中两函数均$\ge 0$），满足：对所有$(f, g) \in \mathcal{F}$和所有$W \in A_r$
$$ \lVert g \rVert_{L^r(W)} \le \varphi([W]_{A_r}) \, \lVert f \rVert_{L^r(W)} . $$ {#eq:hwt-start}
设 $1 < p < \infty$ 和 $w \in A_p$。则存在一个仅依赖于 $n$、$p$、$r$、$\varphi$以及 $[w]_{A_p}$ 上界 的常数 $C$，使得对所有 $(f, g) \in \mathcal{F}$ 成立。
$$ \lVert g \rVert_{L^p(w)} \le C \, \lVert f \rVert_{L^p(w)} . $$ {#eq:hwt-extrapolated}
:::

这就是关于权的**外推定理**。若右边为无穷大，则不作任何断言。对于算子$T$，无论线性与否，我们都使用函数对$(|f|, |Tf|)$。

证明把$g$的范数写成$\int g h \, w \, dx$的上确界，并由$f$和$h$合成一个权$W \in A_r$。再对$W$用赫尔德不等式，就回到$L^p(w)$和$L^{p'}(w)$中的范数。

::: proof
*两种算法。* 由@thm:hwt-muckenhoupt，存在$B > 0$，使$M$在$L^p(w)$和$L^{p'}(v)$上的范数都有界，其中$v = w^{1 - p'} \in A_{p'}$。设$S' h = \frac1w M(hw)$，对$h \ge 0$在$L^{p'}(w)$中成立。由于$w^{-p'} w = v$和$w^{p'} v = w$，
$$ \int (S' h)^{p'} \, w \, dx = \int M(hw)^{p'} \, v \, dx \le B^{p'} \int (hw)^{p'} \, v \, dx = B^{p'} \int h^{p'} \, w \, dx . $$
所以@lem:hwt-algorithm对$M$在$L^p(w)$上成立，对$S'$在$L^{p'}(w)$上成立。设$\mathcal{R}$和$\mathcal{R}'$是两个算法，常数都为$B$。性质3说明
$$ M(\mathcal{R} k) \le 2B \, \mathcal{R} k , \qquad M(w \, \mathcal{R}' h) \le 2B \, w \, \mathcal{R}' h . $$ {#eq:hwt-two-a1}
如果$k$和$h$几乎处处不为$0$，那么这两个函数都为正，因为这种函数的$M$处处为正。它们几乎处处有限。因此由@eq:hwt-a1-maximal，二者都是$A_1$权，特征至多为$a = 2B \omega_n n^{n/2}$。

*权$W$。* 设$(f, g) \in \mathcal{F}$满足$\lVert f \rVert_{L^p(w)} < \infty$。固定函数$k_0 > 0$，使$\lVert k_0 \rVert_{L^p(w)} = 1$，例如取$\sum_i 2^{-i} \, w(B_i(0))^{-1/p} \, 1_{B_i(0)}$的倍数。设$\varepsilon > 0$且$k = f + \varepsilon k_0$。设$h \ge 0$满足$\lVert h \rVert_{L^{p'}(w)} = 1$。令$W = (w \, \mathcal{R}' h) \, (\mathcal{R} k)^{1 - r}$。由@eq:hwt-jones，$W \in A_r$满足$[W]_{A_r} \le a \cdot a^{r-1} = a^r$。这个数不依赖于$f$、$h$和$\varepsilon$。由赫尔德不等式和性质2
$$ J := \int (\mathcal{R} k)(\mathcal{R}' h) \, w \, dx \le \lVert \mathcal{R} k \rVert_{L^p(w)} \lVert \mathcal{R}' h \rVert_{L^{p'}(w)} \le 4 \, \big( \lVert f \rVert_{L^p(w)} + \varepsilon \big) . $$ {#eq:hwt-j}

*配对。* 由$h \le \mathcal{R}' h$，对指数$r$和$r'$用赫尔德不等式，得
$$ \int g h \, w \, dx \le \int g W^{1/r} \cdot W^{-1/r} \, w \, \mathcal{R}' h \, dx \le \Big( \int g^r \, W \, dx \Big)^{1/r} \Big( \int W^{-r'/r} (w \, \mathcal{R}' h)^{r'} \, dx \Big)^{1/r'} . $$
这里 $\frac{r'}{r} = r' - 1$ 和 $(r - 1)(r' - 1) = 1$。所以 $W^{-r'/r} (w \, \mathcal{R}' h)^{r'} = w \, \mathcal{R}' h \cdot \mathcal{R} k$，第二个积分是 $J$。对于第一个积分，我们使用 @eq:hwt-start，然后 $f \le k \le \mathcal{R} k$：
$$ \int g^r \, W \, dx \le \varphi(a^r)^r \int f^r \, (\mathcal{R} k)^{1 - r} \, w \, \mathcal{R}' h \, dx \le \varphi(a^r)^r \, J . $$
合起来 $\int g h \, w \, dx \le \varphi(a^r) \, J \le 4 \varphi(a^r) \big( \lVert f \rVert_{L^p(w)} + \varepsilon \big)$.

*结尾。* 设 $\varepsilon \to 0$。则 $\int g h \, w \, dx \le 4 \varphi(a^r) \lVert f \rVert_{L^p(w)}$对所有 $h \ge 0$成立，其中范数为 $1$在 $L^{p'}(w)$中。当 $h$是 $1_E$的倍数时，这表明 $g$在 $w \, dx$上关于每个集合 $E$可积，且满足 $w(E) < \infty$。由 @lem:hip-converse对测度 $w \, dx$，得 $\lVert g \rVert_{L^p(w)} \le 4 \varphi(a^r) \lVert f \rVert_{L^p(w)}$。
:::

该证明不假设$\lVert g \rVert_{L^p(w)}$是有限的，且涵盖$p < r$和$p > r$。如果我们分别处理这些情况，每种情况仅需使用两种算法中的一个@duoandikoetxea2001，第7章。

::: example ex:hwt-extrapolate-hilbert (一个指数就够了)
假设只知道@eq:hwt-singular对$p = 2$成立。取$r = 2$，函数对为$(|f|, |Tf|)$，其中有界函数$f$具有紧支集。令$\varphi(t)$为$T$在$L^2(W)$上的范数在一切满足$[W]_{A_2} \le t$的$W$上的上确界。由@eq:hwt-singular对$p = 2$可知它有限，并且它是递增的。该定理给出@eq:hwt-singular对$T$成立，对所有$p$和所有$w \in A_p$。当$w = 1$时，这些就是$L^p(\mathbb{R}^n)$的界，即$1 < p < \infty$。
:::

## 函数序列

::: corollary cor:hwt-vector (向量值估计) {lean="none: new; Mathlib has no classes of weights"}
设$T_1, T_2, \dots$把具有紧支集的有界函数映为可测函数。假设对所有$j$、所有这样的$f$和所有$W \in A_2$，都有$\lVert T_j f \rVert_{L^2(W)} \le \varphi([W]_{A_2}) \lVert f \rVert_{L^2(W)}$，其中$\varphi$为一个递增函数。设$1 < p, r < \infty$和$w \in A_p$。则存在常数$C$，使得对所有具有紧支集的有界函数序列$(f_j)$，
$$ \Big\lVert \Big( \sum_j |T_j f_j|^r \Big)^{1/r} \Big\rVert_{L^p(w)} \le C \, \Big\lVert \Big( \sum_j |f_j|^r \Big)^{1/r} \Big\rVert_{L^p(w)} . $$ {#eq:hwt-vector}
:::

::: proof
我们在证明中用两次这个定理。先对所有$j$和$f$取函数对$(|f|, |T_j f|)$，假设中的指数为$2$，结论中的指数为$r$。于是存在递增函数$\varphi_1$，使$\int |T_j f|^r \, W \, dx \le \varphi_1([W]_{A_r})^r \int |f|^r \, W \, dx$对所有$j$、$f$和$W \in A_r$成立。对$\varphi_1(t)$，取对一切满足$[W]_{A_r} \le t$的权成立的最小常数。

令$f = f_j$，并对$j$求和。对$F = (\sum_j |f_j|^r)^{1/r}$和$G = (\sum_j |T_j f_j|^r)^{1/r}$组成的那一对，这给出$\int G^r \, W \, dx \le \varphi_1([W]_{A_r})^r \int F^r \, W \, dx$。这就是对所有函数对$(F, G)$都成立的@eq:hwt-start。假设中指数为$r$、结论中指数为$p$的定理就是@eq:hwt-vector。
:::

算子不必是线性的。对于$T_j = M$和$w = 1$，推论是第5.5节中费弗曼与斯坦提出的不等式（@exr:hwt-fefferman-stein）。

::: check chk:hwt-extrapolation
1. 若$p = r = 2$、$\mathcal{R}' h$和$\mathcal{R} k$相等，则该证明给出的是哪个权$W$？
2. 证明为什么要把$\varepsilon k_0$加到$f$上？
3. 假设只知道@eq:hwt-start对$W = 1$成立。结论对$w = 1$还成立吗？
:::
