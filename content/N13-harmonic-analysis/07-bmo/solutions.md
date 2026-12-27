---
title: 答案与解法
---

## 检查你的理解

::: answer chk:hbm-opening
1. 平均值是$\frac r2$，平均距离是$\frac2r \int_0^{r/2} (\frac r2 - x) \, dx = \frac r4$。它在$r$上无界。
2. 对$0 < t < 1$来说，$\log x + 1 > t$也有解，即$x > e^{t-1}$。所以该测度是$e^{-1-t} + 1 - e^{t-1}$。
3. $\frac6e$。因子$3$乘以距离，常数$5$无关紧要。
:::

::: answer chk:hbm-space
1. $8 = 2^3$，所以至多为$3 \cdot 2^n$。
2. @eq:hbm-any-constant❗去掉因子$2$后的右边，是常数$c$的结果。这对最优的$c$也成立。
3. 是的。一个二分区间落在$[0, \infty)$或$(-\infty, 0)$中，所以函数在它上面是$\log |x|$或$0$。
:::

::: answer chk:hbm-john-nirenberg
1. 若$\frac{\alpha}{2e} > 1$，右边小于$1$，即对$\alpha > 2e = 5.44$。
2. 在@eq:hbm-jn-measure中取$R = R_j$。证明在立方体$R_j$中重复第一步；为此，函数$F$是$\mathcal{D}(Q)$中所有立方体的上确界。
3. 用$x = e^{-1-s}$或由$\int_0^1 \log^2 x \, dx = 2$，得均值$2 - 2 + 1 = 1$。这大于$(\frac2e)^2 = 0.541$，正如 Hölder 不等式所说。
:::

::: answer chk:hbm-singular
1. $T$是$L^2$上的有界算子，且$f 1_{Q^*} \in L^2$，因为$f$有界而$Q^*$的测度有限。
2. 条件 3 给出@eq:hbm-far-part：第 3 部分中@eq:hbm-local的收敛性，以及远区部分的界。条件 1 给出@eq:hbm-constant中的有限常数，以及第 2 部分中最后一个积分的收敛性。
3. 设$Q = [-r, r]$，则$Q^* = [-2r, 2r]$。$F_Q$的第一项是$\frac1\pi \log \frac{2r + x}{2r - x}$，第二项是$\frac1\pi \int_{2r}^\infty \big( \frac{1}{x - y} + \frac{1}{x + y} \big) \, dy = - \frac1\pi \log \frac{2r + x}{2r - x}$。所以$F_Q = 0$，而$H1$是常数的等价类。
:::

::: answer chk:hbm-sharp
1. 对$r \ne 0$，设$Q_r = \{ry : y \in Q\}$。包含$rx$的立方体是满足$x \in Q$的立方体$Q_r$，而$f$在$Q_r$上的平均振荡等于它在$Q$上的平均振荡。所以$f^\#$在$\{x \ne 0\}$上取一个值。由$\lVert f^\# \rVert_\infty = \lVert f \rVert_{\mathrm{BMO}}$，这个值是$\lVert f \rVert_{\mathrm{BMO}}$。函数$f$不在任何$L^{p_0}(\mathbb{R})$中，且@eq:hbm-fefferman-stein的右边为无穷大。
2. 在$|f_{Q_j'}| \le \alpha$中。$|f|$在$Q_j$本身上的均值大于$\alpha$，且可以接近$2^n \alpha$。那么，均值大于$2 \alpha$并不能给出$|f - f_{Q_j}|$在$R$上均值的下界。
3. 由@eq:hbm-bounded，假设在$A_2 = A_\infty = 1$下成立。所得的界是$\lVert f \rVert_p \le C \lVert f \rVert_p$，没有新内容。
:::

::: answer chk:hbm-carleson
1. 无论$a$如何都不成立。若$a \le -1$，每个帐篷的测度都是无穷大。若$a > -1$，代换$(y, t) \mapsto (ry, rt)$表明，$B_r$上方的帐篷测度为$c \, r^{n + a + 1}$。当$r$大时，这不满足至多$C r^n$。
2. 为了估计$t$在$E$上的界，需要$R_1 < \infty$；还需要$t_k \to 0$，使$E$中每一点都在某一步被去掉。
3. 不成立。设$f(x) = |x|^{-n/4}$（$|x| < 1$时），其他地方$f = 0$。那么$f \in L^2$。若该测度是 Carleson 测度，由逆定理，$f$属于 BMO，从而在每个立方体上属于$L^4$。但$\int_{|x| < 1} |x|^{-n} \, dx = \infty$。
:::

::: answer chk:hbm-paraproduct
1. $\int \psi \, dx = 0$，即 $\hat\psi(0) = 0$。
2. $\Delta_j b \cdot \Delta_{j+i} f$的频率填满$0$附近的一个球，如@fig:hbm-paraproduct右侧所示。点$\xi$位于无穷多个这样的球中，所以没有类似$5$的因子。
3. 两者都成立。由于$\operatorname{sgn} \in \mathrm{BMO}$，@thm:hbm-paraproduct给出第一个；由于$\operatorname{sgn}$有界，$\Pi_f b$有定义，@prop:hbm-product之后的估计给出第二个。
:::

::: answer chk:hbm-commutator
1. 它是$b f - b f = 0$。这个恒等式中的算子是核为$0$的卡尔德隆-齐格蒙德算子，而@eq:hbm-commutator-sharp说$0 \le \dots$，这是对的。
2. @thm:hbm-fefferman-stein要求$[b, T] f$属于某个$L^{p_0}$，其中$p_0 \le p$。当$b$有界时，这一点可由$T$的估计得到。
3. 对于$b \in \mathrm{VMO}$，在$(0, r)$上的平均振荡当$r \to 0$时趋于$0$。对于$\log |x|$，由@eq:hbm-log-scaling，它在所有$r$上都是$\frac2e$。
:::

::: answer chk:hbm-computing
1. 当$s = 2$时，两个块的平均振荡是$0$和$\frac12$。当$s = 4$时，均值是$\frac14$，平均振荡是$\frac14 (3 \cdot \frac14 + \frac34) = \frac38$。结果是$\frac12$。
2. $A_m \to \infty$。前两个格子的均值是$2 \cdot 2^{m/2}$和$2 (\sqrt2 - 1) 2^{m/2}$。它们之差的一半是$(2 - \sqrt2) \, 2^{m/2}$。所以$A_m$至少是这个数，而$f$不在$\mathrm{BMO}_d$中。
3. 在$\Pi_f b$中，因为它包含$\Delta_{<j-2} b$；在$R(b, f)$中，因为它出现在内项的乘积里。它不在$\Pi_b f$中。
:::

## 练习题

::: solution exr:hbm-half-space
我们有$f_Q = \theta$。在$Q$的份额$\theta$上，到均值的距离是$1 - \theta$；在份额$1 - \theta$上，距离是$\theta$。两者之和为$2 \theta (1 - \theta) \le \frac12$，当且仅当$\theta = \frac12$时取等号。以$0$为中心的立方体得到$\theta = \frac12$。所以$\lVert f \rVert_{\mathrm{BMO}} = \frac12$。
:::

::: solution exr:hbm-dilation
设$Q_r = \{ry : y \in Q\}$。代入$y = rx$得$g_Q = f_{Q_r}$，且$|g - g_Q|$在$Q$上的平均值等于$|f - f_{Q_r}|$在$Q_r$上的平均值。若$Q$遍历所有立方体，则$Q_r$也遍历所有立方体。在$L^p$中，有$\lVert g \rVert_p = r^{-n/p} \lVert f \rVert_p$。因此，在尺度变换下，BMO 的表现像$L^\infty$。
:::

::: solution exr:hbm-linear
在长度为$r$的区间上，均值是中心处的值，均振幅为$\frac2r \int_0^{r/2} s \, ds = \frac r4$。它没有上界，所以$f \notin \mathrm{BMO}(\mathbb{R})$。
:::

::: solution exr:hbm-bounded
设$c = \frac{a + b}{2}$。均值$m = f_Q$是这样的常数：$(f - m)^2$在$Q$上的平均值以它为最小。由柯西-施瓦茨不等式，
$$ \Big( \frac{1}{|Q|} \int_Q |f - f_Q| \, dx \Big)^2 \le \frac{1}{|Q|} \int_Q (f - f_Q)^2 \, dx \le \frac{1}{|Q|} \int_Q (f - c)^2 \, dx \le \Big( \frac{b - a}{2} \Big)^2 . $$
由$b = -a = \lVert f \rVert_\infty$可得第二个结论。对于$\operatorname{sgn}$和$Q = [-1, 1]$，均值为$0$，均值振荡为$1 = \lVert \operatorname{sgn} \rVert_\infty$。
:::

::: solution exr:hbm-absolute
如$\big| |f| - |f_Q| \big| \le |f - f_Q|$所示，@eq:hbm-any-constant对$|f|$和$c = |f_Q|$给出该界。令$f(x) = \operatorname{sgn}(x) \log |x|$。由第一部分可知，$|f| = \big| \log |x| \big|$属于 BMO。在$[-r, r]$上（$r < 1$），$f$的平均值为$0$，因为$f$是奇函数。$|f|$的平均值为$\frac1r \int_0^r \log \frac1x \, dx = 1 + \log \frac1r$，且它没有上界。
:::

::: solution exr:hbm-max
我们有 $\max(f, g) = \frac12 (f + g + |f - g|)$。由 @exr:hbm-absolute 得到 $\lVert \, |f - g| \, \rVert_{\mathrm{BMO}} \le 2 \lVert f - g \rVert_{\mathrm{BMO}} \le 2 \lVert f \rVert_{\mathrm{BMO}} + 2 \lVert g \rVert_{\mathrm{BMO}}$。三角不等式给出因子 $\frac12 (1 + 2) = \frac32$。
:::

::: solution exr:hbm-drift
设$k \ge 0$为$\log_2 \frac{\ell(R)}{\ell(Q)}$的整数部分。在每个坐标上，较短区间可以在较长区间内增长到不超过后者的任意长度。因此存在立方体$Q = Q_0 \subset Q_1 \subset \dots \subset Q_k \subseteq R$满足$\ell(Q_i) = 2^i \ell(Q)$。由@prop:hbm-equivalent的第3部分，每一步有$|f_{Q_{i-1}} - f_{Q_i}| \le 2^n \lVert f \rVert_{\mathrm{BMO}}$。当$\ell(R) < 2 \ell(Q_k)$时，从$Q_k$到$R$的最后一步有同样的界。总和为$2^n (k + 1) \lVert f \rVert_{\mathrm{BMO}}$。

设$f = \log |x|$，$R = [-1, 1]^n$，且$Q = rR$满足$r < 1$。则$f_R - f_Q = \log \frac1r = \log 2 \cdot \log_2 \frac{\ell(R)}{\ell(Q)}$。
:::

::: solution exr:hbm-complete
设$Q_0$是以$0$为中心、边长为$1$的立方体，并设$Q_N = 2^N Q_0$。设$f_1, f_2, \dots$的等价类构成柯西序列。减去常数，使得对所有$k$有$(f_k)_{Q_0} = 0$。由@eq:hbm-drift可知，$f_k - f_l$在$Q_N$上的平均值至多为$2^n N \lVert f_k - f_l \rVert_{\mathrm{BMO}}$，所以
$$ \frac{1}{|Q_N|} \int_{Q_N} |f_k - f_l| \, dx \le (1 + 2^n N) \, \lVert f_k - f_l \rVert_{\mathrm{BMO}} . $$
因此，由@thm:lsp-riesz-fischer可知，对每个$N$，$(f_k)$在$L^1(Q_N)$中收敛。不同$N$对应的极限在较小立方体上几乎处处相等。所以存在一个$f \in L^1_{\mathrm{loc}}$，对每个立方体$Q$，在$L^1(Q)$中有$f_k \to f$。

设$\varepsilon > 0$，并对$k, l \ge K$设$\lVert f_k - f_l \rVert_{\mathrm{BMO}} \le \varepsilon$。对固定立方体和$l \to \infty$，$f_k - f_l$的平均振荡趋于$f_k - f$的平均振荡。所以对$k \ge K$有$\lVert f_k - f \rVert_{\mathrm{BMO}} \le \varepsilon$。因此$f = f_K - (f_K - f) \in \mathrm{BMO}$，且$f_k \to f$。
:::

::: solution exr:hbm-growth
设$Q_0$如上一解中所述。由@eq:hbm-drift可知，对$j \ge 0$，$|f|$在$2^{j+1} Q_0$上的平均值至多为$|f_{Q_0}| + (1 + 2^n (j + 1)) \lVert f \rVert_{\mathrm{BMO}} \le C (j + 1)$。在$2^{j+1} Q_0 \setminus 2^j Q_0$上，有$|x| \ge 2^{j-1}$。所以有$(1 + |x|)^n \ge 2^{(j-1)n}$，且有$\log(2 + |x|) \ge c \, (j + 1)$，其中$c > 0$。该集合上的积分至多为
$$ C (j + 1) \, 2^{(j+1)n} \cdot 2^{-(j-1)n} (c (j + 1))^{-s} = C' (j + 1)^{1-s} , $$
且关于$j$的求和在下述条件下收敛：$s > 2$。在$Q_0$上的积分有限，因为$f$是局部可积的。

设 $s = 2$ 和 $f = \log |x|$。对于 $|x| \ge 2$，我们有 $1 + |x| \le 2|x|$ 和 $\log(2 + |x|) \le \log |x|^2 = 2 \log |x|$。因此，对 $|x| \ge 2$ 的积分至少为 $c \int_2^\infty \frac{dr}{r \log r} = \infty$。

对于$f = |x|^a$，当$a > 0$和$s = 3$时，积分是无穷大。所以$f \notin \mathrm{BMO}$。
:::

::: solution exr:hbm-polynomial
把$P(x) = c \prod_{i=1}^d (x - z_i)$写成复零点的形式。则$\log |P| = \log |c| + \sum_i \log |x - z_i|$，因此只需估计$z = \alpha + i \beta$时$\log |x - z|$的半范数。平移使$\alpha = 0$成立。当$\beta = 0$时，函数是$\log |x|$。当$\beta \ne 0$时，缩放$x \mapsto \beta x$给出$\log |\beta| + \log |x - i|$。所以可取$z = i$，并且
$$ \log |x - i| = \tfrac12 \log (1 + x^2) = \max(\log |x|, 0) + g(x) , \qquad 0 \le g(x) \le \tfrac12 \log 2 . $$
当$|x| \le 1$时，有$g = \frac12 \log (1 + x^2)$；当$|x| > 1$时，有$g = \frac12 \log (1 + x^{-2})$。由@eq:hbm-lipschitz取$\varphi(s) = \max(\operatorname{Re} s, 0)$，第一项的半范数至多为$2 \lVert \log |x| \, \rVert_{\mathrm{BMO}}$。由@exr:hbm-bounded，$g$的半范数至多为$\frac14 \log 2$。把$d$个界相加。
:::

::: solution exr:hbm-distance
*第一部分.* 假设对某个有界$g$有$\lVert f - g \rVert_{\mathrm{BMO}} < \frac{1}{2^n e \, c}$。由@cor:hbm-lp-norms的第2部分，$e^{c|f - g|}$在每个立方体上可积。若半范数为$0$，则$f - g$为常数，此时也成立。由$e^{c|f|} \le e^{c \lVert g \rVert_\infty} e^{c|f - g|}$可知，函数$e^{c|f|}$在每个立方体上可积。这是矛盾。

*第二部分.* 在$0$附近有$e^{c|f|} = |x|^{-c}$，而在远离$0$的地方，该函数在有界集上有界。因此它在每个立方体上可积，当且仅当$c < n$（@prop:cvar-power-integrable）。第一部分取$c = n$说明，每个有界函数在 BMO 中与$\log |x|$的距离至少为$\frac{1}{2^n e n}$。所以$\log |x|$不在$L^\infty$的闭包中。

Garnett 和 Jones 证明了每个$f \in \mathrm{BMO}$的逆命题。设$c_0$为满足以下条件的$c$的上确界：$e^{c|f - f_Q|}$在所有立方体上的平均值有一致上界。则$f$到$L^\infty$的距离至多为常数乘以$\frac{1}{c_0}$[@garnettjones1978]。
:::

::: solution exr:hbm-dyadic
*第一部分.* 一个二进制区间位于$[0, \infty)$中或位于$(-\infty, 0)$中。第一种情形，区间上$f = \log |x|$；第二种情形，区间上$f = 0$。因此它的平均振荡至多为$\lVert \log |x| \, \rVert_{\mathrm{BMO}}$。由@eq:hbm-cut得$f \notin \mathrm{BMO}$。

*第二部分.* 设$Q$为一个立方体。由@lem:hmx-shifted-grids可知存在$\tau$和$Q' \in \mathcal{D}^\tau$，满足$Q \subseteq Q'$和$\ell(Q') \le 6 \ell(Q)$。所以
$$ \frac{1}{|Q|} \int_Q |f - f_{Q'}| \, dx \le \frac{|Q'|}{|Q|} \cdot \frac{1}{|Q'|} \int_{Q'} |f - f_{Q'}| \, dx \le 6^n \lVert f \rVert_\tau . $$
现在使用@eq:hbm-any-constant。因此，若$2^n$个网格上的半范数都有限，则$f$属于 BMO。
:::

::: solution exr:hbm-commutator-converse
设$h \in L^1(\mathbb{R})$在有界集外等于$0$。由@cor:hht-pointwise的第2部分，对$h$和$yh$，如同@eq:hbm-commutator-x中那样，对几乎每个$x$有$x \, Hh(x) - H(yh)(x) = \frac1\pi \int h \, dy$。我们把它用于$h = 1_I$和$h = b 1_I$。对几乎每个$x \in I$，
$$ x \, S(1_I) - S(y 1_I) = b(x) \big( x \, H1_I - H(y 1_I) \big) - \big( x \, H(b 1_I) - H(y b 1_I) \big) = \frac1\pi \Big( b(x) \, \ell - \int_I b \, dy \Big) . $$
这是@eq:hbm-converse。

在$I$上我们积分绝对值。由柯西-施瓦茨不等式及$S$的界
$$ \frac\ell\pi \int_I |b - b_I| \, dx \le \lVert x 1_I \rVert_2 \, \lVert S(1_I) \rVert_2 + \ell^{1/2} \lVert S(y 1_I) \rVert_2 \le 2 B_0 \ell^{1/2} \Big( \frac{\ell^3}{12} \Big)^{1/2} = \frac{B_0 \ell^2}{\sqrt3} . $$
所以，在$I$上的平均振荡至多为$\frac{\pi}{\sqrt3} B_0$。对中心不同的区间，我们平移$b$。算子$H$与平移交换，所以平移后的函数仍满足同一$B_0$下的假设。
:::

::: solution exr:hbm-maximal
由于$Mf = M|f|$且$\lVert \, |f| \, \rVert_{\mathrm{BMO}} \le 2 \lVert f \rVert_{\mathrm{BMO}}$，可不妨设$f \ge 0$。若$B \subseteq B'$是球或立方体，则由@prop:hbm-equivalent的第2部分得$|f_B - f_{B'}| \le C \frac{|B'|}{|B|} \lVert f \rVert_{\mathrm{BMO}}$。

*有限值.* 设$r \ge 1$和$x \in \mathbb{R}^n$。由于$B_r(x) \subseteq B_{r + |x - x_0|}(x_0)$，$f$在$B_r(x)$上的平均值至多为$(1 + |x - x_0|)^n Mf(x_0)$。现在设$R > 0$和$|x| < R$。当$r < 1$时，平均值至多为$M(f 1_{B_{R+1}(0)})(x)$；由弱型估计@thm:ldiff-maximal-inequality，对几乎每个这样的$x$，该值有限。所以几乎处处有$Mf < \infty$。

现在设$Q$为立方体，$\ell = \ell(Q)$，$c = \inf_Q Mf < \infty$。设$M_1 f$为半径$r \le \ell$上的上确界，$M_2 f$为$r > \ell$上的上确界。所以$Mf = \max(M_1 f, M_2 f)$。

*大球.* 设$x, x' \in Q$和$r > \ell$。则$B_r(x) \subseteq B_{r + \sqrt n \ell}(x')$，且测度之商至多为$(1 + \sqrt n)^n$。所以$B_r(x)$上的平均值至多为$Mf(x') + C \lVert f \rVert_{\mathrm{BMO}}$。因此$M_2 f(x) \le c + C \lVert f \rVert_{\mathrm{BMO}}$。

*小球.* 设$g = (f - f_{3Q}) 1_{3Q}$。当$r \le \ell$且$x \in Q$时，有$B_r(x) \subseteq 3Q$，所以$M_1 f(x) \le f_{3Q} + Mg(x)$。对每个$x' \in Q$，立方体$3Q$都在$B_{2 \sqrt n \ell}(x')$内。所以$f_{3Q} \le Mf(x') + C \lVert f \rVert_{\mathrm{BMO}}$，且$f_{3Q} \le c + C \lVert f \rVert_{\mathrm{BMO}}$。

合起来，在$Q$上有$c \le Mf \le c + C \lVert f \rVert_{\mathrm{BMO}} + Mg$。由@prop:ldiff-maximal-lp和@cor:hbm-lp-norms，取$p = 2$，
$$ \frac{1}{|Q|} \int_Q |Mf - c| \, dx \le C \lVert f \rVert_{\mathrm{BMO}} + C' |Q|^{-1/2} \lVert g \rVert_2 \le C'' \lVert f \rVert_{\mathrm{BMO}} . $$
所以$Mf$是局部可积的，而@eq:hbm-any-constant得出了该结论。
:::

::: solution exr:hbm-compact-converse
设$S$是$[b, H]$在$L^2(\mathbb{R})$上的扩展，设$z_k$是$I_k$的中心且
$$ f_k = |I_k|^{-1/2} 1_{I_k} , \qquad g_k(y) = \frac{y - z_k}{|I_k|} \, f_k(y) . $$
然后$\lVert f_k \rVert_2 = 1$和$\lVert g_k \rVert_2 = \frac{1}{\sqrt{12}}$。经过平移后，@eq:hbm-converse对$I_k$成立，其中$x - z_k$和$y - z_k$分别代替$x$和$y$。我们把它除以$|I_k|$。所以在$I_k$上
$$ |b - b_{I_k}| \le \pi |I_k|^{1/2} \big( \tfrac12 |S f_k| + |S g_k| \big) . $$
柯西-施瓦茨不等式给出均值振荡的估计
$$ \frac{1}{|I_k|} \int_{I_k} |b - b_{I_k}| \, dx \le \pi \big( \tfrac12 \lVert S f_k \rVert_2 + \lVert S g_k \rVert_2 \big) . $$

我们证明$f_k$和$g_k$弱收敛到$0$。设$\varphi \in L^2(\mathbb{R})$。若$|I_k| \to 0$，或若长度有界的区间趋于无穷远，则$|\langle f_k, \varphi \rangle| \le \lVert \varphi 1_{I_k} \rVert_2 \to 0$。在第一种情况下，这是因为$|\varphi|^2$的积分具有绝对连续性；在第二种情况下，这是因为当$R \to \infty$时，该积分在$(-R, R)$之外的部分趋于$0$。若$|I_k| \to \infty$，则对$\varphi \in L^1 \cap L^2$中的$|\langle f_k, \varphi \rangle| \le |I_k|^{-1/2} \lVert \varphi \rVert_1 \to 0$成立。这类函数在$L^2$和$\lVert f_k \rVert_2 = 1$中是稠密的，因此对所有$\varphi$，极限为$0$。当$|g_k| \le f_k$时，同样的证明适用于$g_k$。

紧算子把弱收敛序列映为范数收敛序列（@prop:fred-weak-to-norm）。因此$\lVert S f_k \rVert_2 \to 0$和$\lVert S g_k \rVert_2 \to 0$，再由平均振荡的最后估计得出结论。
:::

::: solution exr:hbm-small-cubes
*从小立方体到近似。* 设$g$一致连续。在边长$\ell(Q) \le a$的立方体上，其平均振荡至多为$\sup \{ |g(x) - g(y)| : |x - y| \le \sqrt n \, a \}$，且当$a \to 0$时，它趋于$0$。因此$\eta(a) \le \lVert f - g \rVert_{\mathrm{BMO}} + o(1)$。选取与$f$接近的$g$。

*从小立方体到近似。* 设$\varphi \ge 0$在$C_c^\infty$中，且$0$在$[-\frac12, \frac12]^n$外，积分为$1$。设$\varphi_\varepsilon(x) = \varepsilon^{-n} \varphi(\frac x\varepsilon)$和$f_\varepsilon = f * \varphi_\varepsilon$。该函数属于BMO，因为它是$f$的平移的平均，且其半范数至多为$\lVert f \rVert_{\mathrm{BMO}}$。设$P$是以$x$为中心、边长为$\varepsilon$的立方体。当$\int \nabla \varphi_\varepsilon = 0$时，
$$ |\nabla f_\varepsilon(x)| = \Big| \int_P \nabla \varphi_\varepsilon(x - y) \, (f(y) - f_P) \, dy \Big| \le \frac C\varepsilon \lVert f \rVert_{\mathrm{BMO}} . $$
所以$f_\varepsilon$是一致连续的。我们证明$\lVert f - f_\varepsilon \rVert_{\mathrm{BMO}} \le C \eta(3 \varepsilon)$。

设$\ell(Q) \le \varepsilon$。$f_\varepsilon$在$Q$上的平均振荡，至多是$f$在各个$Q$的平移上的平均振荡的上确界。所以$f - f_\varepsilon$在$Q$上的平均振荡至多为$2 \eta(\varepsilon)$。

设$\ell(Q) > \varepsilon$。用边长为$\varepsilon$的立方体$P_i$覆盖$Q$，这些立方体在几乎处处不相交，且总体积不超过$2^n |Q|$。对于$x \in P_i$，$f$在$f_\varepsilon(x)$中的取值来自$3 P_i$，所以
$$ |f_\varepsilon(x) - f_{3P_i}| \le \int \varphi_\varepsilon(x - y) \, |f(y) - f_{3P_i}| \, dy \le \frac{C}{|3P_i|} \int_{3 P_i} |f - f_{3P_i}| \, dy \le C \eta(3 \varepsilon) . $$
$|f - f_{3P_i}|$在$P_i$上的平均值至多为$3^n \eta(3 \varepsilon)$。因此，$|f - f_\varepsilon|$在$P_i$上的积分至多为$C \eta(3 \varepsilon) |P_i|$。对$i$求和表明，$|f - f_\varepsilon|$在$Q$上的平均值至多为$2^n C \eta(3 \varepsilon)$。现在使用@eq:hbm-any-constant与$c = 0$。
:::

::: solution exr:hbm-compute-levels
对于随机值的一种选法（见`TestHilbertLevels`），程序求出二进制半范数$0.8377$以及

| $\alpha$ | $1$ | $2$ | $3$ | $4$ |
|---|---|---|---|---|
| $\lvert Hf \rvert > \alpha$的份额 | $0.2605$ | $0.0549$ | $0.0113$ | $0.0023$ |

取$A = 0.8377$时，界@eq:hbm-john-nirenberg仅在$\alpha > 2eA = 4.554$时低于$1$，所以它对这些$\alpha$毫无说明。长度$1$的每一步把份额除以几乎$5$。原因见@eq:hbm-sgn。在点$a$处，$Hf$在$f$上发生大小为$2$的跳跃时，除符号外，它表现得像$\frac2\pi \log |x - a|$加一个有界函数。所以当$|x - a| < c e^{-\pi \alpha / 2}$时，$|Hf| > \alpha$。每一步有一个因子$e^{-\pi/2} = 0.208$。
:::

::: solution exr:hbm-lean
证明是@prop:hbm-equivalent的第一部分。

```lean
import Mathlib.MeasureTheory.Integral.Average

open MeasureTheory

theorem osc_le {α : Type*} [MeasurableSpace α] {μ : Measure α} [IsFiniteMeasure μ]
    {f : α → ℝ} (hf : Integrable f μ) (c : ℝ) :
    ∫ x, |f x - ⨍ y, f y ∂μ| ∂μ ≤ 2 * ∫ x, |f x - c| ∂μ := by
  set m := ⨍ y, f y ∂μ with hm
  have e : μ.real Set.univ * (c - m) = ∫ x, (c - f x) ∂μ := by
    have h := measure_smul_average μ f
    rw [integral_sub (integrable_const c) hf, integral_const, ← h]
    simp only [smul_eq_mul, mul_sub, hm]
  have h1 : μ.real Set.univ * |c - m| ≤ ∫ x, |f x - c| ∂μ := by
    calc μ.real Set.univ * |c - m| = |∫ x, (c - f x) ∂μ| := by
          rw [← e, abs_mul, abs_of_nonneg measureReal_nonneg]
      _ ≤ ∫ x, |c - f x| ∂μ := abs_integral_le_integral_abs
      _ = ∫ x, |f x - c| ∂μ := by simp_rw [abs_sub_comm c]
  have hc : Integrable (fun x => |f x - c|) μ := (hf.sub (integrable_const c)).abs
  calc ∫ x, |f x - m| ∂μ ≤ ∫ x, (|f x - c| + |c - m|) ∂μ :=
        integral_mono (hf.sub (integrable_const m)).abs (hc.add (integrable_const _))
          fun x => abs_sub_le (f x) c m
    _ = ∫ x, |f x - c| ∂μ + μ.real Set.univ * |c - m| := by
        rw [integral_add hc (integrable_const _), integral_const, smul_eq_mul]
    _ ≤ 2 * ∫ x, |f x - c| ∂μ := by linarith
```

$\mu \ne 0$的条件不需要。对$\mu = 0$，两边都是$0$。

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
