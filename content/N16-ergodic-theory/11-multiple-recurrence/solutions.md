---
title: 答案与解法
---

## 自我检测

::: answer chk:fmr-opening
1. $\{1, 2, 4\}$。在$\{1, 2, 4, 5\}$中，奇偶性相同的数对是$1, 5$和$2, 4$。两个数对的平均值都是$3$，它不在这个集合中。
2. 偶数的上密度和下密度都是$\frac12$。负整数集合有$\overline{d} = 0$和$d^* = 1$。
3. 假设$E$中不含长度为$L$的数块。那么每个长度为$L$的区间至多包含$E$中的$L - 1$个元素。式@eq:fmr-banach-density中的极限是数$\frac{s_N}{N}$的下确界，所以$d^*(E) \le 1 - \frac1L$。
:::

::: answer chk:fmr-correspondence
1. 测度定义在五个点组成的循环上，各点的权重为$\frac15$，$A$是其中一点。当$n_1 = 1$时，两边都等于$0$。当$n_1 = 5$时，两边都等于$\frac15$。
2. 测度$\mu_i$只在连续函数上收敛。$W$的指示函数是连续的，因为$A$既开又闭。
3. 正的部分所占的比例为$\frac12$，负的部分为$\frac25$，所以$d^*(E) = \frac12$。区间$I_i$于是位于正侧，例外部分的占比趋于$0$。所以$\mu$是偶数的测度，右边是$0$。集合$E \cap (E - 1)$由$5$的负倍数组成。它的上密度$d^*$为$\frac15$。
:::

::: answer chk:fmr-extremes
1. 所有集合$T^{-jn}A$都属于$A$，所以每个平均值都是$\mu(A)$。
2. 这里$c(t) = \max(0, \delta - 2\lVert t \rVert)$。极限是$2 \int_0^{\delta/2} (\delta - 2t) \, dt = \frac{\delta^2}{2}$。
3. 当时间$n$是$q$的倍数时，点回归；此时测度为$\frac1q$，否则为$0$。极限是$\frac{1}{q^2}$。
:::

::: answer chk:fmr-roth
1. 在@eq:fmr-roth-differences中，对$n$取的平均值趋于两个积分的乘积，因为$T$是遍历的。对其他映射，它们趋于两个函数分别投影到不变函数后乘积的积分。
2. $\mathcal{K}$中只有测度为$0$或$1$的集合。第一部分说明$U^n f \cdot U^{2n} g$的平均值趋于$\int f \, d\mu \int g \, d\mu$。这正是@thm:wmx-multiple中$k = 2$的情形。
3. $-3n(n-1) + 3 \cdot 2n(2n-1) - 3n(3n-1) = (-3 + 12 - 9) n^2 + (3 - 6 + 3) n = 0$.
:::

::: answer chk:fmr-chains
1. $f = 1_A$，而$B = A$在零测集外成立。即使去掉因子$\frac12$，不等式仍然成立。
2. 如果$n$是偶数，那么所有数$x + jn$的首位数字都与$x$相同，测度为$\frac12$。如果$n$是奇数，那么$x + n$的首位数字是另一个数字，测度为$0$。极限是$\frac14$。
3. 那么这三个集合$W \setminus T^{-jn}A$中的每一个都可能占到$W$的测度的一半。加起来可以达到$\frac32 \mu(W)$，所以不必剩下任何部分。
:::

::: answer chk:fmr-weak-mixing-extensions
1. 不对。在每个纤维上，$y - y'$在$F \times F$的作用下不变，因为两个坐标都加上相同的$x$。这个函数在情形$\lambda$下不是常数。
2. 该引理处理的是一个平移函数和一个固定函数。第一部分的平均值中包含两个以不同速度移动的函数，而我们需要的是平均值的范数。范德科普特引理先把这个范数转化为差的关联。
3. 在$F_i = U^{ih} f_i \cdot \overline{f_i}$中，函数$f_i$移动了$ih$步，因为乘积中$in$对应的是时间。
:::

::: answer chk:fmr-compact-extensions
1. 所有有界可测函数，由@lem:fmr-ap-algebra的第一部分可得。
2. $32 \varepsilon^2 \le 0.1$给出$\varepsilon \le 0.0559$。这个网需要$2 \sin \frac{\pi}{2r} < \varepsilon$。当$r = 57$时，左边是$0.0551$；当$r = 56$时，左边是$0.0561$。所以在这个网中，$57$个函数就足够了。
3. 这个数对依赖于$x$，所以不能直接用于对$x$的积分中。求和不需要选择，而且其中每一项的积分都是一个数$p(dn)$。
:::

::: answer chk:fmr-dichotomy
1. 在@lem:edc-kernel-detects以及@lem:edc-kernel-compact的第二部分中用到。没有遍历性时，这个网只能在测度很小的集合之外起作用。
2. 条件测度$\mu_x$和粘合测度$\mu \times_{\mathcal{Y}} \mu$需要它。两种扩张以及@thm:fmr-dichotomy中都会用到它们。关于链的引理和佐恩引理不需要它。
3. 数块$\{1\}$、$\{3\}$和$\{5\}$。
:::

::: answer chk:fmr-after
1. 元素为$1, 2, 4, 5, 10, 11, 13, 14, 28, 29$。到$27$为止共有$8$个，最佳集合有$11$个元素。
2. 底边长为$5$。半径为$\lvert v \rvert^2 = 1, 4, 5$的球面各有两点，半径为$0, 2, 8$的球面各有一点。当$5$时，点$(1, 2)$和$(2, 1)$分别给出$1 + 1 + 10 = 12$和$1 + 2 + 5 = 8$，所以可选的集合是$\{8, 12\}$。
3. 假设不存在这样的等差数列。那么对所有足够大的$N$，都有$\frac{N}{2 \log N} \le r_3(N) \le N (\log N)^{-c}$，于是$(\log N)^{c - 1} \le 2$。当$N$足够大时，这是不成立的。
:::

## 解答

::: solution exr:fmr-five
$\{1, 2, 4, 8, 9\}$. 三个数成等差数列，首尾两数奇偶性相同，中间项是它们的平均数。奇偶性相同的数对是 $1, 9$ 和 $2, 4$，以及 $2, 8$ 和 $4, 8$。它们的平均数分别是 $5$、$3$、$5$ 和 $6$。这些平均数都不在集合中。
:::

::: solution exr:fmr-digits
到$N$为止，有$\lfloor \frac N3 \rfloor$个$3$的倍数，因此上密度为$\frac13$。

有$9 \cdot 10^{2i - 1}$个$2i$位数。到$10^{2j} - 1$为止，第二个集合有
$$ \sum_{i=1}^{j} 9 \cdot 10^{2i-1} = \frac{10}{11} \big( 100^j - 1 \big) $$
个元素，其占比为$\frac{10}{11}$。当$N$依次取位数为奇数的数时，占比下降；取位数为偶数的数时，占比上升。因此占比在两端最大$10^{2j} - 1$，上密度为$\frac{10}{11}$。该集合包含每种长度的区间块，所以其上巴拿赫密度为$1$。
:::

::: solution exr:fmr-longer-blocks
这些区间是互不相交的，因为$m^3 + m^2 < (m+1)^3$。设$m^3 \le N < (m+1)^3$。则
$$ \sum_{j=1}^{m-1} (j^2 + 1) \le \lvert E \cap \{1, \dots, N\} \rvert \le \sum_{j=1}^{m} (j^2 + 1) . $$
两个总和除以$m^3$都趋近于$\frac13$，且$\frac{N}{m^3} \to 1$。因此，$E$的份额的极限是$\frac13$，且$\overline{d}(E) = \frac13$。方块提供了$d^*(E) = 1$。在@ex:fmr-blocks中，方块对第一密度来说太短了。此时它们填满了每个间隙的约三分之一。
:::

::: solution exr:fmr-density-zero
对每个$k$，满足$0 \le j < k$的$4^k + j \cdot 2^k$构成一个有$k$项的等差数列。

称它们为第$k$组。该组最大元素小于$4^k + k 2^k \le 2 \cdot 4^k$，所以下一组开始得比$2 \cdot 4^k$更晚。设$L = 2^m$。来自满足$k \ge m$的两个不同组的元素，距离至少为$2^m$。所以长度为$L$的区间至多包含其中一个。满足$k < m$的各组元素少于$m^2$个。所以$s_L \le m^2 + 1$，且$\frac{s_L}{L} \le \frac{m^2 + 1}{2^m} \to 0$。
:::

::: solution exr:fmr-base-three
设$a, b, c \in S$且$a + c = 2b$。$2b$的所有数字都是$0$或$2$。$a$和$c$的数字是$0$或$1$，所以和$a + c$中每一位数字都不大于$2$，也不会进位。因此每一位上的数字满足$a_i + c_i = 2b_i$。若$b_i = 0$，则$a_i = c_i = 0$；若$b_i = 1$，则$a_i = c_i = 1$。所以$a = b = c$。
:::

::: solution exr:fmr-finite-back
设 $\delta = d^*(E) > 0$。选择 $N$，使得每个长度为 $N$的区间中，若包含至少 $\frac{\delta}{2} N$个元素，则必含一个$k$项等差数列。这由 @cor:fmr-finite可知，因为平移不会改变结果。

设$q \ge 1$。因为$d^*(E)$是$\frac{s_L}{L}$的下确界，所以存在长度为$qN$的区间$I$，其中至少含$\delta qN$个$E$中的元素。把$I$分成$q$个长度为$N$的区间。设$p$为其中至少含$\frac\delta2 N$个$E$元素的区间个数。于是$\delta q N \le pN + q \frac\delta2 N$，因此$p \ge \frac{\delta q}{2}$。这$p$个区间各含一个由$k$项组成的$E$等差数列。当$k \ge 2$时，其公差$n$小于$N$；当$k = 1$时，取$n = 1$。因此有一个$n \le N$至少属于$\frac{\delta q}{2N}$个区间。这些区间的首项$a$是$I$中互不相同的元素。所以由$a$中满足$a, a + n, \dots, a + (k-1)n \in E$的元素组成的集合$E_n$，在$I$中至少占$\frac{\delta}{2N^2}$。

数$n$依赖于$q$。但$N$只有$n$个取值，所以有一个$q$会取到无穷多次。对这个$n$，我们得到$d^*(E_n) \ge \frac{\delta}{2N^2} > 0$。
:::

::: solution exr:fmr-van-der-waerden
设$E_1, \dots, E_r$为颜色类。对每个$N$，各类在$\{1, \dots, N\}$中的份额之和为$1$。和的上界不超过各上界的和，因此$1 \le \sum_i \overline{d}(E_i)$。某一类包含$\overline{d}(E_i) \ge \frac1r > 0$。由@eq:fmr-two-densities和@thm:fmr-szemeredi可知，该类包含每种长度的等差数列。

此外，我们还知道哪种颜色是好的：上密度为正的颜色。同一种颜色对所有长度都适用。

这并非一个新证明。@thm:fmr-compact-extension的证明使用了范德瓦尔登定理。
:::

::: solution exr:fmr-rotation
设$t \in [-\frac12, \frac12]$和$x \in [0, \delta)$。数$x + t$在$[-\frac12, 1)$中。若它在$A$模$1$下，则它也在$[0, \delta)$中，因为$\delta \le \frac12$。我们重复这一过程。所以$x, x + t, \dots, x + (k-1)t$在$A$模$1$下恰好当这些实数在$[0, \delta)$中。这留给$x$一个长度为$\delta - (k-1) \lvert t \rvert$的区间，如果该长度为正。所以
$$ m\Big( \bigcap_{j<k} (A - jt) \Big) = c_k(t) = \max\big( 0, \; \delta - (k-1) \lVert t \rVert \big) . $$
函数$c_k$在圆上连续，且$\alpha$的倍数是等分布的（@thm:erg-weyl）。因此该极限为
$$ \int_0^1 c_k(t) \, dt = 2 \int_0^{\delta/(k-1)} \big( \delta - (k-1)t \big) \, dt = \frac{\delta^2}{k-1} . $$
对弱混合映射，极限为$\delta^k$。当$k = 2$时，两者都是$\delta^2$。当$k \ge 3$时，有$\delta^{k-2} \le 2^{-(k-2)} \le \frac{1}{k-1}$，等号仅在$k = 3$且$\delta = \frac12$时成立。所以除这种情况外，旋转的极限更大。
:::

::: solution exr:fmr-more-than-half
设 $d^*(E) = \frac12 + \eta$ 与 $\eta > 0$。由于极限是下确界，对每个 $N$，存在一个长度为 $N$ 的区间 $I$，满足 $\lvert E \cap I \rvert \ge (\frac12 + \eta)N$。集合 $E - n$ 在 $I$ 中的元素个数等于集合 $E$ 在 $I + n$ 中的元素个数，且该数值与 $\lvert E \cap I \rvert$ 相差至多 $\lvert n \rvert$。若 $E \cap (E - n)$ 为空集，则
$$ N \ge \lvert E \cap I \rvert + \lvert (E - n) \cap I \rvert \ge (1 + 2\eta)N - \lvert n \rvert . $$
这对于$N > \frac{\lvert n \rvert}{2\eta}$是错误的。偶数具有$d^* = \frac12$，而对于$n = 1$，交集是空集。
:::

::: solution exr:fmr-one-is-enough
设 $M \ge 1$ 和 $q = \lceil \frac MN \rceil$。则 $q$ 个长度为 $N$ 的区间覆盖了 $\{1, \dots, M\}$。不含三项等差数列的集合中，每个集合至多有 $r_3(N)$ 个元素。所以
$$ r_3(M) \le q \, r_3(N) \le \Big( \frac MN + 1 \Big) r_3(N) , \qquad \frac{r_3(M)}{M} \le \frac{r_3(N)}{N} + \frac{r_3(N)}{M} . $$
当$M \to \infty$时，右边趋于$\frac{r_3(N)}{N} < \delta$。

当$N = 27$时，我们使用$\lceil \frac{M}{27} \rceil \le \frac{M + 26}{27}$。所以$r_3(M) \le \frac{11(M + 26)}{27}$。它小于$0.41 M$，当且仅当$11M + 286 < 11.07M$，即$M > 4085.7\ldots$。所以$M_0 = 4086$可以取。
:::

::: solution exr:fmr-squares
设$f = 1_A$，令$\sigma$为其在$\mathbb{T}$上的谱测度，于是对$n \ge 0$有$\hat\sigma(n) = \langle U^n f, f \rangle = \mu(A \cap T^{-n}A)$（@thm:kpm-herglotz）。$e^{2\pi i n x}$在$0 \le n < N$上的平均值有界于$1$；当$x = 0$时它们趋于$1$，对其他$x \in \mathbb{T}$则趋于$0$。所以$\hat\sigma(n)$的平均值趋于$\sigma(\{0\})$。由均值遍历定理，这些平均值也趋于$\lVert P f \rVert^2$，其中$P$是到不变函数上的投影。因为$1$不变，所以$\lVert Pf \rVert \ge \langle Pf, 1 \rangle = \langle f, 1 \rangle = \mu(A)$。因此$\sigma(\{0\}) \ge \mu(A)^2 > 0$。

设$q \ge 1$。我们考虑时刻$(qn)^2$和平均值
$$ \frac1N \sum_{n=0}^{N-1} \mu\big( A \cap T^{-(qn)^2}A \big) = \int \Big( \frac1N \sum_{n=0}^{N-1} e^{2\pi i q^2 n^2 x} \Big) d\sigma(x) . $$
对无理数$x$，内积趋于$0$，这由@thm:uqe-weyl-polynomial对多项式$q^2 x t^2$成立可得。对有理数$x$，数$e^{2\pi i q^2 n^2 x}$关于$n$是周期的，所以平均值趋于一个数$g_q(x)$，且$\lvert g_q(x) \rvert \le 1$。若$q^2 x$是整数，则$g_q(x) = 1$。所以由控制收敛定理，平均值趋于$\int_{\mathbb{Q}/\mathbb{Z}} g_q \, d\sigma$。

现在设$q = Q!$且$Q \to \infty$。对每个有理数$x$，$q^2 x$对一切充分大的$Q$都是整数。所以$\int_{\mathbb{Q}/\mathbb{Z}} g_q \, d\sigma \to \sigma(\mathbb{Q}/\mathbb{Z}) \ge \sigma(\{0\}) > 0$。因此对某个$q$，这些平均值有正的极限。于是$\mu(A \cap T^{-(qn)^2}A) > 0$对无穷多个$n$成立，所以对某个$n \ge 1$成立。

设$E$是满足$d^*(E) > 0$的整数集合。由@thm:fmr-correspondence，可找到$n \ge 1$及$d^*(E \cap (E - n^2)) > 0$。于是$E$中有两个元素相差一个正整数的平方。
:::

::: solution exr:fmr-syndetic
设$p(n) = \mu(A \cap T^{-n}A \cap T^{-2n}A)$和$f = \mathbb{E}[1_A \mid \mathcal{K}]$为克罗内克因子。

*紧致部分。* 设$p'(n) = \int f \cdot U^n f \cdot U^{2n} f \, d\mu \ge 0$。由@thm:fmr-compact，存在$c > 0$和$L$，使得每段$L$个连续正整数中都含有一个满足$p'(n) \ge c$的$n$。所以当$N \ge L$时，函数$p'$在任意长度为$N$的正整数区间上的平均值至少为$\frac{c}{N} \lfloor \frac NL \rfloor \ge \frac{c}{2L}$。

*差值。* 设$I_i = [M_i, M_i + N_i)$为正整数区间，且$N_i \to \infty$。我们证明$p - p'$在$I_i$上的平均值趋于$0$。为此，我们照搬@thm:fmr-roth的证明，只是把在$[0, N)$上的平均换成在$I_i$上的平均。范德科普特引理对这种平均也成立，证明相同：它只用到求和结果平移$h$位后，变化至多为$2hC$。@eq:fmr-roth-differences在$I_i$上的平均值与以前极限相同，因为均值遍历定理关于起始时刻是一致的（@eq:bkh-uniform）。所以数$\gamma_h$相同，且在$h$上的平均值不变。其余与第2部分相同。

*结论。* 假设使$p(n) > 0$成立的$n$的集合不是 adjourned 的。于是存在正整数区间$I_i$，满足$N_i \to \infty$且在其上$p = 0$。所以$p'$在$I_i$上的平均值趋于$0$。但对充分大的$i$，这些平均值至少为$\frac{c}{2L}$。矛盾。
:::

::: solution exr:fmr-skew
一个紧扩张。波 $e^{2\pi i(kx + ly)}$ 与 $k, l \in \mathbb{Z}$ 在 $L^2$ 中的张成在环面上是稠密的。函数 $e^{2\pi i kx}$ 是 $\mathcal{Y}$-可测的，且 $e^{2\pi i y}$ 由 @ex:fmr-skew-net 知是条件几乎周期的，且 $r$ 可任意大。由 @lem:fmr-ap-algebra，所有波及其线性组合都是条件几乎周期的。因此 $\mathcal{B}$ 是 $\mathcal{Y}$ 的一个紧扩张。

*无离散谱。* 设 $f = e^{2\pi i y}$。对于 $n \ne m$，函数 $U^n f$ 和 $U^m f$ 包含因子 $e^{2\pi i nx}$ 和 $e^{2\pi i mx}$，因此它们正交，且 $\lVert U^n f - U^m f \rVert = \sqrt2$。半径为 $\frac12$ 的球中至多包含一个轨道点，所以该轨道不完全有界。在 @sec:fmr-extremes 中我们看到，对于具有离散谱的系统，$L^2$ 中的所有轨道都是完全有界的。
:::

::: solution exr:fmr-product
让 $T$ 作用于 $(X, \mu)$，让 $S$ 作用于 $(Z, \nu)$。根据 @thm:wmx-forms 的第 4 部分，对于 $S$，其与遍历映射 $T$ 的乘积是遍历的。

*连接*。由Fubini定理$\mathbb{E}[f \mid \mathcal{Y}](x, z) = \int f(x, w) \, d\nu(w)$对有界函数$f$在$X \times Z$上成立。因此由@eq:edc-relative-integral
$$ \int f(x, z) \, g(x', z') \, d\lambda = \int_X \int_Z \int_Z f(x, z) \, g(x, z') \, d\nu(z) \, d\nu(z') \, d\mu(x) . $$
测度$\lambda$是具有这一性质的唯一测度。因此，$\lambda$是$\mu \times \nu \times \nu$在映射$\big( x, z, z' \big) \mapsto \big( (x, z), (x, z') \big)$下的像。这个映射是一一对应的，并将映射$T \times (S \times S)$变为$(T \times S) \times (T \times S)$。

*遍历的。* 根据@thm:wmx-forms的第3部分，$S \times S$是弱遍历的。根据第4部分，它与遍历映射$T$的乘积是遍历的。因此，$(T \times S) \times (T \times S)$对于$\lambda$是遍历的。
:::

::: solution exr:fmr-many
我们可以假设 $\delta \le 1$。由 @cor:fmr-finite可知，存在一个 $m \ge 3$，满足 $r_3(m) < \frac{\delta m}{4}$。设 $N \ge m$，设 $A \subseteq \{1, \dots, N\}$至少有 $\delta N$个元素，并设 $D = \lfloor \frac Nm \rfloor \ge \frac{N}{2m}$。

*长序列。* 设 $1 \le d \le D$，且设 $P_{a,d} = \{a, a + d, \dots, a + (m-1)d\}$ 对于 $a \in \mathbb{Z}$。$A$ 的每一个元素恰好在 $P_{a,d}$ 中出现 $m$ 次，对应 $a$ 的取值。因此 $\sum_a \lvert A \cap P_{a,d} \rvert = m \lvert A \rvert \ge \delta m N$。只有满足 $1 - (m-1)d \le a \le N$ 的 $a$ 有意义，这样的数量至多为 $N + md \le 2N$ 个。设 $G_d$ 为满足 $\lvert A \cap P_{a,d} \rvert \ge \frac{\delta m}{4}$ 的 $a$ 的个数，则
$$ \delta m N \le G_d \, m + 2N \cdot \frac{\delta m}{4} , \qquad \text{so} \qquad G_d \ge \frac{\delta N}{2} . $$

*短进展序列。* 如果 $\lvert A \cap P_{a,d} \rvert \ge \frac{\delta m}{4} > r_3(m)$，那么 $A \cap P_{a,d}$ 中包含一个三项进展序列，因为 $P_{a,d}$ 是 $\{1, \dots, m\}$ 的像。这种情况至少发生在 $D \cdot \frac{\delta N}{2} \ge \frac{\delta N^2}{4m}$ 对 $(a, d)$ 中。

我们有多少次计数“一次”？设$x, x + e, x + 2e$为$P_{a,d}$的项。则$e = id$与$1 \le i < m$，且$x = a + jd$与$0 \le j < m$。数字$i$和$j$决定$d$和$a$。因此，每一级等差数列最多被计数$m^2$次，而$A$至少包含
$$ \frac{\delta}{4 m^3} \, N^2 $$
三项等差数列。所以$c = \frac{\delta}{4m^3}$和$N_0 = m$成立。
:::

::: solution exr:fmr-commuting
*1.* 兰兰的映射 $T_j = T^{j - 1}$ 与 $j = 1, \dots, k$ 可交换，且 $T_1$ 是恒等映射。

*2.* 设$X = \{0, 1\}^{\mathbb{Z}^d}$，是一个紧致度量空间，对于$v \in \mathbb{Z}^d$，设$(T_v x)_u = x_{u + v}$。这些同胚相互交换。设$A = \{ x : x_0 = 1 \}$，并设$\omega \in X$为$E$的指示函数。存在边长为$N_i \to \infty$的立方体$Q_i$，使得$E$在$Q_i$中的比例趋于$d^*(E)$。设$\mu_i$为点质量在$T_u \omega$处的平均值，对$u \in Q_i$而言。如同@thm:fmr-correspondence的证明，存在一个子列在每个连续函数上收敛到一个概率测度$\mu$。立方体$Q_i$与$Q_i + v$最多相差$C_v N_i^{d-1}$个点。因此，对$\mu_i$而言，$f \circ T_v$与$f$的积分之差至多为$\max \lvert f \rvert \, C_v / N_i$，且每个$T_v$保持$\mu$。我们有$\mu(A) = d^*(E) > 0$。

设 $V = \{ v_1, \dots, v_k \}$。映射 $T_{v_1}, \dots, T_{v_k}$ 的定理给出一个 $n \ge 1$，使得 $W = \bigcap_j T_{v_j}^{-n}A$ 具有 $\mu(W) > 0$。集合 $W$ 是开集也是闭集，因此 $\mu(W)$ 是 $\mu_i(W)$ 的极限。这是 $u \in Q_i$ 与 $u + n v_j \in E$ 在所有 $j$ 上的共有部分。所以存在这样的 $u$，我们取 $a = u$。

*3.* 集合$V = \{ (0, 0), (1, 0), (0, 1) \}$包含一个角点。现在令$E \subseteq \mathbb{Z}$与$\delta = d^*(E) > 0$相交，并取$E' = \{ (a, b) \in \mathbb{Z}^2 : a + 2b \in E \}$。对每一个$N$，存在一个区间$[M, M + N)$，其中至少包含$\delta N$个$E$的元素。对于每一个这样的元素$e$以及每一个$b$满足$0 \le b < N$，点$(e - 2b, b)$在$E'$内且也在正方形$[M - 2N, M + N) \times [0, 3N)$中。因此，$E'$在该正方形中的占比至少为$\frac{\delta N^2}{9N^2} = \frac\delta9$，且$d^*(E') \ge \frac\delta9$成立。故$E'$包含一个角点$(a, b), (a + n, b), (a, b + n)$。三个数$a + 2b$、$a + 2b + n$和$a + 2b + 2n$都在$E$中。
:::

::: solution exr:fmr-compute
@alg:fmr-r3程序求出这些值并设定。表格显示了$N$与$r_3(N) > r_3(N - 1)$。对于其他所有$N \le 40$，其值和集合与表中最后一个$N$相同。

| $N$ | $r_3(N)$ | 一个最大的集合 |
| --- | --- | --- |
| $1$ | $1$ | $1$ |
| $2$ | $2$ | $1, 2$ |
| $4$ | $3$ | $1, 3, 4$ |
| $5$ | $4$ | $1, 2, 4, 5$ |
| $9$ | $5$ | $1, 2, 6, 8, 9$ |
| $11$ | $6$ | $1, 2, 7, 8, 10, 11$ |
| $13$ | $7$ | $1, 3, 4, 9, 10, 12, 13$ |
| $14$ | $8$ | $1, 2, 4, 5, 10, 11, 13, 14$ |
| $20$ | $9$ | $1, 3, 6, 7, 12, 14, 15, 19, 20$ |
| $24$ | $10$ | $1, 2, 6, 7, 9, 14, 18, 20, 23, 24$ |
| $26$ | $11$ | $1, 3, 4, 8, 9, 11, 16, 20, 22, 25, 26$ |
| $30$ | $12$ | $1, 3, 4, 8, 9, 11, 20, 22, 23, 27, 28, 30$ |
| $32$ | $13$ | $1, 2, 5, 7, 10, 11, 14, 22, 24, 25, 29, 31, 32$ |
| $36$ | $14$ | $1, 2, 5, 7, 10, 11, 14, 16, 24, 28, 29, 33, 35, 36$ |
| $40$ | $15$ | $1, 3, 4, 9, 10, 12, 13, 27, 28, 30, 31, 36, 37, 39, 40$ |

$N = 40$的集合由$S$中所有正元素构成，上限为$40$，其中$S$是各位数字为$0$和$1$的$3$进制数的集合。因此，$S$给出了最大的集合。$N = 13$和$N = 4$的集合也属于此类。$N = 14$的集合由$1 + S$的元素构成。
:::

::: solution exr:fmr-lean
Mathlib 在 $\{0, \dots, 8\}$ 中计数。由 $1$ 实现的翻译产生 $\{1, \dots, 9\}$，且不改变任何进展。

```lean
import Mathlib.Combinatorics.Additive.AP.Three.Defs

/-- The set `{1, 2, 4, 8, 9}`, moved down by 1. -/
theorem five_free :
    ThreeAPFree (({0, 1, 3, 7, 8} : Finset ℕ) : Set ℕ) := by
  decide

theorem r3_nine : rothNumberNat 9 = 5 := by
  decide +kernel
```

第一个定理指出，@exr:fmr-five的集合中不存在三项等差数列。第二个定理也说明，任何包含六个元素的集合都无法满足条件。数`rothNumberNat 9`是通过有限个集合的搜索定义的，因此Lean系统可以计算它。该代码经Lean 4.36.0和Mathlib验证。
:::
