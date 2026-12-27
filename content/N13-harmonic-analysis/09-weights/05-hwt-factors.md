---
title: 因数
---

若$w_1$和$w_2$是$A_1$权，则$w_1 w_2^{1-p}$是$A_p$权。Jones 证明了所有$A_p$权都具有这种形式。证明需要一种构造指定大小的$A_1$权的方法。

## 一个构造上界的方法

::: lemma lem:hwt-algorithm (Rubio de Francia 算法) {lean="none: new; the series is not in Mathlib"}
设$\mu$为测度，$1 \le p < \infty$。设$S$把$L^p(\mu)$中非负函数$h \ge 0$映为$L^p(\mu)$中的非负函数$Sh \ge 0$，且对$c \ge 0$几乎处处有$S(h_1 + h_2) \le S h_1 + S h_2$和$S(ch) = c \, S h$。设$\lVert Sh \rVert_p \le B \lVert h \rVert_p$满足$B > 0$。对$L^p(\mu)$中非负的$h \ge 0$，令
$$ \mathcal{R} h = \sum_{k=0}^\infty \frac{S^k h}{(2B)^k} , \qquad S^0 h = h . $$ {#eq:hwt-algorithm}
该级数几乎处处收敛且在 $L^p(\mu)$中收敛，且

1. $h \le \mathcal{R} h$;
2. $\lVert \mathcal{R} h \rVert_p \le 2 \lVert h \rVert_p$;
3. $S(\mathcal{R} h) \le 2B \, \mathcal{R} h$ 几乎处处成立。
:::

这就是 **Rubio de Francia 算法**。对于$L^p(\mathbb{R}^n)$上$p > 1$时的$S = M$，性质 3 就是条件@eq:hwt-a1-maximal。所以若$h$几乎处处不为$0$，则$\mathcal{R} h$是$A_1$权（@fig:hwt-algorithm）。

::: proof
我们有 $\lVert S^k h \rVert_p \le B^k \lVert h \rVert_p$，所以各项的范数之和至多为 $\sum_k 2^{-k} \lVert h \rVert_p = 2 \lVert h \rVert_p$。由闵可夫斯基不等式及单调收敛定理，级数在 $L^p(\mu)$ 中收敛且几乎处处收敛。这得到 2，而 1 成立是因为所有项都是 $\ge 0$。

对于 3，设$h_N$为$k \le N$的那些项之和。由于$S$是次可加的，
$$ S(\mathcal{R} h) \le S(h_N) + S(\mathcal{R} h - h_N) \le \sum_{k=0}^N \frac{S^{k+1} h}{(2B)^k} + S(\mathcal{R} h - h_N) \le 2B \, \mathcal{R} h + S(\mathcal{R} h - h_N) . $$
最后一项的范数至多为$B \lVert \mathcal{R} h - h_N \rVert_p$，它趋近于$0$。因此，这些项的一个子列几乎处处趋近于$0$。
:::

::: figure fig:hwt-algorithm {fig=n13-hwt-algorithm width=0.95}
左图：$[0, 1]$（灰色）上的函数$h$，以及在$B = 4$时$\mathcal{R} h$的两项到五项部分和（对应表格中的极大函数）。右图：$\mathcal{R} h$，虚线为$\frac18 M(\mathcal{R} h)$，后者处处不大于前者。
:::

## 琼斯定理

::: theorem thm:hwt-jones (Jones 分解) {lean="none: new; Mathlib has no classes of weights"}
设$1 < p < \infty$，并设$w$为一个权。则$w \in A_p$当且仅当存在两个$A_1$权$w_1$和$w_2$，满足$w = w_1 w_2^{1 - p}$。对所有$A_1$权$w_1$和$w_2$
$$ [w_1 w_2^{1-p}]_{A_p} \le [w_1]_{A_1} \, [w_2]_{A_1}^{p-1} . $$ {#eq:hwt-jones}
:::

这是$w$的 **Jones 分解**。证明中有一个函数$g$必须满足两个$A_1$型条件。我们把两者合并成一个算子$S$。

::: proof
*乘积.* 设$w = w_1 w_2^{1-p}$和$v = w^{1 - p'} = w_1^{1 - p'} w_2$。在立方体$Q$上，几乎处处有$\frac{1}{w_i} \le \frac{[w_i]_{A_1}}{(w_i)_Q}$。所以
$$ w_Q \le (w_1)_Q \Big( \frac{[w_2]_{A_1}}{(w_2)_Q} \Big)^{p-1} , \qquad v_Q \le \Big( \frac{[w_1]_{A_1}}{(w_1)_Q} \Big)^{p' - 1} (w_2)_Q . $$
在$w_Q (v_Q)^{p-1}$中所有项相互抵消，这就是@eq:hwt-jones。特别地，$w$是局部可积的。

*$p \ge 2$的因子.* 设$w \in A_p$和$s = p - 1 \ge 1$。对$L^p(dx)$中的$f \ge 0$，令
$$ S_1 f = \Big( w^{-1/p} \, M(f^s w^{1/p}) \Big)^{1/s} , \qquad S_2 f = w^{1/p} \, M(f w^{-1/p}) . $$ {#eq:hwt-two-operators}
由@thm:hwt-muckenhoupt知，$M$在$L^p(w)$上有界，且$\int (S_2 f)^p \, dx = \int M(f w^{-1/p})^p \, w \, dx \le C \int f^p \, dx$成立。又$M$在$L^{p'}(v)$上有界，因为$v \in A_{p'}$。由于$\frac ps = p'$和$w^{-p'/p} = v$，我们得到
$$ \int (S_1 f)^p \, dx = \int M(f^s w^{1/p})^{p'} \, v \, dx \le C \int f^{s p'} \, w^{p'/p} \, v \, dx = C \int f^p \, dx . $$
两个算子都保持因子$c \ge 0$$S_2$是次可加的，因为$M$是。对$S_1$，令$u = w^{1/p}$。对每个球$B_r(x)$，数$\big( \frac{1}{|B_r|} \int_{B_r(x)} f^s u \, dy \big)^{1/s}$是$f$在测度空间$L^s$中的范数。由闵可夫斯基不等式（因为$s \ge 1$），它作为$f$的函数是次可加的。对$r$取上确界仍是次可加的，$S_1 f = w^{-1/(ps)} M(f^s u)^{1/s}$也是。

所以对$L^p(dx)$上的$S = S_1 + S_2$，@lem:hwt-algorithm成立，且有界$B$。设$h(x) = e^{-|x|^2}$和$g = \mathcal{R} h$。则几乎处处有$0 < h \le g < \infty$，且$Sg \le 2B g$。因此$S_1 g \le 2B g$和$S_2 g \le 2B g$，即
$$ M(g^{p-1} w^{1/p}) \le (2B)^{p-1} \, g^{p-1} w^{1/p} , \qquad M(g w^{-1/p}) \le 2B \, g w^{-1/p} . $$
两边的右端几乎处处有限，所以函数$w_1 = g^{p-1} w^{1/p}$和$w_2 = g w^{-1/p}$局部可积。由@eq:hwt-a1-maximal知它们是$A_1$权。$g$的幂在$w_1 w_2^{1-p}$中抵消，且$\frac1p + \frac{p-1}{p} = 1$。所以$w_1 w_2^{1-p} = w$。

*$p < 2$的因子.* 此时$p' > 2$，且$v \in A_{p'}$。由最后一种情形，$v = u_1 u_2^{1 - p'}$对某些$A_1$权$u_1, u_2$成立。由$(1-p)(1-p') = 1$得$w = v^{1-p} = u_2 \, u_1^{1-p}$。
:::

$p < 2$的情形需要用到对偶权，因为对$s < 1$，算子$S_1$不是次可加的。对于$p = 2$，定理说明$w$是一个商$\frac{w_1}{w_2}$。

::: example ex:hwt-factor-power (一个幂的因子)
设$w = |x|^a$，其中$0 < a < n(p - 1)$。则$w = 1 \cdot \big( |x|^{-a/(p-1)} \big)^{1-p}$，且$-\frac{a}{p-1} > -n$。所以，一旦知道对$0 \le b < n$有$|x|^{-b} \in A_1$，就得到$w_1 = 1$和$w_2 = |x|^{-a/(p-1)}$。对于$-n < a \le 0$，取$w_1 = |x|^a$和$w_2 = 1$。
:::

## 权的对数

::: proposition prop:hwt-log (权与 BMO) {lean="none: Mathlib has neither BMO nor classes of weights"}
1. 设$w \in A_2$。则$\log w \in \mathrm{BMO}(\mathbb{R}^n)$，且$\lVert \log w \rVert_{\mathrm{BMO}} \le \log (2 [w]_{A_2})$。
2. 设$b \in \mathrm{BMO}(\mathbb{R}^n)$为实的，并设$c > 0$满足$a = 2^n e \, c \, \lVert b \rVert_{\mathrm{BMO}} < 1$。则$e^{cb} \in A_2$，且$[e^{cb}]_{A_2} \le \big( 1 + \frac{ea}{1 - a} \big)^2$。
:::

第一部分是詹森不等式，第二部分是指数可积性 @eq:hbm-exponential。@exr:hwt-log 有证明。对于 $w \in A_p$ 以及任意的 $p < \infty$，对数也属于 BMO。事实上，若 $p > 2$，则有 $v \in A_{p'} \subseteq A_2$ 和 $\log w = -(p - 1) \log v$。

$c$的限制是必要的。在直线$e^{cb} = |x|^c$上，$b = \log |x|$仅在$A_2$中对$|c| < 1$成立。

::: check chk:hwt-factors
1. @lem:hwt-algorithm对$S = 0$给出什么结果？对$Sh = h$且$B = 1$的情形又给出什么结果？
2. 在直线上把$|x|^{1/2}$写成两个$A_1$权重的商。
3. 为什么$h = 0$不允许用于@thm:hwt-jones的证明中？
:::
