---
title: 答案与解法
---

## 自我检测

::: answer chk:geon-opening
1. 这个理想中的范数都是$3$的倍数。方程$a^2 + 5b^2 = 3$无解，因此$3$不会发生。元素$1 + \sqrt{-5}$的范数是$6$，这是可能的最小值。
2. $\alpha \neq 0$在$\mathfrak{a}$中具有$\operatorname{N}(\alpha) \leq \frac4\pi\operatorname{N}\mathfrak{a} = 1.27\ldots \cdot \operatorname{N}\mathfrak{a}$。商是一个正整数，因此它是$1$，且$\alpha$生成$\mathfrak{a}$。所以$\mathbb{Z}[i]$的每一个理想都是主理想。
3. 两个圆盘的重叠会产生两点之差。只有当集合对差封闭时，这个差才属于该集合。点为$(a + \frac12, b + \frac12)$、坐标$a, b$为整数的点，每个单位正方形各有一个，且它们的差属于$\mathbb{Z}^2$。
:::

::: answer chk:geon-lattices
1. 不对。行列式是$1 \cdot 4 - 2 \cdot 3 = -2$，因此它们生成的格的余体积是$2$，在$\mathbb{Z}^2$中的索引是$2$。
2. 由于 $(0, 1) = 2(\frac12, \frac12) - (1, 0)$，向量 $(1, 0)$ 和 $(\frac12, \frac12)$ 生成 $\Gamma$。它们线性无关，因此 $\Gamma$ 是一个晶格，其共体积为 $\frac12$。
3. 由@thm:geon-discrete与$n = 1$可知，它们构成$\{0\}$，而群为$a > 0$与$\mathbb{Z}a$。
:::

::: answer chk:geon-minkowski
1. 该定理需要$\pi r^2 > 4$，所以$r > 2/\sqrt\pi = 1.12\ldots$。事实上，一个闭圆盘需要$r \geq 1$。
2. 不对。它上面的整数点会满足$(x, y) \neq 0$，且$y = x\sqrt2$，而$\sqrt2$是无理数。这并不矛盾，因为该线段的面积是$0$。
3. 由@lem:geon-blichfeldt可知，存在不同的$x, y \in S$，满足$x - y \in \Lambda$。平移$S - y$包含$0$和$x - y$。
:::

::: answer chk:geon-first-uses
1. 我们有 $5^2 = 25 \equiv -1 \pmod{13}$。具有 $x = 2$ 和 $y = 10 - 13 = -3$ 的点在格点上，且 $4 + 9 = 13$。
2. 则$-1$不是模$p$的平方，因此不存在$u$。这个结论也是错误的，因为两个平方数之和永远不是模$4$的$3$。
3. 可能的答案是$q = 2$，$p_1 = 3$，误差为$\lvert 2\sqrt2 - 3 \rvert = 0.17\ldots$，以及$q = 5$，$p_1 = 7$，误差为$\lvert 5\sqrt2 - 7 \rvert = 0.07\ldots$。两者都小于$\frac15$。
:::

::: answer chk:geon-embedding
1. $j_K(a + bi) = (a, b)$，其中$r_1 = 0$且$r_2 = 1$。$(2 + i)$的范数为$5$，且$d_K = -4$，因此余体积为$\frac12 \cdot 2 \cdot 5 = 5$。
2. 它们是$\frac12\sqrt3$和$\sqrt5$。
3. $1$的五次方根除了$1$外都不是实数，因此$r_1 = 0$和$r_2 = 2$。余体积是$\frac14\sqrt{125} = 2.79\ldots$。
:::

::: answer chk:geon-bodies
1. 该引理得出$2 \cdot \frac\pi2 \cdot \frac{t^3}{6} = \frac{\pi t^3}{6}$。每个圆锥的底面积为$\pi(t/2)^2$，高为$t$，因此两个圆锥的体积为$2 \cdot \frac13 \cdot \frac{\pi t^2}{4} \cdot t$，两者相同。
2. 体积是$2t^2$，余体积是$\sqrt{40}$。所以$t^2 = 2\sqrt{40}$且$t = 3.55\ldots$。对于$\alpha = a + b\sqrt{10}$，两个绝对值之和是$2\max(\lvert a \rvert, \lvert b \rvert\sqrt{10})$。所以$b = 0$且$\lvert a \rvert \leq 1$，元素为$0, 1, -1$。
3. 这里 $r_2 = 0$，所以我们需要 $c_1c_2 \geq \sqrt8$，而 $c_2 = 0.2829$就足够了。一个例子是 $\alpha = 3 + 2\sqrt2 = 5.82\ldots$与其共轭 $3 - 2\sqrt2 = 0.17\ldots$。
:::

::: answer chk:geon-bound
1. $M_K$是$\frac4\pi = 1.27\ldots$，$\sqrt2 = 1.41\ldots$和$\frac2\pi\sqrt7 = 1.68\ldots$。它们都小于$2$。因此，每个非零理想$\mathfrak{a}$都包含一个范数为$\pm\operatorname{N}\mathfrak{a}$的元素，从而它是主理想。
2. 设$v = 2$且$w = 1 + \sqrt{-5}$，其范数分别为$4$和$6$。商为$\operatorname{Re}(v\bar w)/\operatorname{N}(v) = \frac24$，因此$q = 1$，且$w$变为$-1 + \sqrt{-5}$，范数不变。现在的商是$-\frac12$，且$q = 0$。所以$2$是最短元素，其范数为$4 = 2 \cdot 2$。该理想不是主理想。
3. 由@eq:geon-lower与$n = 3$可知，当$r_2 = 0$时该界限为$(\frac{27}{6})^2 = 20.25$，当$r_2 = 1$时为$\frac{\pi^2}{16} \cdot 20.25 = 12.49\ldots$。判别式是整数，且当$r_2 = 0$时为正。
:::

::: answer chk:geon-hermite
1. 我们需要$\pi^n \leq 400$。由于$\pi^5 = 306.0\ldots$且$\pi^6 = 961.3\ldots$，只有$n \leq 5$是可能的。
2. 一个在$\mathbb{Q}$外的元素可能位于$\mathbb{Q}$与$K$之间的某个较小域中。证明需要$\alpha$有$n$个不同的共轭。
3. 对于复数嵌入$\sigma_1$，值$\lvert\sigma_1(\alpha)\rvert > 1$也在$\bar\sigma_1$处出现，因此$\sigma_1(\alpha)$可能是实数。域$\mathbb{Q}(\zeta_5)$包含$\mathbb{Q}(\sqrt5)$。数$\alpha = \frac12(1 + \sqrt5)$取值为$1.61\ldots$和$-0.61\ldots$，每个值各对应一对嵌入。
:::

## 练习题

::: solution exr:geon-covolume
行列式是$4 \cdot 3 - 1 \cdot 1 = 11$，因此余体积是$11$。我们有$(5, 4) = (4, 1) + (1, 3)$和$(-3, 2) = -(4, 1) + (1, 3)$。基变换的行列式是$1 \cdot 1 - 1 \cdot (-1) = 2$。因此这两个向量都在格中，但它们不是一组基。它们生成一个指数为$2$的子格。其余体积是$5 \cdot 2 + 4 \cdot 3 = 22$。
:::

::: solution exr:geon-rotated-square
旋转后的正方形是凸且对称的，其面积为$9 > 4 = 2^2\operatorname{covol}(\mathbb{Z}^2)$。因此@thm:geon-minkowski适用。
:::

::: solution exr:geon-163
$M_K = \frac4\pi \cdot \frac12 \cdot \sqrt{163} = 8.127\ldots$，所以$k \leq 8$。由@prop:idfn-class-bound的证明得$\operatorname{N}(\alpha) \leq \sqrt{163/3} \cdot \operatorname{N}\mathfrak{a} = 7.37\ldots \cdot \operatorname{N}\mathfrak{a}$，所以$k \leq 7$。
:::

::: solution exr:geon-congruence
映射$\mathbb{Z}^2 \to \mathbb{Z}/7\mathbb{Z}$，$(x, y) \mapsto x - 3y$，是满同态，其核就是这些点。因此指数是$7$。由@prop:geon-index知，它们构成余体积为$7$的格。向量$(7, 0)$和$(3, 1)$都在其中。它们的行列式是$7$，因此它们生成指数为$7/7 = 1$的子格，从而构成一组基。
:::

::: solution exr:geon-bases
假设$B\mathbb{Z}^n = B'\mathbb{Z}^n$。矩阵$B'$的每一列都在$B\mathbb{Z}^n$中，因此$B' = BU$，其中$U$是整数矩阵。同理$B = B'U'$，其中$U'$的元素为整数。于是$B = BUU'$，且$B$可逆，所以$UU' = I$。矩阵$U$和$U'$的行列式是整数，乘积为$1$，所以$\det U = \pm1$。

反过来，设$B' = BU$，其中$U$的元素为整数且$\det U = \pm1$。由伴随矩阵的公式可知，$U^{-1}$的元素都是整数。所以$U\mathbb{Z}^n \subseteq \mathbb{Z}^n$和$U^{-1}\mathbb{Z}^n \subseteq \mathbb{Z}^n$，从而$U\mathbb{Z}^n = \mathbb{Z}^n$且$B'\mathbb{Z}^n = BU\mathbb{Z}^n = B\mathbb{Z}^n$。

如果$B$和$B'$是同一个格的基，那么$\lvert\det B'\rvert = \lvert\det B\rvert\lvert\det U\rvert = \lvert\det B\rvert$。
:::

::: solution exr:geon-index
设$\Lambda = B\mathbb{Z}^n$，且设$\Lambda'$的指数为$m$。对$\lambda \in \Lambda$，元素$m\lambda$在阶为$m$的群$\Lambda/\Lambda'$中是$0$，因此$m\Lambda \subseteq \Lambda'$。所以$\Lambda'$生成$\mathbb{R}^n$。作为$\Lambda$的子群，它是离散的。由@thm:geon-discrete知，它是格。设$B'$是$\Lambda'$的一组基的矩阵。由于$\Lambda' \subseteq \Lambda$，我们有$B' = BA$，其中$A$是整数矩阵且$\det A \neq 0$。映射$x \mapsto Bx$是从$\mathbb{Z}^n$到$\Lambda$的同构，它把$A\mathbb{Z}^n$映射到$\Lambda'$。因此$m$是$A\mathbb{Z}^n$在$\mathbb{Z}^n$中的指数。这是$A$的列生成的子群，即转置矩阵的行。由@prop:fab-index-det得$m = \lvert\det A\rvert$。所以
$$ \operatorname{covol}(\Lambda') = \lvert\det B'\rvert = \lvert\det A\rvert\lvert\det B\rvert = m\operatorname{covol}(\Lambda) . $$
若$\Lambda' \subseteq \Lambda$是两个格，则同样有$B' = BA$，其中$\det A \neq 0$，且指数$\lvert\det A\rvert$有限。
:::

::: solution exr:geon-compact
设$C$紧致、凸且对称，并满足$v(C) \geq 2^n\operatorname{covol}(\Lambda)$。对$k \geq 1$，令$C_k = (1 + \frac1k)C$。该集合有界、凸且对称，并且$v(C_k) = (1 + \frac1k)^nv(C) > 2^n\operatorname{covol}(\Lambda)$。由定理知，存在$\lambda_k \neq 0$属于$C_k \cap \Lambda$。所有$\lambda_k$都在有界集合$2C$中，因为$C$包含$0$且是凸的。所以它们只有有限个取值，其中某个值$\lambda$在无穷多个$k$处出现。对这些$k$，点$\lambda/(1 + \frac1k)$属于$C$。这些点趋于$\lambda$，而$C$是闭集，所以$\lambda \in C$。
:::

::: solution exr:geon-x2-2y2
由$-2$（T1，@thm:qres-supplements）的规则，存在整数$u$，使$u^2 \equiv -2 \pmod p$。满足$x \equiv uy \pmod p$的点$(x, y) \in \mathbb{Z}^2$构成一个余体积为$p$的格。对这些点，有$x^2 + 2y^2 \equiv (u^2 + 2)y^2 \equiv 0 \pmod p$。集合$x^2 + 2y^2 < 2p$是半轴为$\sqrt{2p}$和$\sqrt p$的椭圆内部，所以面积为$\pi\sqrt2\,p = 4.44\ldots p > 4p$。它凸且对称，所以包含$0$以外的格点。在这个点处，$x^2 + 2y^2$是介于$0$和$2p$之间的$p$的倍数，所以它是$p$。
:::

::: solution exr:geon-real-quadratic
这里$n = 2$且$r_2 = 0$，所以@eq:geon-lower给出$\lvert d_K \rvert \geq (\frac{4}{2})^2 = 4$。判别式为正，因为它的符号是$(-1)^{r_2}$。由@thm:nrmd-stickelberger，它模$4$为$0$或$1$，所以它是$4$，或至少为$5$。由@eq:nrmd-quadratic，值$4$将需要$K = \mathbb{Q}(\sqrt1) = \mathbb{Q}$，而这个域不是二次域。所以$d_K \geq 5$。域$\mathbb{Q}(\sqrt5)$有$d_K = 5$。
:::

::: solution exr:geon-short-plane
设$r^2 = 4\operatorname{covol}(\Lambda)/\pi$。闭圆盘$\lvert x \rvert \leq r$是紧致、凸且对称的，面积为$\pi r^2 = 4\operatorname{covol}(\Lambda)$。由@cor:geon-compact知，它包含向量$v \neq 0$，其$\Lambda$。所以$\lvert v \rvert^2 \leq \frac4\pi\operatorname{covol}(\Lambda)$，其中$\frac4\pi = 1.27\ldots$。A7 的引理给出$\frac2{\sqrt3} = 1.15\ldots$，这一结果更好。由@exr:geon-dense，这个常数是最好的。
:::

::: solution exr:geon-linear-forms
设$A = (a_{ij})$，于是$L(x) = Ax$的分量为$L_i(x)$。对$0 < \varepsilon \leq 1$，考虑由所有满足$\lvert L_1(x) \rvert < (1 + \varepsilon)c_1$且对$i \geq 2$有$\lvert L_i(x) \rvert < c_i$的$x \in \mathbb{R}^n$组成的集合$C_\varepsilon$。它是$A^{-1}$下以$0$为中心的开盒的像，所以有界、凸且对称，其体积为
$$ \frac{1}{\lvert D \rvert}\,2(1 + \varepsilon)c_1 \cdot 2c_2 \cdots 2c_n \geq 2^n(1 + \varepsilon) > 2^n = 2^n\operatorname{covol}(\mathbb{Z}^n) . $$
由@thm:geon-minkowski知，它包含某个$x_\varepsilon \in \mathbb{Z}^n$，满足$x_\varepsilon \neq 0$。所有这些点都在有界集合$C_1$中。所以对$\varepsilon = 1, \frac12, \frac13, \dots$，某点$x$出现无穷多次。它对$i \geq 2$满足$\lvert L_i(x) \rvert < c_i$，对任意小的$\varepsilon$满足$\lvert L_1(x) \rvert < (1 + \varepsilon)c_1$。所以$\lvert L_1(x) \rvert \leq c_1$。
:::

::: solution exr:geon-volume
记$V_{r_1,r_2}(t)$为$B_{r_1,r_2}(t)$的体积。该体有体积，因为它有界且凸。归纳从一维开始。体$B_{1,0}(t)$是长度为$2t$的区间$[-t, t]$，且$2^1t^1/1! = 2t$。体$B_{0,1}(t)$是面积为$\frac{\pi t^2}{4}$的圆盘$\lvert z \rvert \leq t/2$，且$\frac\pi2 \cdot \frac{t^2}{2!}$也相同。

设公式对$(r_1, r_2)$在$n = r_1 + 2r_2$时成立，并设$F = 2^{r_1}(\frac\pi2)^{r_2}$。对新实坐标$x$，对在区域上取$1$、在区域外取$0$的函数使用迭代积分（N2，@thm:fubini-box）。固定满足$\lvert x \rvert \leq t$的$x$时，其余坐标遍历$B_{r_1,r_2}(t - \lvert x \rvert)$。当$\lvert x \rvert = t$时，这是点$0$，体积为$0$。所以
$$ V_{r_1+1,r_2}(t) = \int_{-t}^{t} F\,\frac{(t - \lvert x \rvert)^n}{n!}\,dx = 2F\int_0^t \frac{(t - x)^n}{n!}\,dx = 2F\,\frac{t^{n+1}}{(n+1)!} . $$
对新复坐标$z = x + iy$，我们在圆盘$\lvert z \rvert \leq t/2$上积分。函数$F(t - 2\lvert z \rvert)^n/n!$作为$z$的函数在该处连续，且极坐标（N2，@thm:polar-integral）给出
$$ V_{r_1,r_2+1}(t) = \int_0^{t/2} F\,\frac{(t - 2\rho)^n}{n!}\,2\pi\rho\,d\rho = \frac\pi2 F\int_0^t \frac{(t - s)^n}{n!}\,s\,ds , $$
其中$s = 2\rho$，所以$2\pi\rho\,d\rho = \frac\pi2s\,ds$。分部积分给出
$$ \int_0^t \frac{(t - s)^n}{n!}\,s\,ds = \Bigl[ -\frac{(t - s)^{n+1}}{(n+1)!}\,s \Bigr]_0^t + \int_0^t \frac{(t - s)^{n+1}}{(n+1)!}\,ds = \frac{t^{n+2}}{(n+2)!} . $$
所以$V_{r_1,r_2+1}(t) = \frac\pi2F\,\frac{t^{n+2}}{(n+2)!}$。每个数对$(r_1, r_2) \neq (0, 0)$都可通过这样的步骤从$(1, 0)$或$(0, 1)$达到，且该公式对所有情况都成立。
:::

::: solution exr:geon-circle
设$V = \operatorname{covol}(\Lambda)$，设$P$是某个基的单元，设$\delta > 0$是满足对所有$p \in P$都有$\lvert p \rvert \leq \delta$的数。设$U$为满足$\lambda \in \Lambda$且$\lvert\lambda\rvert \leq R$的单元$\lambda + P$的并。这些单元互不相交，所以$U$的面积为$N(R)V$。$U$中每点$\lambda + p$的长度至多为$R + \delta$。所以$N(R)V \leq \pi(R + \delta)^2$。

设$R \geq \delta$且$\lvert x \rvert \leq R - \delta$。由@eq:geon-tiling，$x = \lambda + p$，且$\lvert\lambda\rvert \leq \lvert x \rvert + \lvert p \rvert \leq R$。所以$U$包含半径为$R - \delta$的圆盘，且$N(R)V \geq \pi(R - \delta)^2$。合起来
$$ \lvert N(R)V - \pi R^2 \rvert \leq \pi(2R\delta + \delta^2) \leq \pi(2\delta + \delta^2)R \qquad (R \geq 1, \; R \geq \delta) . $$
对$1 \leq R < \delta$，$N(R)V$的上界仍然成立，且$\pi R^2 - N(R)V \leq \pi R^2 \leq \pi\delta R$。所以$c = \pi(2\delta + \delta^2)/V$是一个可取常数。
:::

::: solution exr:geon-growth
在@thm:geon-ramified-prime的证明中，我们有$\lvert d_K \rvert \geq a_n$和$a_{n+1}/a_n = \frac\pi4(1 + \frac1n)^{2n}$。由于$(1 + \frac1n)^n$趋于$e$，这些商趋于$\frac{\pi e^2}{4} = \bigl( \frac{e\sqrt\pi}{2} \bigr)^2$。选取$c'$使$c < c' < \frac{e\sqrt\pi}{2}$。存在$m$，使得对所有$n \geq m$有$a_{n+1}/a_n \geq c'^2$。所以对$n \geq m$，$a_n \geq a_mc'^{2(n-m)}$，且
$$ \frac{\sqrt{\lvert d_K \rvert}}{c^n} \geq \frac{\sqrt{a_n}}{c^n} \geq \sqrt{a_m}\,c'^{-m}\Bigl( \frac{c'}{c} \Bigr)^n . $$
右边趋于无穷大，所以对所有大的$n$，它都大于$1$。

对全实域$r_2 = 0$，有$\sqrt{\lvert d_K \rvert} \geq n^n/n!$。这里相邻两项的商是$(1 + \frac1n)^n$，趋于$e$。同样的论证适用于每个满足$1 < c < e = 2.71\ldots$的$c$。
:::

::: solution exr:geon-good-basis
设$v$是$\Lambda$的最短非零向量。它存在，因为$\Lambda$是离散的。群$\Lambda \cap \mathbb{R}v$是离散的，所以它等于某个$v'$所生成的$\mathbb{Z}v'$。我们有$v = kv'$，且$v$是最短的，所以$k = \pm1$和$\Lambda \cap \mathbb{R}v = \mathbb{Z}v$。@thm:geon-discrete的证明，以$v$作为$\Lambda \cap \mathbb{R}v$的基，给出一个向量$w$，使得$v, w$是$\Lambda$的基。

设$q$是最接近$v \cdot w/\lvert v \rvert^2$的整数，并用$w - qv$替换$w$。则$v, w$仍是基，且$\lvert v \cdot w \rvert \leq \frac12\lvert v \rvert^2$。又因为$v$最短，有$\lvert v \rvert \leq \lvert w \rvert$。所以$\lvert v \cdot w \rvert \leq \frac12\lvert v \rvert\lvert w \rvert$。余体积的平方是
$$ \lvert v \rvert^2\lvert w \rvert^2 - (v \cdot w)^2 \geq \tfrac34\lvert v \rvert^2\lvert w \rvert^2 . $$
这个数的平方根就是所证。
:::

::: solution exr:geon-dense
*平面。* 由@exr:geon-good-basis知，存在基$v, w$，使$\operatorname{covol}(\Lambda) \geq \frac{\sqrt3}{2}\lvert v \rvert\lvert w \rvert \geq \frac{\sqrt3}{2}$。以$(1, 0)$、$(\frac12, \frac{\sqrt3}{2})$为基的格有同样的余体积。$x(1, 0) + y(\frac12, \frac{\sqrt3}{2})$的长度的平方是$x^2 + xy + y^2$，对$(x, y) \neq 0$是正整数。所以最小余体积是$\frac{\sqrt3}{2} = 0.86\ldots$。

*空间，基。* 设$a$是$\Lambda$的最短非零向量。设$b$是最短向量，使得$a, b$可扩充为基的一部分；设$c$是最短向量，使得$a, b, c$是基。如前一证明，$a$生成$\Lambda \cap \mathbb{R}a$。@thm:geon-discrete的证明把它扩充为基，所以$b$和$c$存在。设
$$ A = \lvert a \rvert^2, \quad B = \lvert b \rvert^2, \quad C = \lvert c \rvert^2, \quad f = b \cdot c, \quad g = a \cdot c, \quad h = a \cdot b . $$
由于在之前一步中$b$和$c$本来是可能的，所以$A \leq B \leq C$。向量$b \pm a$本可代替$b$，所以$\lvert b \pm a \rvert^2 \geq B$，而这就是$2\lvert h \rvert \leq A$。同样，$c \pm a$和$c \pm b$给出$2\lvert g \rvert \leq A$和$2\lvert f \rvert \leq B$。另外$\lvert c + a + b \rvert^2 \geq C$，所以
$$ A + B + 2(f + g + h) \geq 0 . $$
我们可以改变$a$、$b$或$c$的符号，每次改变会使三个数$f, g, h$中的两个变号。所以我们总能到达两种情形之一：要么三个数全为正，要么三个数都至多为$0$。向量仍保持最小性，所以所有不等式仍成立。

*空间，不等式。* 余体积的平方等于内积的行列式，
$$ D = ABC + 2fgh - Af^2 - Bg^2 - Ch^2 . $$
我们声称$2D \geq ABC$。设$E = 2D - ABC = ABC + 4fgh - 2Af^2 - 2Bg^2 - 2Ch^2$。

第一种情况。点$(f, g, h)$在盒$0 \leq f \leq \frac B2$，$0 \leq g \leq \frac A2$，$0 \leq h \leq \frac A2$中。作为每个单变量的函数，$E$是凹的。所以可以逐个把坐标移到其区间端点，而不使$E$增大，只需检查顶点。在$h = 0$的顶点，有$E \geq ABC - \frac12AB^2 - \frac12A^2B = \frac12AB(2C - A - B) \geq 0$。在$f = 0$的顶点，有$E \geq ABC - \frac12A^2B - \frac12A^2C = \frac12A\bigl( B(C - A) + C(B - A) \bigr) \geq 0$。对$f = \frac B2$，$g = 0$，$h = \frac A2$，
$$ E = ABC - \tfrac12AB^2 - \tfrac12A^2C = \tfrac12A\bigl( B(C - B) + C(B - A) \bigr) \geq 0 . $$
对$f = \frac B2$，$g = h = \frac A2$，项$4fgh = \frac12A^2B$与$2Bg^2$抵消，而$E$再次取相同值。记这个值为$E_0$。

第二种情况。令$f = -f'$，$g = -g'$，$h = -h'$。则$(f', g', h')$在同一个盒中，由$c + a + b$的不等式有$f' + g' + h' \leq \frac12(A + B)$，且$E = ABC - 4f'g'h' - 2Af'^2 - 2Bg'^2 - 2Ch'^2$。函数$E$对每个单变量都是凹的。它沿每条固定一个坐标、其余两个坐标之和为常数的直线也是凹的。对固定$h'$的直线，参数平方的系数是$4h' - 2A - 2B \leq -2B < 0$。对固定$g'$，它是$4g' - 2A - 2C < 0$；对固定$f'$，它是$4f' - 2B - 2C \leq -2C < 0$。我们这个维数至少为$1$的多面体的每个面，过每个内点都含有一条沿这些方向的线段。在线段的一端，$E$不变大，而该端在维数更小的面上。所以同样只需检查顶点。

若$f' + g' + h' < \frac12(A + B)$在顶点处，则它是盒子的一个顶点。顶点$(\frac B2, \frac A2, \frac A2)$不在多面体中，其余的$E \geq 0$由第一种情况得出。若和为$\frac12(A + B)$，则有两个坐标处于其区间的端点，第三个坐标也就确定了。若一个坐标为$0$，则其余坐标至多达到其上界。和$\frac12(A + B)$则得到$(\frac B2, \frac A2, 0)$、$(\frac B2, 0, \frac A2)$或$(0, \frac A2, \frac A2)$，其中$A = B$，这些是盒子的顶点。否则，没有坐标为$0$，且其中有两个坐标处于其上界。若其中一个为$f' = \frac B2$，则第三个坐标为$0$。因此得$g' = h' = \frac A2$和$f' = \frac12(B - A)$。
$$ E = A\Bigl( BC - \tfrac12A(B - A) - \tfrac12(B - A)^2 - \tfrac12AB - \tfrac12AC \Bigr) = A\bigl( BC - \tfrac12B^2 - \tfrac12AC \bigr) , $$
这就是第一种情况中的$E_0 \geq 0$。因此，在所有情况下都有$E \geq 0$。

*空间的结果。* 若所有非零向量的长度至少为$1$，则$D \geq \frac12ABC \geq \frac12$，且余体积至少为$\frac{1}{\sqrt2} = 0.70\ldots$。该值可以达到。设$\Lambda$ 为所有向量$\frac{1}{\sqrt2}(x, y, z)$的集合，其中$x, y, z$为整数，且这些整数之和为偶数。之和为偶数的整数点在$\mathbb{Z}^3$中的指数为$2$，因此$\operatorname{covol}(\Lambda) = 2 \cdot 2^{-3/2} = \frac1{\sqrt2}$。对于$(x, y, z) \neq 0$，数$x^2 + y^2 + z^2$是正的偶数，故至少为$2$，且其长度至少为$1$。
:::

::: solution exr:geon-thousand
$1$和$2$各出现$500$次。商是一个正整数，且至多为$M_K = 2.847$，因此不可能有其他值。当且仅当是主理想时，商为$1$。类群的阶为$2$（A7, @prop:dede-class-z-sqrt-5），因此商为$2$的理想是其他类中的理想。测试`TestThousand`在`examples/T2/lattice`中完成计算。
:::

::: solution exr:geon-lean
在Mathlib中，格是一个子群，这里是标准基的$\mathbb{Z}$-生成，其基本区域是`ZSpan.fundamentalDomain`。它的体积是$1$。该定理给出生成集中的一个点，而`Module.Basis.mem_span_iff_repr_mem`将其转化为两个整数。

```lean
import Mathlib.MeasureTheory.Group.GeometryOfNumbers
import Mathlib.MeasureTheory.Measure.Lebesgue.EqHaar
import Mathlib.Algebra.Module.ZLattice.Basic

open MeasureTheory in
example (C : Set (Fin 2 → ℝ))
    (hsym : ∀ x ∈ C, -x ∈ C) (hconv : Convex ℝ C)
    (hvol : 4 < volume C) :
    ∃ a : Fin 2 → ℤ, a ≠ 0 ∧ (fun i => (a i : ℝ)) ∈ C := by
  let b := Pi.basisFun ℝ (Fin 2)
  have hfund := ZSpan.isAddFundamentalDomain b volume
  have hcell : volume (ZSpan.fundamentalDomain b) = 1 := by
    rw [ZSpan.fundamentalDomain_pi_basisFun, volume_pi_pi]
    simp
  have hC : volume (ZSpan.fundamentalDomain b) *
      2 ^ Module.finrank ℝ (Fin 2 → ℝ) < volume C := by
    rw [hcell]
    norm_num
    exact hvol
  have : Countable (Submodule.span ℤ (Set.range b)).toAddSubgroup :=
    inferInstanceAs (Countable (Submodule.span ℤ (Set.range b)))
  obtain ⟨x, hx0, hxC⟩ :=
    exists_ne_zero_mem_lattice_of_measure_mul_two_pow_lt_measure
      (L := (Submodule.span ℤ (Set.range b)).toAddSubgroup) hfund hsym hconv hC
  have hx := (b.mem_span_iff_repr_mem ℤ (x : Fin 2 → ℝ)).mp x.2
  choose a ha using hx
  have hax : (fun i => (a i : ℝ)) = (x : Fin 2 → ℝ) := by
    ext i
    simpa [b] using ha i
  refine ⟨a, ?_, hax ▸ hxC⟩
  rintro rfl
  apply hx0
  ext i
  simpa using (congrFun hax i).symm
```
:::
