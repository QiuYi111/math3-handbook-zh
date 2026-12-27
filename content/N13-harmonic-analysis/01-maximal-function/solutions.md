---
title: 答案与解法
---

## 自我检测

::: answer chk:hmx-opening
1. $Mf(5) = \frac{1}{2 \cdot 5} = \frac{1}{10}$ 和 $\widetilde{M}f(5) = \frac15$。
2. 正好是$0 < x < 1$。在$x = 0$和$x = 1$处有$f = 1$和$Mf = \frac12$。在$[0, 1]$之外有$f = 0 < Mf$。
3. 作代换$y \mapsto ry$，就把$|g|$在$B_s(x)$上的平均值变成了$|f|$在$B_{rs}(rx)$上的平均值，所以$Mg(x) = Mf(rx)$。因此$|\{Mg > \alpha\}| = r^{-n} |\{Mf > \alpha\}|$，且$\lVert g \rVert_1 = r^{-n} \lVert f \rVert_1$。$g$的界就是$f$的界，常数相同。
:::

::: answer chk:hmx-dyadic
1. $[\frac14, \frac12)$，$[0, \frac12)$，$[0, 1)$和$[0, 2)$。
2. $[0, \frac12)$把质量包含在$0$处，而不包含$\frac12$处的质量，所以$M_d^\mu f(0) = 1$。一个同时包含$\frac12$和$0$的区间包含两处质量，所以$M_d^\mu f(\frac12) = \frac{1}{1 + 3} = \frac14$。
3. 内层积分$\int_0^{g_A} \alpha^{p-2} \, d\alpha$仅在$p > 1$时为有限值。证明$\lVert g_A \rVert_p$为有限值时使用了相同的积分。
:::

::: answer chk:hmx-weak-spaces
1. $e^{-x} > \alpha$表示$x < \log \frac1\alpha$。因此，$d_f(\alpha) = \log \frac1\alpha$适用于$0 < \alpha < 1$，而$d_f(\alpha) = 0$适用于$\alpha \ge 1$。$\int_0^1 \log \frac1\alpha \, d\alpha$和$\int_0^\infty e^{-x} \, dx$都是$1$。
2. 两者皆为$c \, \mu(E)^{1/p}$，因为$d_f(\alpha) = \mu(E)$适用于$\alpha < c$，且$d_f(\alpha) = 0$适用于$\alpha \ge c$。
3. 在$(0, \frac12)$上，有$|\log x| \ge \log 2$，所以函数值至多为$\frac{1}{x \log 2}$，且它属于弱$L^1$。它不属于$L^1$，因为$-\log |\log x|$是它的原函数，且当$x \to 0$时趋于$-\infty$。
:::

::: answer chk:hmx-comparison
1. 对$k \ge 1$，$M_d f$在$[2^{k-1}, 2^k)$上等于$2^{-k}$。所以$\{M_d f > \frac18\} = [0, 4)$，其长度为$4$。在直线上有$M_c = M$，且$\{Mf > \frac12\} = (0, 1)$，其长度为$1$。该命题允许$2 \cdot 4 = 8$。
2. 第$4$代的分点是$\frac{j}{16} + \frac{1}{48} = \frac{3j + 1}{48}$。区间$[\frac{46}{48}, \frac{49}{48})$包含$[0.99, 1.01]$，其长度$\frac{1}{16} = 0.0625$至多为$0.12$。
3. 当$x < 0$时，最佳区间的右端点是$1$，且$M_+ f(x) = \frac{1}{1 - x}$。在$[0, 1)$上，函数值为$1$；当$x \ge 1$时，函数值为$0$。所以$\{M_+ f > \alpha\} = (1 - \frac1\alpha, 1)$的长度为$\frac1\alpha$，且$f$在其上的积分为$1 = \alpha \cdot \frac1\alpha$。
:::

::: answer chk:hmx-besicovitch
1. 圆周上与$x_1$的夹角不超过$60°$的点有$x_1$及其两个邻点。加上$0$处的质量，共有四个质量。
2. 可能不存在最大的球：$r$在$A_k$上的上确界不一定是$r$的某个取值。因子$\frac34$给出$r_k < \frac43 r_i$，计数就用这个界。
3. 该结论对$\mu$-几乎处处的$x$成立，而这里$x = 0$。勒贝格分解中$f(0) = 0$且$\nu_s = \nu$。公式说的是$\frac{2r}{1} \to 0$，这是对的。
:::

::: answer chk:hmx-endpoint
1. 是的。$|f| \log^+ |f| = \frac12 |x|^{-1/2} \log \frac{1}{|x|}$在$[-1, 1]$上，且它是可积的。
2. $Mw = 1$。于是@eq:hmx-weighted-weak是 N6 中的弱型界，但常数不同；而@eq:hmx-weighted-strong是$L^p$中的界。
3. $Q_j$互不相交，因此它们上的积分之和至多等于$\mathbb{R}^n$上的积分。集合$\{Mf > \alpha\}$被立方体$2Q_j$覆盖，而不被$Q_j$覆盖。权重在$Q_j$上可以是$0$，在$2Q_j$的其余部分上可以很大。
:::

::: answer chk:hmx-strong
1. $M_s 1_{[0, 1]^2}(4, \frac12) = m(4) \, m(\frac12) = \frac14$。边长为$\ell > 6$的中心方块与单位正方形的交集面积为$\min(\frac\ell2 - 3, 1)$。平均值在$\ell = 8$时最大，其值为$\frac{1}{64}$。
2. 这里$M_s = \frac25 \cdot \frac13 = \frac{2}{15} = 0.133\ldots$。这大于$\frac18$，且不大于$\frac14$。所以该点属于第一个集合，不属于第二个集合。
3. 每一步都在$L^p$上使用$M^{(i)}$的界，这需要$p > 1$。当$p = 1$时，第一步会走出$L^1$，第二步就没有输入了。
:::

::: answer chk:hmx-kernels
1. $c_2 = \frac{\Gamma(3/2)}{\pi^{3/2}} = \frac{1}{2\pi}$，所以 $P_t(x) = \frac{t}{2\pi (t^2 + |x|^2)^{3/2}}$。
2. $k$本身就是它自己的径向控制函数，其积分为$\pi$。所以$\sup_t |f * k_t| \le \pi Mf$。
3. $u(x, t) = \frac12 + \frac1\pi \arctan \frac{x}{t}$，所以对每个$t$有$u(st, t) = \frac12 + \frac1\pi \arctan s$。极限依赖于$s$，所以在$0$处不存在非切向极限。这与定理一致，因为$0$不是$f$的勒贝格点。
:::

::: answer chk:hmx-computing
1. 各对的平均值是$1$和$3$，总平均值是$2$。结果是$2, 2, 3, 6$。
2. $F_0 = 0$，$F_1 = 2$，所以开始时$T = 2$。斜率$3 - 1$为正，所以整个步骤$(0, 1)$都在集合中，且$T$保持为$2$。左边部分是$(-2, 0)$。集合$(-2, 1)$的长度为$3$，且$1 \cdot 3 = \int f$。
3. 第3步有$N - 1$次加法，每次包含一次除以2的操作。第4步有$2N - 2$次比较。
:::

## 解法

::: solution exr:hmx-two-blocks
*中心对称。*对$r \le \frac14$，$(\frac74 - r, \frac74 + r)$上的平均值是$0$。当$\frac14 \le r \le \frac34$时只有右边的块计入，平均值$\frac{r - 1/4}{2r}$增长到$\frac13$。当$\frac34 \le r \le \frac54$时两块都计入，平均值$\frac{2r - 1}{2r} = 1 - \frac{1}{2r}$增长到$\frac35$。当$\frac54 \le r \le \frac74$时平均值是$\frac{r + 1/4}{2r} = \frac12 + \frac{1}{8r}$，当$r \ge \frac74$时是$\frac1r$。两者都下降。所以最大平均值是$\frac35$，在$r = \frac54$处取得。

*非中心化。*由@eq:hmx-uncentred-line，我们需要两个单侧值中较大的一个。向右看，在$\frac14 \le h \le \frac54$时$(\frac74, \frac74 + h)$上的平均值是$1 - \frac{1}{4h}$，在此之后是$\frac1h$。所以$M_+ f(\frac74) = \frac45$。向左看，在$\frac34 \le h \le \frac74$时$(\frac74 - h, \frac74)$上的平均值是$1 - \frac{3}{4h}$，在此之后是$\frac1h$。所以$M_- f(\frac74) = \frac47$。较大的是$\frac45$。
:::

::: solution exr:hmx-root
$|x|^{-1/2} > \alpha$表示$0 < |x| < \alpha^{-2}$，因此$d_f(\alpha) = 2 \alpha^{-2}$。对每个$\alpha$，有$\alpha \, d_f(\alpha)^{1/2} = \sqrt2$，且$\lVert f \rVert_{2,\infty} = \sqrt2$。对任意有限的$p$，$f$不在$L^p(\mathbb{R})$中：函数$|x|^{-p/2}$在$0$附近积分发散（当$p \ge 2$成立）且在远离$0$时积分发散（当$p \le 2$成立）。此外，$f$无界。
:::

::: solution exr:hmx-dyadic-block
对于$x < 0$，没有二进制区间同时满足$x$且与该块相交，因此$M_d f(x) = 0$。在$[0, \frac18)$处，其值为$1$。对于$2^{k-1} \le x < 2^k$，当$k \ge -2$时，满足$x$且与该块相交的最小二进制区间是$[0, 2^k)$，因此$M_d f(x) = 2^{-3-k}$。在$\frac12$上值为$[\frac18, \frac14)$，在$\frac14$上值为$[\frac14, \frac12)$，依此类推。

因此$\{M_d f > \frac14\} = [0, \frac14)$，长度为$\frac14$。平均值大于$\frac14$的最大二进制区间是$[0, \frac14)$，其平均值为$\frac12$。它是唯一的停止立方体，其平均值已达到@eq:hmx-stopping允许的最大值。弱估计为$4 \lVert f \rVert_1 = \frac12$，是长度的两倍。
:::

::: solution exr:hmx-half-line
$0$是每一代的端点。因此，没有二进制区间同时含有半直线$(-\infty, 0)$和$[0, \infty)$上的点。对于$x < 0$，每个包含$x$的二进制区间都落在$(-\infty, 0)$内，其中$f = 0$。故$M_d f(x) = 0$。

在$\mathbb{R}^n$中，二进制立方体是二进制区间的乘积。如果$x$的某个坐标为负，则不存在包含$x$的二进制立方体与所有坐标均为$\ge 0$的集合相交。若$x$的所有坐标均为$\ge 0$，则每个包含$x$的二进制立方体都位于该集合内。因此，二进制网格将$\mathbb{R}^n$分割为$2^n$个互不相交的部分。
:::

::: solution exr:hmx-holder
对于$r > 0$和$z \in B_r(0)$，有$|f(x + z)| \le |f(y + z)| + L |x - y|^\gamma$。对$z \in B_r(0)$取平均。$|f|$在$B_r(x)$上的平均至多为$B_r(y)$上的平均加上$L |x - y|^\gamma$，因此至多为$Mf(y) + L |x - y|^\gamma$。对$r$取上确界，得到$Mf(x) \le Mf(y) + L|x - y|^\gamma$。由于$f$有界，$Mf$有限，可以减去$Mf(y)$。对于另一个符号，交换$x$和$y$。
:::

::: solution exr:hmx-kolmogorov
记$K = \lVert f \rVert_{p,\infty}$。若$\mu(E) = 0$或$K = 0$，则两边都为$0$。否则设$A = K \mu(E)^{-1/p}$。$E \cap \{|f| > \alpha\}$的测度至多为$\mu(E)$，也至多为$K^p \alpha^{-p}$。在有限测度空间$E$上，对$f$使用@eq:hmx-power，其中第一个界为$A$，第二个界为$A$：
$$ \begin{aligned} \int_E |f|^q \, d\mu &\le q \int_0^A \alpha^{q-1} \mu(E) \, d\alpha + q \int_A^\infty \alpha^{q-1-p} K^p \, d\alpha \\ &= A^q \mu(E) + \frac{q}{p - q} A^{q-p} K^p = \Big( 1 + \frac{q}{p - q} \Big) K^q \mu(E)^{1 - q/p} . \end{aligned} $$
第二个积分是有限的，因为$q < p$。该因子是$\frac{p}{p - q}$。
:::

::: solution exr:hmx-weak-complete
记$K(f) = \lVert f \rVert_{p,\infty}$。

*两个不等式。* 由@prop:hmx-kolmogorov和$q = 1$相加，得$\int_E |f| \, d\mu \le p' \mu(E)^{1/p'} K(f)$，因此$N(f) \le p' K(f)$。对于另一个不等式，令$\alpha > 0$，并令$E \subseteq \{|f| > \alpha\}$的测度为有限。若$\mu(E) > 0$，则$\alpha \mu(E) \le \int_E |f| \, d\mu \le N(f) \mu(E)^{1/p'}$，所以$\alpha \mu(E)^{1/p} \le N(f)$。由于$\mu$是σ-有限的，这样的集合$E$逐渐增大到$\{|f| > \alpha\}$。故得$K(f) \le N(f)$。证明的这一部分对每个可测的$f$都成立，只要$N(f) < \infty$，因此这样的$f$属于$L^{p,\infty}$。

*范数。* 固定$E$时，数$\int_E |f| \, d\mu$满足三角不等式，因子$c$可提出，成为$|c|$。这两个性质对上确界也成立。若$N(f) = 0$，则$K(f) = 0$，且$f = 0$几乎处处成立。

*完备性。* 设$(f_i)$是关于$N$的柯西序列。设$X_1 \subseteq X_2 \subseteq \dots$是测度有限的集合，其并为$X$。在$X_m$上有$\int_{X_m} |f_i - f_j| \, d\mu \le \mu(X_m)^{1/p'} N(f_i - f_j)$。因此$(f_i)$是$L^1(X_m)$中的柯西序列，并在其中收敛（@thm:lsp-riesz-fischer）。不同$m$对应的极限几乎处处相同，它们给出$X$上的一个函数$f$。一个子列在$X_1$上几乎处处收敛到$f$，它的一个子列在$X_2$上收敛，依此类推。对角线子列$(f_{i_l})$在$X$上几乎处处收敛到$f$。

设$\varepsilon > 0$，取$i_0$，使得对$i, j \ge i_0$有$N(f_i - f_j) \le \varepsilon$。对于$i \ge i_0$以及每个满足$0 < \mu(E) < \infty$的$E$，Fatou引理给出
$$ \mu(E)^{-1/p'} \int_E |f_i - f| \, d\mu \le \liminf_{l \to \infty} \mu(E)^{-1/p'} \int_E |f_i - f_{i_l}| \, d\mu \le \varepsilon . $$
因此$N(f_i - f) \le \varepsilon$。所以$f_i - f$在$L^{p,\infty}$中，$f$也在其中，$N(f_i - f) \to 0$也在其中。
:::

::: solution exr:hmx-log
*函数$f$。* 设$r > 1 + |x|$，考察$(x - r, x + r)$。满足$|y| < \sqrt r$的点$y$的总测度至多为$2\sqrt r$。在其他点上，$|f(y)| \ge \frac12 \log r$。因此平均至少为$\big( 1 - \frac{1}{\sqrt r} \big) \frac12 \log r$，且当$r$趋于无穷时，这个平均趋于$\infty$。

*函数$g$。* 我们有$\lVert g \rVert_1 = 2 \int_0^1 |\log y| \, dy = 2$。设$x \ne 0$。对于$r \le \frac{|x|}{2}$，$(x - r, x + r)$中的所有点$y$都满足$|y| \ge \frac{|x|}{2}$，因此$|g(y)| \le \log^+ \frac{2}{|x|}$，平均至多为这个数。对于$r > \frac{|x|}{2}$，平均至多为$\frac{2}{2r} < \frac{2}{|x|}$。因此$Mg(x) < \infty$。在$x = 0$处以及当$r < 1$时，平均为$\frac1r \int_0^r |\log y| \, dy = 1 + \log \frac1r$，当$r \to 0$时趋于$\infty$。这与弱型界一致：$Mg$几乎处处有限，而对于$f \notin L^1$，该界没有限制。
:::

::: solution exr:hmx-two-shifts
1. 设$I$是有界开区间，且$x \in I$。由@lem:hmx-shifted-grids，存在$\mathcal{D}$或$\mathcal{D}^{1/3}$中的区间$I' \supseteq I$，满足$|I'| \le 6|I|$。因此
$$ \frac{1}{|I|} \int_I |f| \, dy \le \frac{6}{|I'|} \int_{I'} |f| \, dy \le 6 \max(M_d f(x), M^{1/3} f(x)) . $$
对$I$取上确界。

2. 在两个网格中，第$0$代的端点$a$是每一代$k \ge 0$的端点。对于$\mathcal{D}$，取$a = 0$；对于$\mathcal{D}^{1/3}$，取$a = \frac13$。区间$(a - \varepsilon, a + \varepsilon)$包含$a$及其内部，所以第$k \ge 0$代中没有区间能包含它的全部。包含它的网格区间长度至少为$2$。当$\varepsilon \to 0$时，长度的商$\frac{2}{2\varepsilon}$无界。
:::

::: solution exr:hmx-dyadic-constant
$M_d f$在$[0, 1)$上等于$1$，在$[2^{k-1}, 2^k)$上等于$2^{-k}$（$k \ge 1$），在$(-\infty, 0)$上等于$0$。所以
$$ \lVert M_d f \rVert_p^p = 1 + \sum_{k=1}^\infty 2^{k-1} 2^{-kp} = 1 + \frac12 \sum_{k=1}^\infty 2^{-k(p-1)} = 1 + \frac{1}{2(2^{p-1} - 1)} . $$
由于$\lVert f \rVert_p = 1$，这个数至多为$C^p$。设$t = p - 1$，则$0 < t \le 1$。函数$2^t - 1$是凸函数，在$t = 0$和$t = 1$处都取值$t$，所以$2^t - 1 \le t$。因此$C^p \ge 1 + \frac{1}{2t} = \frac{1 + 2t}{2t}$。我们把它与$(3t)^{-p}$比较：
$$ (3t)^{1 + t} \cdot \frac{1 + 2t}{2t} = \frac{3^{1+t} (1 + 2t)}{2} \, t^t \ge \frac32 \, t^t \ge \frac32 e^{-1/e} > 1.03 . $$
这里 $t^t = e^{t \log t}$，而 $t \log t$ 的值最小为 $-\frac1e$。所以 $C^p \ge (3t)^{-p}$，且 $C \ge \frac{1}{3(p - 1)}$。
:::

::: solution exr:hmx-rising-sun
$x \in E$成立，当且仅当存在$y > x$满足$F(y) > F(x)$。函数$F$连续。因此，如果$y$对$x$成立，那么它对$x$附近的点也都成立，并且$E$是开集。因此$E$是可数个互不相交的开区间（即其连通分支）的并。由于$f \in L^1$，我们有$F(x) \to -\infty$（当$x \to \infty$时）和$F(x) \to \infty$（当$x \to -\infty$时）。设$(a, b)$为一个连通分支。

*$b$是有限的。* 假设$b = \infty$，并设$x \in (a, \infty)$。由于$F \to -\infty$，函数$F$在$[x, \infty)$上有最大值，在某点$c$处取得。之后的点都不会更高，所以$c \notin E$。但$c \ge x > a$，矛盾。

*$F(x) \le F(b)$（当$a < x < b$时）。* 设$c$是$[x, b]$上使$F$在$[x, b]$上取得最大值的最后一点。假设$c < b$。则$c \in E$，所以存在$y > c$满足$F(y) > F(c)$。这个$y$不在$[x, b]$中，所以$y > b$和$F(y) > F(c) \ge F(b)$。于是$b \in E$，而这对连通分支的端点不成立。所以$c = b$。

*$a$是有限的。* 否则，在$(-\infty, b)$上$F \le F(b)$，这与$x \to -\infty$时的$F(x) \to \infty$矛盾。

*等式。* 由连续性得$F(a) \le F(b)$。由于$a \notin E$和$b > a$，也有$F(b) \le F(a)$。所以$F(a) = F(b)$，且这等于$\int_a^b |f| \, dy = \alpha (b - a)$。对所有连通分支求和，得@eq:hmx-rising-sun。其右边至多为$\lVert f \rVert_1$，所以$E$的测度有限。
:::

::: solution exr:hmx-line-constant
1. 在所有并集相同的子族中，选一个区间最少的。假设某点$x$属于其中三个区间。取左端点最小的区间和右端点最大的区间。这两个区间都包含$x$，所以它们的并是区间，且第三个区间也被它覆盖。我们可以去掉第三个区间，而并集不变。这与所选子族矛盾。

2. 设$E = \{\widetilde{M}_\mu f > \alpha\}$。它是有界开区间$I$的并，其中$\int_I |f| \, d\mu > \alpha \mu(I) > 0$，所以它是开集。设$K \subseteq E$为紧集。这些区间中有限个覆盖$K$。由第1部分，可以假设没有点属于其中三个区间。因此它们指示函数之和至多为$2$，且
$$ \mu(K) \le \sum_I \mu(I) \le \frac1\alpha \sum_I \int_I |f| \, d\mu = \frac1\alpha \int |f| \sum_I 1_I \, d\mu \le \frac2\alpha \lVert f \rVert_{L^1(\mu)} . $$
开集$E$是递增序列的紧集的并。因此，相同的界限也适用于$\mu(E)$。该证明利用了直线的序关系，而第1.5节的例子表明，在平面上类似结论不成立。
:::

::: solution exr:hmx-plane-measure
我们把第1.5节的例子复制多次，并使各份之间的距离越来越远。对于$m \ge 1$，令$c_m = (4m, 0)$，并令$S_m$为圆上$2^m$个等距点的集合，该圆以$c_m$为圆心、半径为$1$。令$\mu$在$c_m$处以及$S_m$的每个点处有质量$4^{-m}$，对所有$m$都是如此。则$\mu(\mathbb{R}^2) = \sum_m 4^{-m}(1 + 2^m) < \infty$。

设$x \in S_m$。如该例所示，一个略大于以$c_m$和$x$为直径的闭圆盘的圆盘，包含$c_m$和$x$处的质量，而不包含其他质量。其他圆都太远。因此函数$f \ge 0$在$S_m \cup \{c_m\}$上满足$\widetilde{M}_\mu f \ge \frac12 f(c_m)$。

*没有一致常数。* 对于$f = 1_{\{c_m\}}$，范数为$4^{-m}$。对于$\alpha < \frac12$，集合$\{\widetilde{M}_\mu f > \alpha\}$的测度至少为$4^{-m}(1 + 2^m)$。弱型界给出：对每个$m$，都有$C \ge \alpha (1 + 2^m)$。

*一个函数。* 设$f(c_m) = \frac{4^m}{m^2}$对每个$m$成立，且$f = 0$其他地方成立。则$\lVert f \rVert_{L^1(\mu)} = \sum_m \frac{1}{m^2} < \infty$。对于$\alpha = \frac{4^m}{4m^2}$，集合$\{\widetilde{M}_\mu f > \alpha\}$满足$S_m \cup \{c_m\}$。因此$\alpha \, \mu\{\widetilde{M}_\mu f > \alpha\} \ge \frac{1 + 2^m}{4m^2}$，且它随着$m$趋于$\infty$。
:::

::: solution exr:hmx-llogl-converse
1. 设$Q_1, Q_2, \dots$为$f$在高度$\alpha$处的停止立方体。它们的并集是$\{M_d f > \alpha\}$。由@eq:hmx-stopping-outside知，几乎每一个满足$|f| > \alpha$的点都包含在其中之一。由@eq:hmx-stopping知，$|f|$在$Q_j$上的积分至多为$2^n \alpha |Q_j|$。所以
$$ \int_{\{|f| > \alpha\}} |f| \, dx \le \sum_j \int_{Q_j} |f| \, dx \le 2^n \alpha \sum_j |Q_j| = 2^n \alpha \, |\{M_d f > \alpha\}| . $$

2. 设$\alpha \ge 1$和$x \notin Q$。包含$x$且与$Q$相交的二进制立方体大于$Q$，所以它的测度至少为$2^n$。在其上$|f|$的平均值至多为$2^{-n} < \alpha$。因此对$\alpha \ge 1$，有$\{M_d f > \alpha\} \subseteq Q$。由Tonelli定理、第1部分及@prop:fub-layer-cake，
$$ \int_Q |f| \log^+ |f| \, dx = \int_1^\infty \frac1\alpha \int_{\{|f| > \alpha\}} |f| \, dx \, d\alpha \le 2^n \int_1^\infty |\{M_d f > \alpha\}| \, d\alpha \le 2^n \int_Q M_d f \, dx . $$
:::

::: solution exr:hmx-melas
*上方。* $Mf \le \widetilde{M}f$，所以由@eq:hmx-uncentred-line得$C \le 2$。

*下方。* 设$N \ge 2$和$0 < \varepsilon < \frac18$。设$f = \frac{1}{2\varepsilon}$在区间$(j - \varepsilon, j + \varepsilon)$上，$j = 0, \dots, N - 1$，其他地方$f = 0$。每个块的积分都是$1$，因此$\lVert f \rVert_1 = N$。

设$x \in [0, N - 1]$，设$s \le \frac12$为$x$到最近整数的距离。以$x$为中心、半径为$s + \varepsilon$的区间至少包含一个块。半径为$1 - s + \varepsilon$的区间包含紧邻$x$的两个块。如果$x$是整数，它也至少包含两个块。所以
$$ Mf(x) \ge \max\Big( \frac{1}{2(s + \varepsilon)} , \; \frac{1}{1 - s + \varepsilon} \Big) . $$
第一个数下降于$s$，第二个数上升。它们在$s = \frac{1 - \varepsilon}{3}$处相等，值为$\alpha_\varepsilon = \frac{3}{2(1 + 2\varepsilon)}$。因此$Mf \ge \alpha_\varepsilon$在$[0, N - 1]$上成立。对于$0 < s < \frac{1 - \varepsilon}{3}$，第一个边界也在$x = -s$和$x = N - 1 + s$处成立，并且在此处位于$\alpha_\varepsilon$之上。因此对于每一个$\alpha < \alpha_\varepsilon$，集合$\{Mf > \alpha\}$的长度至少为$N - 1 + \frac23 (1 - \varepsilon)$，且
$$ C \ge \frac{\alpha}{N} \Big( N - \frac13 - \frac{2\varepsilon}{3} \Big) . $$
设 $\alpha \to \alpha_\varepsilon$，然后 $\varepsilon \to 0$。这给出 $C \ge \frac32 \big( 1 - \frac{1}{3N} \big) = \frac32 - \frac{1}{2N}$ 对每个 $N$ 成立，所以 $C \ge \frac32$。

*我们引用的内容。* 梅拉斯证明了$C$是$12 C^2 - 22 C + 5 = 0$的较大根，即$\frac{11 + \sqrt{61}}{12}$[@melas2003]。他关于上界的证明较长，我们不给出该证明。
:::

::: solution exr:hmx-dimension
对于$p = \infty$，常数$1$成立。设$p < \infty$。我们可以假设$f \ge 0$是一个贝尔函数。固定一个整数$m \ge 3$，满足$\frac{m}{m-1} < p$。数$m$仅依赖于$p$。对于$n < m$，N6的界限给出有限个常数，我们取其中最大的一个。设$n \ge m$。

*球是平面的平均。* 设$\sigma_k$为$\mathbb{R}^k$中单位球面的表面测度，$|\sigma_k|$为其总质量。正交群$O(n)$是紧的，因此它有总质量为$1$的哈尔测度$d\rho$（@thm:rmk-haar），它首先是左不变的。它也是右不变的：将其从右侧平移得到总质量为$1$的左哈尔测度，而这就是同一个测度。我们把$\mathbb{R}^m$嵌入$\mathbb{R}^n$，作为由点$(y, 0)$构成的集合。对于满足$|y| = s$的$y \in \mathbb{R}^n$，积分$\int f(x - \rho y) \, d\rho$只依赖于$s$。因为如果$|y'| = s$，则有某个$\rho_0 \in O(n)$使$y' = \rho_0 y$，而该测度是不变的。现在我们也对$\mathbb{R}^n$中半径为$s$的球面上的所有点$y$积分，并交换两个积分。测度$\sigma_n$在旋转下不变（@thm:cvar-polar）。所以这个数就是$f$在$\mathbb{R}^n$中以$x$为中心、半径为$s$的球面上的平均值$A_s f(x)$。在$\mathbb{R}^m$和$\mathbb{R}^n$中使用极坐标，
$$ \int_{O(n)} \int_{\{|y| < r\}} f(x - \rho y) \, |y|^{n-m} \, dy \, d\rho = |\sigma_m| \int_0^r A_s f(x) \, s^{n-1} \, ds = \frac{|\sigma_m|}{|\sigma_n|} \int_{B_r(x)} f \, dz . $$
这里$y$遍历$\mathbb{R}^m$。权重$|y|^{n-m}$是$\mathbb{R}^n$的体积超出$\mathbb{R}^m$的体积的部分。再除以$f = 1$的同一恒等式。所以$f$在$B_r(x)$上的平均值是$\int_{O(n)} T_\rho^r f(x) \, d\rho$，其中$T_\rho^r f(x)$是$f(x - \rho y)$在$|y| < r$上、于$\mathbb{R}^m$中带权重$|y|^{n-m}$的平均值。

*一个平面。* 设$T_\rho f = \sup_{r > 0} T_\rho^r f$。积分关于$r$左连续，所以有理数$r$就足够，并且$T_\rho f(x)$是$(\rho, x)$的博雷尔函数。在$\mathbb{R}^m$的极坐标下，$T_\rho^r f(x)$是对$s < r$取$f(x - \rho y)$在半径为$\mathbb{R}^m$的球面$|y| = s$上的平均值的平均。因此它至多是这些平均值在$s$上的上确界。把$x = \rho(v, w)$写成$v \in \mathbb{R}^m$和$w \in \mathbb{R}^{n-m}$的形式。则$f(x - \rho y) = (f \circ \rho)(v - y, w)$。对固定的$w$，这个上确界是$v \mapsto (f \circ \rho)(v, w)$在$\mathbb{R}^m$上的球面极大函数。设$C$为Stein定理中关于$m$和$p$的常数。对$p$次幂先在$v$上积分，再在$w$上积分。旋转保持勒贝格测度（@prop:cvar-rotation），所以对每个$\rho$有$\lVert T_\rho f \rVert_p \le C \lVert f \rVert_p$。

*所有平面。* 我们有 $Mf \le \int_{O(n)} T_\rho f \, d\rho$。由质量 $1$ 的测度 $d\rho$ 的霍尔德不等式，得 $(Mf)^p \le \int_{O(n)} (T_\rho f)^p \, d\rho$。在 $x$ 上积分，并使用托内利定理。这得到 $\lVert Mf \rVert_p \le C \lVert f \rVert_p$，而 $C$ 仅依赖于 $m$ 和 $p$，因此仅依赖于 $p$。

*我们引用的内容。* 球形最大定理出自 Stein [@stein1976]，第10章证明了该定理。将固定维数的平面进行旋转的想法来自 [@stein1982]。
:::

::: solution exr:hmx-compute
令$f = 0$在$[-R, R]$之外。对每个$x$，以$x$为中心、半径为$|x| + R$的区间包含$(-R, R)$，所以$Mf(x) \ge \frac{\lVert f \rVert_1}{2(|x| + R)}$。当$|x| < \frac{\lVert f \rVert_1}{2\alpha} - R$时，它大于$\alpha$。因此当$\alpha$较小时有$\alpha \, |\{Mf > \alpha\}| \ge \lVert f \rVert_1 - 2R\alpha$，而$\alpha \to 0$给出$c(f) \ge 1$。在非中心情形下，对$|x| > R$，长度接近$|x| + R$的区间就够了；对$|x| \le R$，长度接近$2R$的区间就够了。因此当$\alpha$较小时，该集合的长度至少为$\frac{2 \lVert f \rVert_1}{\alpha} - 2R$，并且$\tilde{c}(f) \ge 2$。由@eq:hmx-uncentred-line可知，它等于$2$。

程序包中的函数`WeakCentered`根据$Mf$在细网格上的取值计算$c(f)$。对于$200$张在$[0, 1]$上均匀分布的、含$16$个数的随机表，最大值为$1.00$；对于$200$张长度为$64$、大约每八格就有一格不为$0$的表，最大值为$1.19$。所以随机表远达不到最佳常数。有$m$个相等单元格的表更好：

| $m$ | 2 | 5 | 10 | 20 | 40 |
| --- | --- | --- | --- | --- | --- |
| 计算得 $c(f)$ | 1.24 | 1.39 | 1.44 | 1.46 | 1.47 |
| $\frac32 - \frac{1}{2m}$ | 1.25 | 1.40 | 1.45 | 1.475 | 1.4875 |

第二行是来自@exr:hmx-melas的点质量的界。单元格的宽度是对应距离的$\frac{1}{100}$，所以它们略低于该界。它们接近$\frac32$，而不是梅拉斯的常数$1.5675$。
:::

::: solution exr:hmx-lean
Lean把$2^{-i}$写成一个整数指数的幂。我们先处理$i \le j$。然后处理$j = i + m$，其中$m$是自然数，生成$i$的端点在生成$j$的尺度下是$2^m$的倍数。如果$k 2^m \le l$和$l + 1 \le (k + 1) 2^m$，则较小的区间包含在较大的区间中。否则，公共点会给出$k 2^m < l + 1$和$l < (k + 1) 2^m$，而对整数来说，这正是未能成立的两个不等式。

```lean
import Mathlib.Algebra.Order.Archimedean.Real.Basic
import Mathlib.Algebra.Order.Field.Power
import Mathlib.Data.Int.Lemmas
import Mathlib.Order.Interval.Set.Basic
import Mathlib.Tactic

/-- The dyadic interval `[k 2^(-i), (k + 1) 2^(-i))` of generation `i`. -/
noncomputable def dy (i k : ℤ) : Set ℝ := Set.Ico (k * (2 : ℝ) ^ (-i)) ((k + 1) * (2 : ℝ) ^ (-i))

theorem dy_nested {i j : ℤ} (hij : i ≤ j) (k l : ℤ) :
    dy j l ⊆ dy i k ∨ Disjoint (dy j l) (dy i k) := by
  obtain ⟨m, rfl⟩ := Int.le.dest hij
  have hp : (0 : ℝ) < 2 ^ (-(i + m) : ℤ) := by positivity
  have h2 : (2 : ℝ) ^ (-i) = 2 ^ m * 2 ^ (-(i + m) : ℤ) := by
    rw [← zpow_natCast, ← zpow_add₀ two_ne_zero]; congr 1; ring
  by_cases h : k * 2 ^ m ≤ l ∧ l + 1 ≤ (k + 1) * 2 ^ m
  · left
    have h1 : (k : ℝ) * 2 ^ m ≤ l := by exact_mod_cast h.1
    have h3 : (l : ℝ) + 1 ≤ (k + 1) * 2 ^ m := by exact_mod_cast h.2
    apply Set.Ico_subset_Ico <;> rw [h2, ← mul_assoc] <;> gcongr
  · right
    rw [Set.disjoint_left]
    rintro x ⟨hx1, hx2⟩ ⟨hy1, hy2⟩
    rw [h2, ← mul_assoc] at hy1 hy2
    have h1 : (k : ℝ) * 2 ^ m < l + 1 := lt_of_mul_lt_mul_right (hy1.trans_lt hx2) hp.le
    have h3 : (l : ℝ) < (k + 1) * 2 ^ m := lt_of_mul_lt_mul_right (hx1.trans_lt hy2) hp.le
    exact h ⟨Int.lt_add_one_iff.mp (by exact_mod_cast h1), by exact_mod_cast h3⟩

theorem dy_nested_or_disjoint (i j k l : ℤ) :
    dy i k ⊆ dy j l ∨ dy j l ⊆ dy i k ∨ Disjoint (dy i k) (dy j l) := by
  rcases le_total i j with h | h
  · exact Or.inr ((dy_nested h k l).imp_right fun d => d.symm)
  · exact (dy_nested h l k).imp_right Or.inr
```

该代码已用 Lean 4.36.0 和 Mathlib 检查。
:::
