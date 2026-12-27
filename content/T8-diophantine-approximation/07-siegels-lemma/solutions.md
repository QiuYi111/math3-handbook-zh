---
title: 答案与解法
---

## 自我检测

::: answer chk:dsie-opening
1. 误差是$\frac{29}{23} - \sqrt[3]{2} = 9.485 \cdot 10^{-4}$，且$\log(1/(9.485 \cdot 10^{-4}))/\log 23 = 2.22$。
2. $\frac9{s+1} + s$的值在$s = 0, 1, 2, 3$中分别为$9$、$5.5$、$5$和$5.25$，且从$s = 3$开始递增。因此$s = 2$取得最小值。五个指数为$9$、$5.5$、$5$、$\sqrt{18} = 4.243\ldots$和$2$。
3. 你需要常数$c(\alpha)$。一个解满足$q < c(\alpha)^{-1/(\tau - n)}$，对每个这样的$q$，检验$p$中靠近$q\alpha$的整数。
:::

::: answer chk:dsie-siegel
1. 行$(6, 10, 15)$的长度是$\sqrt{361} = 19$，$6$、$10$和$15$的最大公约数是$D = 1$，所以余体积是$19$。对于$6x + 10y = 0$，它是$\sqrt{136}/2 = \sqrt{34}$，即基向量$(5, -3)$的长度。
2. 对于$r = 1, 2, 3, 4$，有$\frac{2^r}{V_r} = 1$、$\frac4\pi$、$\frac6\pi$和$\frac{32}{\pi^2}$。所以由$r = 4$得$c(5) = \frac{32}{\pi^2} = 3.242\ldots$。
3. 若秩小于$M$，则所有子式都为$0$，于是$D$没有定义，且$\det(AA^{\mathsf T}) = 0$。此时核的维数大于$N - M$。必须先去掉相关的行。
:::

::: answer chk:dsie-index
1. 对于$d = (1, 1)$，两项的权重均为$3$，因此指数为$3$。对于$d = (2, 1)$，权重分别为$\frac22 + 1 = 2$和$3$，因此指数为$2$。
2. 在$(1, 2)$处，多项式等于其自身的泰勒展开，其中一项位于$(2, 5)$，因此索引为$\frac24 + \frac5{10} = 1$。在$(1, 1)$处，因子$(y - 2)^5$的值为$-1$，因此出现项$-(x - 1)^2$，索引为$\frac24 = \frac12$。
3. 设$\operatorname{ind}P < \operatorname{ind}Q$。重量$\operatorname{ind}P$的系数$P$不为零，而同一位置的重量$Q$的系数为零。因此$P + Q$中重量$\operatorname{ind}P$的系数不为零，且$\operatorname{ind}(P + Q) \leq \operatorname{ind}P$。规则 1 给出另一个不等式。
:::

::: answer chk:dsie-polynomial
1. $k = \lfloor 2 \cdot \frac65 \cdot 10\rfloor = 24$。未知数有$2 \cdot 25 = 50$个，方程有$4 \cdot 10 = 40$个。指数是$M/(N - M) = 40/10 = 4$。
2. 这一对是$P_0 = f^m$、$P_1 = 0$。它不含$y$，所以是一元次数为$nm$的多项式，又回到了刘维尔指数。在证明中，它因$P_0$和$P_1$相关而被性质 4 排除。
3. 由$P_0 = g_0 + g_1x$和$P_1 = h_0 + h_1x$可知需要$g_0 + (g_1 - h_0)\alpha - h_1\alpha^2 = 0$。因此有$g_0 = h_1 = 0$和$g_1 = h_0$，且最多相差一个因子$P = x - y$。
:::

::: answer chk:dsie-wronskian
1. $W = (x^4 + 4x)6x^2 - (4x^3 + 4)(2x^3 + 2) = -2x^6 + 8x^3 - 8 = -2(x^3 - 2)^2$.
2. 在高斯引理中：$q_1x - p_1$是本原的当且仅当$p_1$和$q_1$没有公因数。否则$(q_1x - p_1)^t$不一定整除$W$于$\mathbb{Z}[x]$中。
3. 然后 $\frac{3\log c}{\log q_1} \leq \frac1{10}$，所以 $j \leq 1 + 10 = 11$。
:::

::: answer chk:dsie-thue
1. 数字$\delta$、$c$和$Q_0$仅依赖于$\alpha$和$\varepsilon$。数字$m$同时依赖于$q_1$和$q_2$。
2. 然后 $\varepsilon = 0$，且 $m$ 的系数是 $\frac{n\delta}2 + (\tau - 1)\theta + \gamma > 0$。因此当 $m$ 足够大时，$E$ 的上界不为负，不存在矛盾。
3. $\tau = 3.5$ 和 $m_0 = \lfloor 14\rfloor + 1 = 15$。
:::

::: answer chk:dsie-ineffective
1. 检验能找出满足$q < Q_0$的解。还可能有满足$q \geq Q_0$的解，但证明只能把它们限制在$q_1^{m_0}$以内，其中$q_1$未知。
2. 由@lem:dsie-gap，下一个满足$q' > \frac12 \cdot 1000^2 = 500000$。
3. 是的，这个数$c(\alpha)$是由$n$、$H(f)$和$\lvert\alpha\rvert$计算得出的。
:::

::: answer chk:dsie-more
1. $\tau > \frac93 + 2 = 5$.
2. $V_2(t)$是两条直角边为$t$的三角形的面积，因此$V_2(t) = \frac{t^2}2$。同样地，$V_3(t) = \frac{t^3}6$是立方体一个角的体积。
3. 我们需要$\frac{400}{12m} < \frac13$，也就是$m > 100$。所以$m \geq 101$。
:::

## 练习题

::: solution exr:dsie-exponents-four
刘维尔给出$4$，图厄给出$3$。$\frac4{s+1} + s$在$s = 0, 1, 2, 3$时的值分别为$4$、$3$、$\frac{10}3$和$4$，因此西格尔的最小值是$3$，且只有$s = 1$取到该值。戴森的指数是$\sqrt8 = 2.828\ldots$，罗特的指数是$2$。
:::

::: solution exr:dsie-one-equation
向量$b_1 = (1, -2, 1)$和$b_2 = (3, 1, -2)$是解。它们的数量积为$b_1 \cdot b_1 = 6$、$b_2 \cdot b_2 = 14$和$b_1 \cdot b_2 = -1$，因此$\det(B^{\mathsf T}B) = 84 - 1 = 83$。另一方面，行$(3, 5, 7)$有$\det(AA^{\mathsf T}) = 9 + 25 + 49 = 83$，且$D = 1$。所以@eq:dsie-covolume给出$\operatorname{covol}(\Lambda)^2 = 83$。由$b_1, b_2$张成的格点落在$\Lambda$中，且余体积相同，因此它在$\Lambda$中的指数为$1$，而$b_1, b_2$是一组基。
:::

::: solution exr:dsie-index-two-terms
这个多项式在$(0, 0)$处的泰勒展开就是它本身。项$x^2y$的权重是$\frac22 + \frac14 = \frac54$，项$xy^3$的权重是$\frac12 + \frac34 = \frac54$。因此指数是$\frac54$，且这两项都取到它。
:::

::: solution exr:dsie-liouville-constant
这里$n = 3$，且$f = x^3 - 2$，所以$H(f) = 2$，且
$$ c(\sqrt[3]{2}) = \frac1{9 \cdot 2 \cdot (1 + \sqrt[3]{2})^2} = \frac1{91.93\ldots} = 0.010878\ldots $$
对于$\frac11$，我们得到$1^3 \cdot 0.259921 = 0.2599$；对于$\frac54$，我们得到$64 \cdot 0.0099210 = 0.6349$。两者都远大于$c(\sqrt[3]{2})$。刘维尔证明中的常数与真实值相差很远。
:::

::: solution exr:dsie-cross-product
设$w = (a, b, c)/g$。它是分量没有公因数的整数向量，而$\Lambda$是满足$w \cdot x = 0$的$x \in \mathbb{Z}^3$的集合。映射$x \mapsto w \cdot x$把$\mathbb{Z}^3$映满$\mathbb{Z}$，因为$w$各分量的最大公约数为$1$，其核为$\Lambda$。因此$\mathbb{Z}^3/\Lambda \cong \mathbb{Z}$是自由的，且$\Lambda$的秩为$2$。

设$u, v$为$\Lambda$的一个基。由于$\mathbb{Z}^3/\Lambda$是秩为$1$的自由模，存在$z \in \mathbb{Z}^3$，使得$u, v, z$是$\mathbb{Z}^3$的一个基。因此$\det(u, v, z) = \pm1$。向量$u \times v$与$u$和$v$正交，所以它是$\lambda w$的倍数。它具有整数分量，且$w$没有公因数，故$\lambda \in \mathbb{Z}$。然后
$$ \pm1 = \det(u, v, z) = (u \times v) \cdot z = \lambda\,(w \cdot z) . $$
所以 $\lambda = \pm1$。$\Lambda$的余体积是$u$与$v$构成的平行四边形的面积，即 $\lvert u \times v\rvert = \lvert w\rvert = \sqrt{a^2 + b^2 + c^2}/g$。

这与@prop:dsie-kernel-lattice一致：$(a\ b\ c)$的余子式为$a$、$b$和$c$，因此$D = g$。
:::

::: solution exr:dsie-index-power
@prop:dsie-index-rules的规则2以及对$r$归纳，得到$\operatorname{ind}(P^r) = r\operatorname{ind}P$。多项式$x^3 - y^2$在$(0, 0)$处的展开就是它本身。对于$d = (3, 2)$，两项的权重都是$1$，所以它的指数为$1$，五次幂的指数为$5$。对于$d = (1, 1)$，两项的权重分别为$3$和$2$，所以指数为$2$，而其幂的指数为$10$。
:::

::: solution exr:dsie-index-derivative
写出$X = x - \alpha$和$Y = y - \alpha$。由于$P(x, \alpha) = (x - \alpha)^2(2x + \alpha)$和$2x + \alpha = 2X + 3\alpha$，@eq:dsie-split给出
$$ P = 3\alpha X^2 + 2X^3 - Y(3\alpha^2 + 6\alpha X + 3X^2) . $$
取$d = (2, 1)$时，$X^2$、$X^3$、$Y$、$XY$和$X^2Y$的权重分别为$1$、$\frac32$、$1$、$\frac32$和$2$。因此$\operatorname{ind}P = 1$。接着$\partial_{10}P = 6x^2 - 6xy = 6x(x - y)$，且
$$ 6x(x - y) = (6\alpha + 6X)(X - Y) = 6\alpha X - 6\alpha Y + 6X^2 - 6XY . $$
$6\alpha X$项的权重为$\frac12$，因此$\operatorname{ind}\partial_{10}P = \frac12$。规则3给出$\operatorname{ind}\partial_{10}P \geq 1 - \frac12 = \frac12$，此处为等式。
:::

::: solution exr:dsie-degree-five
这里$n = 5$，并且$k = \lfloor\frac52 \cdot \frac65 \cdot 10\rfloor = 30$。未知数有$2 \cdot 31 = 62$个，方程有$5 \cdot 10 = 50$个。西格尔引理中的指数是$50/12 = \frac{25}6$。
:::

::: solution exr:dsie-determinant-family
由$P_0 = 2t(x^3 + 1) + 6sx$和$P_1 = 3tx^2 + s(x^3 + 4)$得$P_0' = 6tx^2 + 6s$和$P_1' = 6tx + 3sx^2$。展开$P_0P_1' - P_0'P_1$。次数为$5$的项相消，且
$$ W = -6t^2x^4 + 12s^2x^3 + 12t^2x - 24s^2 = -6(x^3 - 2)(t^2x - 2s^2) . $$
当$s = 0$且$t = 1$时，这就是@ex:dsie-determinant的$W$。

对固定的$y$，设$R(x) = P(x, y)$。若$R$和$R'$在$x_0$处为零，则$W(x_0) = R(x_0)P_1'(x_0) - R'(x_0)P_1(x_0) = 0$，如同@lem:dsie-nonvanishing的证明中那样。因子$x^3 - 2$没有有理零点。因此对于$t = 0$、$s \neq 0$，不存在这样的分数；对于$t \neq 0$，唯一的候选是$x_0 = 2s^2/t^2$。取$u = (s/t)^3$可得$P_1(x_0) = 4s(2u + 1)(u + 1)$，且$2u + 1 \neq 0$，因为$s/t$是有理数。若$s = 0$或$s = -t$，则$P_1(x_0) = 0$，且$P_0(x_0)$为$2t$或$6t$。所以对每个$y$，都有$R(x_0) \neq 0$，答案同样是"没有"。其他情况下都有$P_1(x_0) \neq 0$。取$y = P_0(x_0)/P_1(x_0)$。则$R(x_0) = 0$且$R'(x_0) = -W(x_0)/P_1(x_0) = 0$，所以两者在$(x_0, y)$处都为零。
:::

::: solution exr:dsie-gap-five-halves
由@lem:dsie-gap取$\tau = \frac52$，得到$q' > \frac12q^{3/2}$。两个有相同$q$的解将满足$q > \frac12q^{3/2}$，即$q < 4$。因此大于$4$时，分母互不相同。

令$u = \log q - 2\log 2$。则
$$ \log q' - 2\log 2 > \tfrac32\log q - 3\log 2 = \tfrac32 u , $$
所以 $u' > \frac32u$。设 $10 \leq q_1 < \dots < q_r \leq 10^6$ 为分母。则 $u_1 \geq \log 2.5$ 和 $u_r \leq \log 250000$，所以
$$ \Bigl(\frac32\Bigr)^{r-1} < \frac{\log 250000}{\log 2.5} = 13.56\ldots $$
由此得到$r - 1 \leq 6$。分母在$10$到$10^6$之间的解至多有$7$个。
:::

::: solution exr:dsie-cubic
若$y = 0$，则$x^3 = m$，且至多只有一个$x$。若$(x, y)$是$m$的解，则$(-x, -y)$是$-m$的解。因此只要证明：对每个$m$，满足$y > 0$的解只有有限个。

设$y > 0$和$\alpha = \sqrt[3]{2}$。由@eq:dsie-near-asymptote得$\lvert\alpha - x/y\rvert < \lvert m\rvert/y^3$。设$g$为$x$与$y$的最大公约数，且$p = x/g$、$q = y/g$。取$\tau = \frac{11}4 = \frac32 + 1 + \frac14$。若$y \geq \lvert m\rvert^4$，则$\lvert m\rvert \leq y^{1/4}$且
$$ \left\lvert\alpha - \frac pq\right\rvert < \frac{\lvert m\rvert}{y^3} \leq \frac1{y^{11/4}} \leq \frac1{q^{11/4}} . $$
由@thm:dsie-thue与$\varepsilon = \frac14$可知，这样的分数$p/q$是有限的。对每一个这样的分数$g^3(p^3 - 2q^3) = m$，且$p^3 - 2q^3 \neq 0$，因为$\alpha$是无理数。所以$g^3$整除$m$，这样的$g$也是有限的。满足$0 < y < \lvert m\rvert^4$的解的数量也是有限的，因为$x^3 = m + 2y^3$确定了$x$。
:::

::: solution exr:dsie-degree-two
对于$n = 2$，指数是$\tau = 2 + \varepsilon > n$。利奥维尔界给出$c(\alpha)q^{-2} \leq \lvert\alpha - p/q\rvert < q^{-2-\varepsilon}$，所以$q^\varepsilon < 1/c(\alpha)$，且解的个数是有限的。

设$\alpha = a/b$是有理数，写成最简分数，且$b \geq 1$。证明在@prop:dsie-thue-polynomial的性质4处失效。取$P_0 = a$、$P_1 = b$时有$P_0 - \alpha P_1 = 0$，因此$u - v\alpha$可以取$0$，于是$W = 0$。有理数有更好的界：当$p/q \neq a/b$时，整数$aq - bp$不为零，因此$\lvert\alpha - p/q\rvert \geq 1/(bq)$。于是@eq:dsie-tau满足$p/q \neq \alpha$的解都有$q^{\tau - 1} < b$。因此对每个$\tau > 1$，解只有有限个。当$\tau \leq 1$且$\alpha$不是整数时，有无穷多个解：取大素数$q$，令$p$为$q\alpha$的整数部分，且$\lvert\alpha - p/q\rvert < 1/q \leq q^{-\tau}$。当$\alpha$是整数且$\tau < 1$时，取$p = q\alpha + 1$，且$\lvert\alpha - p/q\rvert = 1/q < q^{-\tau}$（当$q \geq 2$时）。当$\alpha$是整数且$\tau = 1$时，唯一的解是$\alpha$。
:::

::: solution exr:dsie-quadratic
若$p/q \leq 0$或$p/q \geq \sqrt2 + 1$，则$\lvert\sqrt2 - p/q\rvert \geq 1$，该界成立。否则$0 < p/q < \sqrt2 + 1$。整数$p^2 - 2q^2$不为零，所以
$$ \left\lvert\sqrt2 - \frac pq\right\rvert = \frac{\lvert p^2 - 2q^2\rvert}{q^2(\sqrt2 + p/q)} \geq \frac1{q^2(\sqrt2 + p/q)} > \frac1{(2\sqrt2 + 1)q^2} . $$
这个常数是$1/(2\sqrt2 + 1) = 0.2612\ldots$，而@eq:dsie-liouville给出$c(\sqrt2) = 1/(8(1 + \sqrt2)) = 0.0517\ldots$，因此这里的界限好五倍。指数$2$无法降低：由@prop:cfr-dirichlet可知，存在无穷多个$p/q$满足$\lvert\sqrt2 - p/q\rvert < q^{-2}$，且对于$\tau < 2$和每一个$c > 0$，当$q$充分大时，有$q^{-2} < cq^{-\tau}$。
:::

::: solution exr:dsie-siegel-thue
令$g(s) = \frac n{s+1} + s$，其中$0 \leq s \leq n - 1$。图厄的指数是$g(1)$。简单计算得到
$$ g(s) - g(1) = (s - 1)\Bigl(1 - \frac n{2(s + 1)}\Bigr) . $$
当$s = 0$时，这是$\frac n2 - 1 > 0$。当$s \geq 2$时，第一个因子为正，第二个因子至少为$1 - \frac n6$，因为$s + 1 \geq 3$。因此当$3 \leq n \leq 6$时，所有差值都至少为$0$，最小值为$g(1)$。当$n \geq 7$时，允许取$s = 2$，且$g(2) - g(1) = 1 - \frac n6 < 0$。因此西格尔的指数更小。
:::

::: solution exr:dsie-quadratic-siegel
设$\sigma_1, \sigma_2$为$K$的两个实嵌入，因此$\operatorname{house}(x) = \max(\lvert\sigma_1x\rvert, \lvert\sigma_2x\rvert)$。

*格点*。设$\omega_1, \omega_2$是$\mathcal{O}_K$在$\mathbb{Z}$上的一组基。映射$x \mapsto (\sigma_1x, \sigma_2x)$把$\mathcal{O}_K$映为$\mathbb{R}^2$中的格点，其基矩阵为$(\sigma_i\omega_j)$。该矩阵行列式的平方是$d_K$，因此余体积为$d_K^{1/2}$。所以$\mathcal{O}_K^N$是$\mathbb{R}^{2N}$中余体积为$d_K^{N/2}$的格点$L$。

盒中的许多点。设$X > 0$和$B = [0, X)^{2N}$。设$F$为$L$的一个基本域。$\mathbb{R}^{2N}$中的每一个点恰好属于一个集合$F + \lambda$，且满足$\lambda \in L$。因此
$$ \int_F\#\bigl(L \cap (B + t)\bigr)\,dt = \operatorname{vol}(B) = X^{2N} . $$
所以存在一个$t$，包含$\#(L \cap (B + t)) \geq X^{2N}/d_K^{N/2}$。这个集合中的两个点$x, x'$对所有$j$都有$\operatorname{house}(x_j - x_j') < X$。

*少数值。* 设 $L_i(x) = \sum_ja_{ij}x_j$。对于 $x$ 属于 $B + t$ 的情形，数 $\sigma_kL_i(x) = \sum_j\sigma_k(a_{ij})\sigma_k(x_j)$ 位于长度至多为 $NAX$ 的区间内。设 $X \geq 1/(NA)$。将每个这样的区间切成 $\lceil NAX\rceil \leq 2NAX$ 个半开部分，每部分长度至多为 $1$。那么，$2M$ 个数 $\sigma_kL_i(x)$ 就落入至多 $(2NAX)^{2M}$ 个格子中。

*解法。* 设 $X > X_0 = d_K^{N/(4(N-M))}(2NA)^{M/(N-M)}$。则 $X \geq 1/(NA)$，且 $X^{2N}/d_K^{N/2} > (2NAX)^{2M}$。因此存在两个不同的点 $x, x'$ 在同一个单元格内。设 $z = x - x'$。则 $\lvert\sigma_kL_i(z)\rvert < 1$ 对于 $k = 1, 2$ 成立。范数 $\sigma_1L_i(z)\,\sigma_2L_i(z)$ 是一个绝对值小于 $1$ 的整数，所以它等于 $0$，且 $L_i(z) = 0$。因此 $z \neq 0$ 是一个解，其满足 $\operatorname{house}(z_j) < X$。

*极限*。所有非零解中，所有$\operatorname{house}(z_j) \leq X_0 + 1$都是$L$的有限个点。每一个$X$满足$X_0 < X \leq X_0 + 1$，对应一个这样的解，且具有$\operatorname{house}(z_j) < X$。其中有一个解出现在$X$任意接近$X_0$时，因此它有$\operatorname{house}(z_j) \leq X_0$。
:::

::: solution exr:dsie-loglog
设 $q_0 = \max(2, 2^{2/(\tau - 2)})$。对于满足 $q < q_0$的解，数值 $p$位于一个长度为 $2q^{1-\tau} \leq 2$的开区间内。因此，对每个 $q$至多有两个，全部至多有 $2q_0$个。

现在取具有$q \geq q_0$的解。其中两个解具有相同的$q$，则会因@lem:dsie-gap而产生$q^{\tau - 2} < 2$，所以$q < q_0$。因此它们的分母$q_1 < q_2 < \dots$互不相同。对于$q \geq q_0$，我们有$q^{\tau/2 - 1} \geq 2$，所以
$$ q_{i+1} > \tfrac12q_i^{\tau-1} \geq q_i^{\tau/2} . $$
所以 $\log q_i \geq (\frac\tau2)^{i-1}\log q_1 \geq (\frac\tau2)^{i-1}\log 2$。如果 $q_r \leq N$，那么 $(\frac\tau2)^{r-1} \leq \log_2N$，并且
$$ r \leq 1 + \frac{\log\log_2N}{\log(\tau/2)} . $$
最后 $\log\log_2N = \log\log N - \log\log 2 \leq \log\log N + 0.37$，以及 $\log\log N > 0$ 对于 $N \geq 4$。因此我们可以取 $c_2 = 1/\log(\tau/2)$ 和 $c_1 = 2q_0 + 1 + 0.37c_2$。
:::

::: hint exr:dsie-siegel-exponent
求未知数个数$(s + 1)(k + 1)$和方程个数$nm$。值的分母是$q_1^{k-j}q_2^s$。取$q_1^m \leq q_2 < q_1^{m+1}$，如@prop:dsie-two-solutions所示。
:::

::: solution exr:dsie-siegel-exponent
令$\tau = \frac n{s+1} + s + \varepsilon$与$0 < \varepsilon \leq 1$，并遵循@sec:dsie-thue。

*多项式。* 设$P_0, \dots, P_s$的次数至多为$k$。条件$\partial_{j0}P(\alpha, \alpha) = 0$对$j < m$给出$nm$个关于$(s + 1)(k + 1)$个未知数的线性方程，如@sec:dsie-polynomial所示。幂$\alpha^{i-j+h}$的指数至多为$k + s$，因此乘以$a_n^{k+s}$后，@lem:dsie-powers可将系数有界地限制在$C_1^{k+s}$之内。选取$k$中最小的值，满足$(s + 1)(k + 1) > (1 + \delta)nm$。则$N - M > \delta nm$成立，且@lem:dgsc-siegel给出系数至多为$c^m$，其中$c$仅依赖于$\alpha$、$s$和$\delta$。此外，$k \leq (1 + \delta)\frac{nm}{s+1}$成立。

*上界。* 在$y$处展开至$\alpha$：$P(x, y) = P(x, \alpha) + \sum_{h \geq 1}\partial_{0h}P(x, \alpha)(y - \alpha)^h$。第一部分在$\alpha$处有阶数为$m$的零点。@lem:dsie-upper的证明给出一个常数$C$，使得
$$ \lvert\partial_{j0}P(x, y)\rvert \leq C^m\bigl(\lvert x - \alpha\rvert^{m-j} + \lvert y - \alpha\rvert\bigr) \qquad (\lvert x - \alpha\rvert, \lvert y - \alpha\rvert \leq 1) . $$

*下界。* 多项式 $\partial_{j0}P$ 在 $x$ 中次数至多为 $k - j$，在 $y$ 中次数至多为 $s$。因此，在 $(p_1/q_1, p_2/q_2)$ 处非零值 $u$ 具有 $\lvert u\rvert \geq q_1^{-(k-j)}q_2^{-s}$。

*选择项。* 取$q_1$较大，$q_2 \geq q_1^{m_0}$和$q_1^m \leq q_2 < q_1^{m+1}$，并让$j \leq s + \theta m$为假设的顺序。设$\gamma = \log(2C)/\log q_1$。如同@prop:dsie-two-solutions
$$ 1 \leq q_1^{k-j}q_2^s\lvert u\rvert < q_1^E, \qquad E = k - j + s(m + 1) + \gamma m - \tau(m - j) . $$
由$k \leq (1 + \delta)\frac{nm}{s+1}$和$j \leq s + \theta m$可得
$$ E \leq \Bigl(\frac{\delta n}{s+1} - \varepsilon + (\tau - 1)\theta + \gamma\Bigr)m + \tau s + s . $$
选择 $\delta$与$\frac{\delta n}{s+1} \leq \frac\varepsilon4$，然后选取 $q_1$足够大，使得 $(\tau - 1)\theta + \gamma \leq \frac\varepsilon4$和$s + \theta m \leq m$成立，并且再取 $m_0 > 2(\tau + 1)s/\varepsilon$。接着得到 $E < 0$，矛盾。因此，一个大的解界定了所有其他解，而@thm:dsie-thue的证明给出了有限个解。
:::

::: solution exr:dsie-lean
单项式$c \neq 0$的支持是集合$\{s\}$，含有一个元素的集合的下确界就是该元素的值。

```lean
import Mathlib.Algebra.MvPolynomial.Basic
import Mathlib.Order.WithBot

open MvPolynomial

noncomputable def ind (d₁ d₂ : ℚ) (P : MvPolynomial (Fin 2) ℚ) : WithTop ℚ :=
  P.support.inf fun s => ((s 0 / d₁ + s 1 / d₂ : ℚ) : WithTop ℚ)

example (d₁ d₂ c : ℚ) (hc : c ≠ 0) (s : Fin 2 →₀ ℕ) :
    ind d₁ d₂ (monomial s c) = ((s 0 / d₁ + s 1 / d₂ : ℚ) : WithTop ℚ) := by
  simp [ind, support_monomial, hc]
```

相同的定义给出$\operatorname{ind}0 = \top$，由`simp [ind]`得，如@def:dsie-index所示。
:::
