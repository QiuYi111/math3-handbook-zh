---
title: 答案与解法
---

## 自我检测

::: answer chk:rroc-examples
1. 超出量为$l(n [0]) - n$：当$n = 0$时它等于$1$，当$n \geq 1$时它等于$0$。另外，$l(-n [0])$当$n = 0$时等于$1$，当$n \geq 1$时等于$0$。这与$K = 0$时的定理相符。
2. 设$f \in L(Q_0 + Q_1)$和$h = (x - x(Q_0))(x - x(Q_1))$。这些因式在$Q_0$和$Q_1$处有$2$阶零点。因此$f h$只在$\infty$处有极点，阶数至多为$4$，并在$Q_0$和$Q_1$处有零点。查表得$fh = a + b x + c x^2$。这个多项式有根$x(Q_0)$和$x(Q_1)$，所以$f h = c h$和$f = c$。
3. 两者都对。常数空间维数为$1 + 1 + 1 = 3$，最后只剩常数函数，所以这些方程消去了$2$。
:::

::: answer chk:rroc-inequality
1. 由@eq:rroc-inequality-rank得$r = 4 - (l(n \infty) - n + 1)$。由此得到$2, 3, 3, 4, 4$。
2. 由@eq:rroc-inequality-rank得$r(D) = \deg D + 1 + g - l(D)$。所以$r(0) = g$，且$r(p) = 1 + 1 + g - 1 = g + 1$。
3. $W(2 [0])$由$dz/z^2$和$dz/z^3$张成。形式$dz/z$被排除，因为它在$0$处的留数为$1$。维数是$2 = \deg D + g$。
:::

::: answer chk:rroc-laurent-tails
1. 由@prop:divl-sphere-spaces和@thm:divl-dimension-bound，当$\deg D \geq -1$时$l(D) = \deg D + 1$。第一种形式取$g = 0$，得到$h^1(D) = l(D) - \deg D - 1 = 0$。
2. 与$dz$的配对为$\operatorname{Res}_0 (dz/z) = 1 \neq 0$，所以它在$H^1(0)$中的类不是$0$。该族位于$\mathcal{R}([0])$中，因此它在$H^1([0])$中的类是$0$。
3. 映射$H^1(D) \to H^1(E)$是满射，所以$h^1(E) = 0$。现在使用@eq:rroc-invariant。
:::

::: answer chk:rroc-serre-duality
1. $l(-p) = 0$，所以$h^1(-p) = -(-1 + 1 - g) = g$。由对偶性得$l(K + p) = g$。因此$\Omega(-p)$的维数为$g$，且等于$\Omega(X)$：没有微分恰好有一个单极点和其他任何极点。这一点也可由留数定理得出。
2. $\deg(K - D) = 0$，所以若$K - D$是主除子，则$l(K - D)$等于$1$，否则等于$0$。定理给出$l(D) = g - 1 + l(K - D)$。
3. 这里$K = 0$。由@prop:divl-torus-spaces得$l(D) = 0$和$l(-D) = 0$，因为$D$和$-D$不是主除子。右边等于$0 + 1 - 1 = 0$。
:::

::: answer chk:rroc-consequences
1. 次数为$2g$和$2g - 1$，都大于$2g - 2$。所以$l(K + p + q) = g + 1$，且$l(K + p) = l(K + q) = g$。所以$\Omega(-p) = \Omega(-q) = \Omega(X)$，并且$\Omega(-p - q)$含有一个不在$\Omega(X)$中的微分。它在$p$或$q$处有极点，由留数定理可知在两处都有极点。
2. 当$d < 0$时它是$0$，当$d \geq 3$时它是$d - 1$。当$d = 0$时，出现值$0$和$1$；当$d = 1$时也是如此；当$d = 2$时，出现值$1$和$2$。
3. 由黎曼-罗赫定理 $l(K - D) = l(D) - 3 + g \geq 1$。因此克里福德定理适用，给出 $l(D) \leq 2$。故得 $l(D) = 2$。
:::

::: answer chk:rroc-weierstrass
1. 这些数达到了$0, 3, 4, 6, 7, 8, \dots$。缺口是$1, 2, 5$，所以$g = 3$，重量是$8 - 6 = 2$。
2. 由@prop:rroc-gaps可知，$2g - 1$是间隙当且仅当某个$\omega \in \Omega(X)$在$p$处具有阶数$2g - 2$。正如$\deg \omega = 2g - 2$所示，这说明了$\operatorname{div} \omega = (2g - 2) p$。
3. $g = 3$，所以共有$8$个点：$\infty$以及七个具有$y = 0$的点。每个点的权重为$3 \cdot 2/2 = 3$。总数为$24 = 3^3 - 3$。
:::

## 练习题

::: solution exr:rroc-sphere-spaces
这里 $g = 0$ 和 $\deg K = -2$。对于 $\deg D \geq -1$，我们有 $\deg(K - D) \leq -1$，所以 $l(K - D) = 0$ 和 $l(D) = \deg D + 1 \geq 0$。对于 $\deg D \leq -1$，$l(D) = 0$。在两种情况下都成立 $l(D) = \max(0, \deg D + 1)$。
:::

::: solution exr:rroc-torus-terms
微分$dz$没有零点也没有极点，所以$K = 0$和$l(K) = 1$。由@eq:rroc-serre-dimension得$h^1(D) = l(-D)$。因此$h^1(0) = l(0) = 1$、$h^1([0]) = l(-[0]) = 0$和$h^1(-[0]) = l([0]) = 1$。
:::

::: solution exr:rroc-sphere-gaps
函数$(z - a)^{-k}$与$0 \leq k \leq n$属于$L(n [a])$。它们在$a$处的阶数不同，因此是线性无关的。由于$l(n [a]) = n + 1$，它们构成一组基。对于每一个$n \geq 1$，函数$(z - a)^{-n}$在$a$处恰好有阶数为$n$的极点，且无其他极点。所以$n$不是一个间隙。
:::

::: solution exr:rroc-h1-sphere
1. 以$K = -2 \infty$，$h^1(n \infty) = l((-2 - n) \infty) = \max(0, -1 - n)$。它对$n \geq -1$是$0$，对$n = -2, -3, -4, \dots$是$1, 2, 3, \dots$。
2. $\Omega(-3 [0])$由这样的微分组成：它们唯一可能的极点是$0$，且极点阶数至多为$3$。令$w = 1/z$，则$dz/z^m = -w^{m - 2} \, dw$，它恰在$m \geq 2$时于$\infty$处全纯。因此一组基是$dz/z^2$、$dz/z^3$，这与$h^1(-3 [0]) = 2$一致。设$r$和$s$分别在$0$处有芽$z$和$z^2$，在别处为$0$。则$\langle r, dz/z^2 \rangle = 1$，$\langle r, dz/z^3 \rangle = 0$，$\langle s, dz/z^2 \rangle = 0$，$\langle s, dz/z^3 \rangle = 1$。因此$r$和$s$表示对偶基。
:::

::: solution exr:rroc-base-points
1. 如果 $\deg D > 2g - 2$，那么 $\deg(K - D) < 0$，因此 $l(K - D) = 0$。
2. 由第1部分可知，$l(D) = g \geq 1$。点$p$是基点当且仅当$l(D - p) = g$。由于$\deg(D - p) = 2g - 2$，该定理给出$l(D - p) = g - 1 + l(K - D + p)$，其中$K - D + p$的次数为$0$。因此$l(D - p) = g$当且仅当$K - D + p$是主除子，即$D \sim K + p$。
3. 除子$K + p$的次数为$2g - 1$，基点为$p$。
:::

::: solution exr:rroc-genus-one-degree-two
1. 由@prop:rroc-large-degree$l(p + q) = 2$可知，$L(p + q)$包含一个非常数函数$f$。它的极点被$p + q$所限制。若它仅有单一极点，阶为$1$，则$g = 0$由@cor:brc-simple-pole得出。因此，极点的除子为$p + q$，而$f$的度为$2$。
2. 由黎曼-希尔伯特公式 $0 = 2 \cdot (-2) + b$。每个分支点的乘数为 $2$，因此共有 $b = 4$ 个这样的点。在具有 $p = q = 0$ 的环面中，该函数是 $a \wp + c$，具有 $a \neq 0$，它们是阶至多为 $2$ 的四个点。
:::

::: solution exr:rroc-degree-one
函数$1, f, f^2, \dots, f^n$属于$L(np)$，它们在$p$处的阶数不同。因此$l(np) \geq n + 1$。对于$n > 2g - 2$，@prop:rroc-large-degree给出$l(np) = n + 1 - g$。所以$g \leq 0$，且$g = 0$。@prop:rroc-large-degree的证明第一部分不使用@cor:brc-simple-pole。
:::

::: solution exr:rroc-gaps-seven
1. $x$与$y$的极点阶数分别为$2$和$7$。由@prop:divl-hyperelliptic-basis可知，极点阶数为$0, 2, 4, 6, 7, 8, \dots$，因此间隙为$1, 3, 5$。权重为$9 - 6 = 3$。
2. 微分$dx/y$的除子是$4 \infty$，因为$dx$在$\infty$处的阶数为$-3$，而$y$的阶数为$-7$。因此$x^2 \, dx/y$、$x \, dx/y$和$dx/y$在$\infty$处的阶数分别为$0$、$2$和$4$。
3. 点$(1, 0)$是$x$的分支点，因此其缺项为$1, 3, 5$。点$(0, i)$不是分支点，故不是魏尔斯特拉斯点，其缺项为$1, 2, 3$。
:::

::: solution exr:rroc-genus-two-pairs
1. 对于$D = p + q$，该定理给出$l(D) = 1 + l(K - D)$，伴有$\deg(K - D) = 0$。所以$l(D) = 2$如果$K - D$是主的，即如果$D$是一个典范除子，且$l(D) = 1$否则。
2. 有效典范除子是$|2 \infty|$中的元素。由@ex:divl-genus-two-map可知，它们是$x$的纤维$P + \sigma(P)$，具有$\sigma(x, y) = (x, -y)$。因此$q = \sigma(p)$，且$p = q$恰好出现在$\infty$以及五个具有$y = 0$的点上。
:::

::: solution exr:rroc-torus-principal-parts
1. 空间$\Omega(\mathbb{C}/\Lambda)$由$dz$张成。根据@cor:rroc-mittag-leffler，条件为$\sum_i \operatorname{Res}_{a_i}(c_i \, dz/(z - a_i)) = \sum_i c_i = 0$。
2. 在$0$处，我们有$\wp' = -2 z^{-3} + O(z)$和$\wp = z^{-2} + O(z^2)$，所以商是$-2/z + O(z)$。主部是$-2/z$。分母的其他零点位于$\pm a$。它们不同且是一阶的，因为分母的次数为$2$。在$a$处，分子是$2 \wp'(a) \neq 0$，分母是$\wp'(a)(z - a) + \cdots$，所以主部是$2/(z - a)$。在$-a$处，分子是$\wp'(-a) + \wp'(a) = 0$，因此没有极点。系数之和是$0$。
:::

::: solution exr:rroc-exact-sequence
1. 第一个映射是包含映射。第二个映射把$f$映到它的类。第三个映射把$r$的类映到它在$H^1(D)$中的类；这是良定义的，因为$\mathcal{R}(D)$映到$0$。最后一个映射是自然映射。*在$L(E)$处：* 恰当的情形是：当且仅当$f \in \mathcal{R}(D) \cap \mathcal{M}(X) = L(D)$时，$f \in L(E)$的类为$0$。*在$\mathcal{R}(E)/\mathcal{R}(D)$处：* 当且仅当存在$s \in \mathcal{R}(D)$和$f \in \mathcal{M}(X)$，使得$r = s + f$时，$r \in \mathcal{R}(E)$映到$0$。此时$f = r - s \in L(E)$，所以$r$和$f$的类相同。反过来，$f \in L(E)$的类映到$0$。*在$H^1(D)$处：* 当且仅当存在$s \in \mathcal{R}(E)$，使得$r = s + f$时，$r$的类在$H^1(E)$中映到$0$；也就是说，当它是$\mathcal{R}(E)$中某个元素的类时。*在$H^1(E)$处：* 每个$r \in \mathcal{R}$在$H^1(D)$中都有类，所以该映射是满射。
2. 第三个空间的维数是$\deg E - \deg D$。如果$h^1(D)$和$h^1(E)$中有一个是有限维的，那么所有空间都是有限维的，且维数的交错和为$0$：
$$ l(D) - l(E) + (\deg E - \deg D) - h^1(D) + h^1(E) = 0 . $$
所以$l - h^1 - \deg$在$D$和$E$处取值相同。从$0$开始，此时它为$1 - g$，上升到$\max(D, 0)$，再下降到$D$。
:::

::: solution exr:rroc-period-proof
1. 取 $\sigma = \theta_2 \in \Omega(X) \subseteq W(D)$。则 $\tilde\sigma$ 与 $\theta_2$ 相差一个恰当形式。由于 $\beta$ 是闭形式，故 $\int_X \tilde\sigma \wedge \beta = \int_X \theta_2 \wedge \beta$。因为 $\theta_2 \wedge \theta_1 = 0$，所以得到 $0 = \int_X \theta_2 \wedge \bar\theta_2$。结合 $\theta_2 = h \, dz$，此形式为 $-2i |h|^2 \, dx \wedge dy$，因此 $\theta_2 = 0$。
2. 设$X_\varepsilon$为$X$去掉若干小圆盘$|z_i| < \varepsilon$，在这些小圆盘上$\tilde\sigma = 0$。在$X_\varepsilon$上，$\sigma \wedge \theta = 0$，因为两者均为类型$(1, 0)$。所以$\tilde\sigma \wedge \theta = - \sum_i d(\chi_i G_i \theta)$。在$\partial X_\varepsilon$中的圆周顺时针方向运行，因此斯托克斯定理给出$\int_X \tilde\sigma \wedge \theta = + \sum_i \int_{|z_i| = \varepsilon} G_i \theta = 2 \pi i \sum_i \operatorname{Res}_{p_i}(G_i \theta)$，其中圆周为逆时针方向。
3. 双线性型$([\alpha], [\beta]) \mapsto \int_X \alpha \wedge \beta$在$H^1(X; \mathbb{C})$上是非退化的：对于调和微分形式$\alpha \neq 0$，该型满足$\beta = \star \bar\alpha$为闭形式且$\int_X \alpha \wedge \star \bar\alpha > 0$。因此，$W(D)$像的空间的余维数等于具有$\int_X \tilde\sigma \wedge \beta = 0$的类$[\beta]$的空间的维数，对所有$\sigma \in W(D)$成立。由@thm:hodg-dimension可知可取$\beta = \theta_1 + \bar\theta_2$，且由第1部分知$\beta = \theta$是全纯的。令$D = \sum n_i p_i$。对于$\sigma = \sigma_{i, m}$且满足$1 \leq m \leq n_i$的情形，其原函数为$G_i = - z_i^{-m}/m$加上一个在$p_i$附近的全纯函数，并且在其他点附近也是全纯的。因此，由第2部分可知，该条件意味着$z_i^{m - 1}$在$\theta$中的系数为$0$，对所有$1 \leq m \leq n_i$成立。对所有$i$和$m$，这表示$\theta \in \Omega(D)$。所以$2g - r(D) = \dim \Omega(D) = l(K - D)$，且@eq:rroc-inequality-rank即为定理。
:::

::: solution exr:rroc-genus-two-equation
1. 由@prop:rroc-genus-two可知，$p$处的缺口为$1$和$3$。因此存在函数$x$和$y$，它们只在$p$处有极点，阶数分别为$2$和$5$。由@prop:rroc-large-degree得$l(10 p) = 9$。十个函数$1, x, x^2, x^3, x^4, x^5, y, xy, x^2 y, y^2$属于$L(10p)$。它们的极点阶数为$0, 2, 4, 6, 8, 10, 5, 7, 9, 10$。因此存在非平凡关系；由于只有$x^5$和$y^2$的阶数相同，二者都出现在该关系中。除以系数后得$y^2 + q(x) \, y = k(x)$，其中包含$\deg q \leq 2$和$\deg k = 5$。将$y$换为$y + \frac{1}{2} q(x)$，后者仍有一个阶数为$5$的极点。于是得$y^2 = h(x)$，其中$h = k + \frac{1}{4} q^2$的次数为$5$。
2. 假设$h = (x - a)^2 k_1(x)$，并令$w = y/(x - a)$。则$w^2 = k_1(x)$，其中$\deg k_1 = 3$，所以$w$只在$p$处有极点，阶数为$3$。但$3$是间隙。
3. 设$Y$是$y^2 = h(x)$的紧致曲面。映射$q \mapsto (x(q), y(q))$是从$X \setminus \{ p \}$到仿射曲线的全纯映射，因为$x$或$y$是该曲线上每一点的坐标图。对于$q \to p$，有$x(q) \to \infty$，因此该映射可连续延拓到$p \mapsto \infty$，延拓映射$\Phi \colon X \to Y$由黎曼可去奇点定理知是全纯的。函数$x$在$X$上与函数$x_Y$在$Y$上满足$x_Y \circ \Phi$。两者次数都是$2$，次数相乘。所以$\Phi$的次数是$1$，它是双全纯映射。
:::

::: solution exr:rroc-clifford-cases
1. 若$l(D) = 0$，则无需证明。若$l(D) > 0$且$l(K - D) > 0$，用@prop:rroc-clifford。若$l(K - D) = 0$，则$l(D) = \deg D + 1 - g$。这个数至多是$\frac{1}{2} \deg D + 1$，因为$\deg D \leq 2g$。
2. 由@prop:rroc-hyperelliptic-weierstrass，从$0$到$2k \leq 2g - 2$中不是缺项的数有$0, 2, \dots, 2k$。共有$k + 1$个。
3. 若$X$是超椭圆曲线，设$f$是到$\mathbb{P}^1$的全纯映射，次数为$2$，$D$是其极点除子。则$1, f \in L(D)$，所以$l(D) \geq 2$，由第1部分得$l(D) = 2$。反之，设$\deg D = 2$且$l(D) = 2$。对非零的$h \in L(D)$，除子$E = \operatorname{div} h + D$是有效除子，次数为$2$，且$l(E) = 2$。非常数的$f \in L(E)$至多有两个极点（计重数）。它不会恰好有一个极点，因为$g \neq 0$。所以其次数是$2$。
4. 在亏格为$3$的超椭圆曲线上，魏尔斯特拉斯点的权重为$3$，缺项为$1, 3, 5$。在光滑平面四次曲线上，由@eq:rroc-quartic-weight，每点的缺项为$1, 2, m + 1$。
:::

::: solution exr:rroc-weil
1. 若$\varphi_1$和$\varphi_2$在$\mathcal{R}(D_1)$和$\mathcal{R}(D_2)$上都是$0$，则它们在$\mathcal{R}(\min(D_1, D_2))$上都是$0$，和也是。若$\varphi = 0$在$\mathcal{R}(D)$上且$f \in L(A)$，则$f \varphi = 0$在$\mathcal{R}(D - A)$上，$f \varphi = 0$在$\mathcal{M}(X)$上。所以$\mathcal{W}$是$\mathcal{M}(X)$上的向量空间。它不是$0$：对$\deg D < \min(0, g - 1)$，第一种形式给出$h^1(D) = - \deg D - 1 + g > 0$。对两个非零元素，选取$D$，使它们在$\mathcal{R}(D)$上都为$0$。由@lem:rroc-functionals，它们线性相关。
2. 对$f \in L(D)$，泛函$f \varphi$在$\mathcal{R}(D - D) = \mathcal{R}(0)$上为$0$，所以它是$H^1(0)$上的泛函。若$f \neq 0$，则$f \varphi \neq 0$，因为每个族对某个$r$都是$f r$。所以$f \mapsto f \varphi$是单射，且$l(D) \leq h^1(0) = g$。由第一种形式得$\deg D \leq l(D) - 1 + g \leq 2g - 1$。
3. 有$\mathcal{R}(D) + \mathcal{R}(E) = \mathcal{R}(\max(D, E))$，在每一点都能看出。所以由$D$和$E$，$\max(D, E)$也属于该集合。由第2部分，次数有界。设$W$是次数最大的元素。对其他元素$E$，$\max(W, E) \geq W$的次数不比它大，所以是$W$，且$E \leq W$。反之，对每个$E \leq W$，在$\mathcal{R}(E)$上有$\varphi = 0$。现在，在$\mathcal{R}(E)$上有$f \varphi = 0$当且仅当在$f \mathcal{R}(E) = \mathcal{R}(E - \operatorname{div} f)$上有$\varphi = 0$，即$E - \operatorname{div} f \leq W$。所以$\operatorname{div}(f \varphi) = \operatorname{div} f + W$。
4. $H^1(D)$上的泛函是$\mathcal{W}$中在$\mathcal{R}(D)$上为$0$的元素。由第1部分，它们是满足$f \in \mathcal{M}(X)$的$f \varphi$；由第3部分，条件是$f = 0$或$\operatorname{div} f + W \geq D$。这说明$f \in L(W - D)$。所以$h^1(D) = l(W - D)$。对$D = 0$，得$l(W) = h^1(0) = g$。对$D = W$，得$h^1(W) = l(0) = 1$，第一种形式给出$g - 1 = \deg W + 1 - g$。
:::

::: solution exr:rroc-brill-noether
1. 微分 $\sum_j c_j \omega_j$ 位于 $\Omega(D)$ 的充要条件是 $\sum_j h_{ij}(p_i) c_j = 0$ 对每个 $i$ 成立。因此 $l(K - D) = g - \operatorname{rank} B$，且该定理给出 $l(D) = d + 1 - g + g - \operatorname{rank} B$。
2. 由$K - D \sim D'$，得$l(D) - l(D') = \deg D + 1 - g$。由$\deg D + \deg D' = 2g - 2$得$\frac{1}{2} (\deg D - \deg D') = \deg D - (g - 1)$。
3. 选取坐标，使这些点位于$Z \neq 0$。由@prop:rroc-plane-differentials，$\Omega(C)$的一个基是$dx/f_y$、$x \, dx/f_y$、$y \, dx/f_y$，且$dx/f_y$在那里不为零。所以$B$的第$i$行是$(1, x(p_i), y(p_i))$的非零倍数。两点共线时秩为$2$，三点不共线时秩为$3$。三点处$l(D)$的值分别是$3 + 1 - 2 = 2$、$3 + 1 - 3 = 1$和$4 + 1 - 2 = 3$。
:::

::: solution exr:rroc-compute
1. 程序调用`Table(g, 4*g)`。$l(n \infty)$对应的行依次是：对$g = 1$为$1, 1, 2, 3, 4$，对$g = 2$为$1, 1, 2, 2, 3, 4, 5, 6, 7$，对$g = 3$为$1, 1, 2, 2, 3, 3, 4, 5, 6, 7, 8, 9, 10$，对$g = 4$为$1, 1, 2, 2, 3, 3, 4, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13$。测试`TestTable`在每一行检查该定理。
2. 缺项是这样一种$n$：此时该行不再增长。它们是$1, 3, \dots, 2g - 1$。
3. 这个数是$l(K - n \infty)$，即大于$n$的缺项个数。它在$n = 0$处最大，为$4$，并在$n = 7 = 2g - 1$处第一次为$0$。
:::

::: solution exr:rroc-lean-count
```lean
import Mathlib.Data.Finset.Prod

example : ((Finset.range 6 ×ˢ Finset.range 2).filter
    (fun p => 2 * p.1 + 5 * p.2 ≤ 10)).card = 9 := by
  decide
```

六个单项式$1, x, \dots, x^5$和三个单项式$y, xy, x^2 y$都被计数。
:::
