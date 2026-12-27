---
title: 答案与解法
---

## 自我检测

::: answer chk:cdiv-opening
1. 对$k = \mathbb{C}$，在$t^3 = 1$的三个根处各有阶为$1$的零点，在$0$处有阶为$5$的极点。$\infty$处的阶为$5 - 3 = 2$。在特征$3$下，有$t^3 - 1 = (t - 1)^3$。所以唯一的零点是$1$（阶为$3$）和$\infty$（阶为$2$）。
2. 函数$c \, t(t - 1)/(t - 2)^2$满足$c \ne 0$。在$\infty$处的阶为$2 - 2 = 0$。
3. 阶分别是$-4$和$-5$。在曲线$x^3 - y^2 = x$上，所以最后的阶是$-2$。两项$x^3$和$y^2$的阶为$-6$，部分相消。
:::

::: answer chk:cdiv-curves
1. 在$(0, 0)$处，$y$和$x$的阶分别是$1$和$2$，所以$y - x$的阶是$1$。在$(1, 0)$处它的值为$-1$，所以阶是$0$。在$O$处，阶分别是$-3$和$-2$，所以阶是$-3$。
2. 在$p$附近，映射是$[x : y]$。两个坐标都是正则的，且$x(p) = 1$。值为$[1 : 0] = \infty$，而$x/y$有阶为$1$的极点。
3. 这里$m = 2$和$\tilde h(u) = 1 + u^6$。所以有两个点，分别对应$u = 0$和$c = 1$，或$c = -1$。
:::

::: answer chk:cdiv-degree
1. $x^2$的极点是$4 \, O$，所以次数是$4$。$0$上的唯一一点是$(0, 0)$，其指数为$4$。
2. $x - a$的零点是$p$和$q$，当$b = 0$时具有$p = q$，它的极点是$2 \, O$。所以$p + q - 2 \, O = \operatorname{div}(x - a)$。
3. 是的。函数$x$在$y^2 = x^3 - x$上的极点是$2 \, O$，并且这条曲线与$\mathbb{P}^1$不同构。
:::

::: answer chk:cdiv-spaces
1. 这些函数是$(t - 1)P(t)/t^2$，其中$P$是多项式。在$\infty$处的阶为$2 - 1 - \deg P \ge -1$，所以$\deg P \le 2$。一组基是$(t - 1)/t^2$、$(t - 1)/t$、$t - 1$。
2. 空间$L(3 \, O)$由$a + bx + cy$构成。在$(0, 0)$处的值为$a$，所以$L(3 \, O - (0, 0))$的基是$x, y$。在$a + bx + cy + ex^2$中，各点的阶为$(0, 0)$下的$0, 2, 1, 4$。阶至少为$2$意味着$a = c = 0$，且一组基是$x, x^2$。
3. $l(O) = l(0) = 1$，所以$O$是$|O|$的基点。事实上$|O| = \{ O \}$。对$|3 \, O|$，函数$1, x, y$在$O$之外没有公共零点，且$l(2 \, O) = l(3 \, O) - 1$。所以没有基点。
:::

::: answer chk:cdiv-riemann
1. $4 \le l(D) \le 6$。（第 8.7 节说明它是$4$。）
2. $l(D) \ge \deg D + 1 - g \ge 1$。所以存在非零的$f \in L(D)$，且$\operatorname{div} f + D$是有效除子并与$D$等价。
3. 不对。这些多项式都只有单根，所以亏格分别是$3$和$2$。亏格只取决于$k$上的函数域。
:::

::: answer chk:cdiv-repartitions
1. 这些函数是$t^2 + 3/t + c$，其中$c \in k$。这些就是全部，因为其中任意两个之差没有极点。
2. 是的：$x$。它有极点$2 \, O$，其首项是$1/w^2$。
3. 在@lem:cdiv-form-divisor的证明中，我们看到了$\mathcal{R}(\max(D, E)) = \mathcal{R}(D) + \mathcal{R}(E)$。所以$\omega$是$\Omega(\max(D, E))$中的非零元素，这个空间的维数是$i(\max(D, E))$。
:::

::: answer chk:cdiv-riemann-roch
1. $l(D) = 2 + l(K - D)$，并且$\deg(K - D) = 0$。所以若$D \sim K$，则$l(K - D) = 1$，否则为$0$。因此对典范除子$D$有$l(D) = 3$，对其他所有情况有$l(D) = 2$。
2. 如果$2p$是典范除子，那么$l(2p) = g = 2$。如果$l(2p) = 2$，那么由@lem:cdiv-canonical-test知$2p$是典范除子，因为$\deg 2p = 2 = 2g - 2$。
3. 如果$\deg D > 0$，则$l(D) = \deg D$。如果$\deg D < 0$，则$l(D) = 0$。对于$\deg D = 0$，如果有$D \sim 0$，则为$l(D) = 1$，否则为$l(D) = 0$。
:::

::: answer chk:cdiv-differentials
1. $dy = \frac{1}{2}(3x^2 - 1) \, dx/y$，并且$\operatorname{div}(dx/y) = 0$。所以$\operatorname{div}(dy) = \operatorname{div}(3x^2 - 1)$。这是满足$3x^2 = 1$的四个点的和，减去$4 \, O$。这四个点互不相同，因为在那里$x^3 - x \ne 0$。
2. $\frac{1}{t^2 - 1} = \frac{1}{2}\bigl( \frac{1}{t - 1} - \frac{1}{t + 1} \bigr)$。在$1$处的留数是$\frac{1}{2}$，在$-1$处的留数是$-\frac{1}{2}$。在$\infty$处以及所有其他点，$\omega$是正则的，留数为$0$。
3. $4p$是典范除子，所以$l(4p) = g = 3$。于是$K - 3p \sim p$，且$l(3p) = 3 + 1 - 3 + l(p) = 2$。
:::

::: answer chk:cdiv-hurwitz
1. 在度数$2$下，每个分歧点有$e_p = 2$。所以$2g - 2 = 2 \cdot 0 + 4$，且$g = 3$。
2. 公式得出$2g - 2 = -2n$。由于$g \ge 0$和$n \ge 1$，得到$g = 0$和$n = 1$。
3. 分歧点是$1$和$-1$，其中$e_p = 2$；以及$\infty$，其中$e_p = 3$。公式给出$-2 = 3 \cdot (-2) + 1 + 1 + 2$，这是对的。
:::

::: answer chk:cdiv-link-g6
1. 亏格是$3$。所以这个曲面有$3$个柄，并且有$3$个线性无关的全纯微分。
2. 这里：正则函数的值$f(p)$属于$k$，所以多一个点最多使$l$改变$1$，并使$\dim \mathcal{R}(D)$恰好改变$1$。留数定理也适用于级数的根。在 G6 中，拉普拉斯方程以及沿路径和曲面的积分需要$\mathbb{C}$。
:::

## 练习题

::: solution exr:cdiv-line-function
1. 设$\operatorname{char} k \ne 2$。零点是$1$和$-1$，阶为$1$；极点是$0$，阶为$3$；在$\infty$处的阶为$3 - 2 = 1$。所以$\operatorname{div} f = [1] + [-1] + [\infty] - 3[0]$。如果$\operatorname{char} k = 2$，那么$t^2 - 1 = (t - 1)^2$，且$\operatorname{div} f = 2[1] + [\infty] - 3[0]$。
2. 函数$tf^2 = (t^2 - 1)^2/t^5$有这个除子。两个具有相同除子的函数相差一个常数因子。所以答案是$g = c(t^2 - 1)^2/t^5$，其中$c \in k$、$c \ne 0$。（注：原译“因式”应为“除子”，此处按数学含义译出。）
:::

::: solution exr:cdiv-line-spaces
设$n = \deg D$，设$n_a$是$D$在$a \in k$处的系数，$n_\infty$是$\infty$处的系数。令$h = \prod_a(t - a)^{n_a}$。设$f \ne 0$和$P = fh$。点$a \in k$处的条件说明$P$在$k$中没有极点，所以$P$是多项式。$h$在$\infty$处的阶是$-\sum_a n_a = n_\infty - n$。所以$\infty$处的条件是$-\deg P - (n_\infty - n) \ge -n_\infty$，即$\deg P \le n$。因此
$$ L(D) = \{ P/h : P \in k[t], \ \deg P \le n \} . $$
当$n < 0$时，这个空间是$0$。当$n \ge 0$时，函数$t^i/h$（满足$0 \le i \le n$）构成一组基，且$l(D) = n + 1$。
:::

::: solution exr:cdiv-quintic
1. *形式。* 对$m \ge 0$，@thm:cdiv-plane-genus的证明中第一步给出$l(mH) = \dim S_m - \dim S_{m - 5}$。对$m = 0, 1, 2, 3, 4, 5$，这些数是$1, 3, 6, 10, 15, 20$。对$m \ge 3$，它们是$(m + 1)(m + 2)/2 - (m - 4)(m - 3)/2 = 5m - 5$。对$m < 0$，次数为负，且$l(mH) = 0$。

   *黎曼-罗赫定理。* 这里$\deg mH = 5m$、$g = 6$和$K = 2H$。所以$l(mH) = 5m - 5 + l((2 - m)H)$。对$m \ge 3$，这是$5m - 5$。对$m = 2$，它是$5 + l(0) = 6$。对$m = 0$，它是$-5 + l(2H) = 1$。对$m = 1$，该定理说$l(H) = l(H)$，而我们需要计算形式空间的维数。
2. 设$L$和$M$是经过$p$的不同零直线，且都不与$C$在$p$处相切。那么$\operatorname{div} L = p + E$和$\operatorname{div} M = p + E'$，其中有效除子$E, E'$的次数为$4$。两条直线只在$p$相交，所以$E$和$E'$没有公共点。因此$\operatorname{div}(L/M) = E - E'$，而$L/M$的次数为$4$。
:::

::: solution exr:cdiv-line-differentials
1. 在$a \in k$处，函数$t - a$是一致化参数，且$dt = d(t - a)$，所以阶为$0$。在$\infty$处，函数$u = 1/t$是一致化参数，且$dt = d(u^{-1}) = -u^{-2}du$。所以$\operatorname{div}(dt) = -2[\infty]$。每个非零微分都是$f \, dt$，它的除子次数为$0 - 2 = -2$。所以它有极点。
2. 设$\omega = f \, dt$。条件是$\operatorname{div} f \ge [\infty] - [0] - [1]$。所以$f = P/(t(t - 1))$，其中$P$是多项式，且$2 - \deg P \ge 1$。因此$P = \alpha + \beta t$。这些解构成一个维数为$2$的空间，其基为
$$ \frac{dt}{t} , \qquad \frac{dt}{t - 1} , $$
由于这两个函数在$0$、$1$、$\infty$处最多只有单极点，并且线性无关。
:::

::: solution exr:cdiv-inequivalent
1. 设$\operatorname{div} f = p + q - 2r$。这三个点互不相同，所以$f$唯一的极点是$r$，阶为$2$。由@cor:cdiv-degree-zero得$[k(C) : k(f)] = 2$。$f$在$\infty$上的纤维是点$r$，且由@thm:cdiv-degree得$e_r = 2$。
2. 若$n = 1$，则$p \sim q$，而当$g \ge 1$时这不成立。因此$n \ge 2$。函数$f$唯一的极点是$q$，其阶为$n$，所以由@cor:cdiv-degree-zero得$\deg f = n$。唯一的零点是$p$，其阶为$n$。因此$e_p = e_q = n$。令$s$遍历点$s \ne p, q$。由@eq:cdiv-hurwitz
$$ 2g - 2 = -2n + 2(n - 1) + \sum_s(e_s - 1) , \qquad \text{so} \quad \sum_s(e_s - 1) = 2g . $$
:::

::: solution exr:cdiv-two-projections
1. $y$的极点为$3 \, O$，所以次数为$3$，且$O$满足$e = 3$。设$(a, b)$为一个仿射点。该指标是$y - b$在$(a, b)$处的阶。切线为$2b(y - b) = (3a^2 - 1)(x - a)$。若$3a^2 \ne 1$，则直线$y = b$的阶为$e = 1$。

   设$\operatorname{char} k = 3$。则$3a^2 - 1 = -1$，且$\infty$是唯一的分支点。

   设$\operatorname{char} k \ne 2, 3$。有两个数$a$满足$3a^2 = 1$。对它们有$b^2 = a(a^2 - 1) = -\frac{2}{3}a \ne 0$。因此有四个点满足$e > 1$，它们对应四个不同的$b$值。方程$x^3 - x - b^2$的根之和为$0$，所以重根$a$与根$-2a \ne a$相伴，且$e = 2$。分支点就是这四个$b$值以及$\infty$。
2. $C$的亏格是$1$，因此左边是$0$。在特征$0$时，右边是$3 \cdot (-2) + 4 + 2 = 0$。在特征$3$时，它将是$3 \cdot (-2) + 2 = -4$。所以该公式在那里不成立。
:::

::: solution exr:cdiv-bound
设$n = \deg D \ge -1$，并设$p \in C$。除子$D - (n + 1)p$的次数为$-1$，因此$l(D - (n + 1)p) = 0$。再将$p$加上$n + 1$次。由@lem:cdiv-one-step可知，每一步至多使$l$增加$1$。所以$l(D) \le n + 1$。若$\deg D < -1$，则$l(D) = 0$。因此$l(D)$总是有限的。

现在设$l(D) = n + 1$和$n \ge 1$。那么这$n + 1$步中的每一步都恰好使$l$增加$1$。因此，次数为$1$的除子$D' = D - (n - 1)p$满足$l(D') = 2$。取非零的$f \in L(D')$。除子$\operatorname{div} f + D'$是次数为$1$的有效除子，所以它是一个点$q$，且$l(q) = l(D') = 2$。因此$L(q)$中存在非常数函数。它恰好有一个阶为$1$的极点，且由@cor:cdiv-one-pole得$C \cong \mathbb{P}^1$。
:::

::: solution exr:cdiv-third-point
1. 这条直线是$y = mx$，其中$m = b/a$。将它代入方程：$x^3 - m^2x^2 - x = 0$。根为$0$、$a$，以及$r$的$x$。除以$x$后，多项式为$x^2 - m^2x - 1$，其根的乘积为$-1$。所以$x(r) = -1/a$，且
$$ r = \Bigl( -\frac{1}{a} , \ -\frac{b}{a^2} \Bigr) . $$
   有$r = q$当且仅当$a^2 = -1$，因为此时$-b/a^2 = b$。对于这些$q$，这条直线是$q$处的切线。当$b^2 = a^3 - a = -2a \ne 0$时，共有四个这样的点。
2. 设$p' + q' + r$为一条线截。所有线截都等价，因此$p' + q' + r \sim p + q + r$且$p' + q' \sim p + q$。反之，设$E = p' + q'$为有效除子，且$E \sim p + q$。则对线截$H = p + q + r$有$E + r \sim H$。所以$E + r = \operatorname{div} f + H$，其中$f \in L(H)$。设$L_0$为满足$\operatorname{div} L_0 = H$的线性形式。根据@thm:cdiv-plane-genus证明中的第1步，有$f = L/L_0$，其中$L$是线性形式。所以$E + r = \operatorname{div} L$。
:::

::: solution exr:cdiv-genus-two
1. 有$l(K) = 2$和$\deg K = 2$。$L(K)$中的非零元素给出一个有效典范除子，所以可以设$K \ge 0$。那么$1 \in L(K)$，且存在不恒定的$f \in L(K)$。其极点除子不超过$K$，所以其次数为$1$或$2$。若次数为$1$，则得到$C \cong \mathbb{P}^1$，其亏格为$0$。所以次数为$2$。
2. 设$f_j$的度数为$2$，并设$D_j$为其极点除子。则$\deg D_j = 2 = 2g - 2$，且由$1, f_j \in L(D_j)$得$l(D_j) \ge 2 = g$。由@lem:cdiv-canonical-test可知，两个$D_j$都是典范除子。因此$l(D_j) = 2$，函数$1, f_j$构成$L(D_j)$的一组基，且对某个$h$有$D_1 - D_2 = \operatorname{div} h$。映射$f \mapsto fh$是同构$L(D_1) \to L(D_2)$。因此$1 = h(c + df_1)$且$f_2 = h(a + bf_1)$，其中$a, b, c, d \in k$。作商即得结论。
3. 由@thm:cdiv-hurwitz得$2 = 2 \cdot (-2) + \sum(e_p - 1)$，且$e_p \le 2$。因此有$6$个分歧点。由于一根纤维中各指标之和为$2$，所以任意两个分歧点都不在同一纤维中。因此有$6$个分支点。
:::

::: solution exr:cdiv-embedding
*无基点。* 由@lem:cdiv-one-step可知，每个点至多使$l$减少$1$。由于$l(D - p - q) = l(D) - 2$，所以对每个$p$都有$l(D - p) = l(D) - 1$，并且
$$ L(D - p - q) \ne L(D - p) \ne L(D) \qquad \text{for all } p, q \in C . $$
此外$l(D) \ge 2$，所以$r \ge 1$。设$f_0, \dots, f_r$为$L(D)$中定义$\varphi = \varphi_D$的基。对线性形式$\Lambda = \sum a_iX_i$，令$f_\Lambda = \sum a_if_i$。若$\operatorname{ord}_pf_\Lambda > -n_p(D)$，也就是若$f_\Lambda \in L(D - p)$，则由@eq:cdiv-hyperplanes得$\Lambda(\varphi(p)) = 0$。

*单射。* 设$p \ne q$。选取不在$L(D - p - q)$中的$f_\Lambda \in L(D - p)$。那么它也不在$L(D - q)$中。因此超平面$\Lambda = 0$包含$\varphi(p)$，但不包含$\varphi(q)$。所以$\varphi$是单射。

*方向。* 选取$f_\Lambda \in L(D - p)$，它不在$L(D - 2p)$中；再选取$f_M \in L(D)$，它不在$L(D - p)$中。那么在$p$处，二者的阶分别为$-n_p(D) + 1$和$-n_p(D)$。$\mathbb{P}^r$上的有理函数$g = \Lambda/M$在$\varphi(p)$处正则，且$\varphi^*g = f_\Lambda/f_M$在$p$处的阶为$1$。

由@lem:cdiv-closed-embedding可知，$\varphi$是同构，映到光滑射影曲线$C'$上。这条曲线不在任何超平面内。由@eq:cdiv-hyperplanes可知，$\Lambda$在$C'$上的除子对应于$C$上的$\operatorname{div} f_\Lambda + D$，其次数为$\deg D$。
:::

::: solution exr:cdiv-genus-one-cubic
1. 由@cor:cdiv-canonical-degree可知，对$n \ge 1$有$l(nO) = n$。因此存在$x \in L(2O)$不在$L(O) = k$中，也存在$y \in L(3O)$不在$L(2O)$中。它们的极阶为$2$和$3$。函数$1, x, y, x^2, xy, x^3$的极阶为$0, 2, 3, 4, 5, 6$。这些函数线性无关，所以构成$L(6O)$的一组基。函数$y^2$属于$L(6O)$，不属于$L(5O)$。所以
$$ y^2 = c \, x^3 + \text{a combination of } xy, x^2, y, x, 1 \qquad \text{with } c \ne 0 . $$
   乘以$c^2$，并用$cx$和$cy$代替$x$和$y$。则$y^2$和$x^3$的系数为$1$，方程的形式为@eq:cdiv-weierstrass。
2. 函数$1, x, y$是$L(3O)$的一组基，且$3 = 2g + 1$。由@prop:cdiv-large-degree可知，$\varphi = [1 : x : y]$是同构，映到光滑曲线$C' \subseteq \mathbb{P}^2$上。@prop:cdiv-low-genus的证明表明，$C' = V(F)$，其中不可约多项式$F$的次数为$3$，且是光滑的。@eq:cdiv-weierstrass的齐次形式$G$在$C'$上为零。所以$F$整除$G$，且二者的次数均为$3$。因此$G$是$F$的常数倍，而$C'$是三次曲线$G = 0$。
3. 令$Y = y + \frac{1}{2}(a_1x + a_3)$。方程变为$Y^2 = h(x)$，其中$h$是次数为$3$的多项式。该坐标变换是射影变换，所以这个三次曲线也是光滑的。若$h$有重根$a$，则$Y^2 - h(x)$在曲线上的点$(a, 0)$处的两个偏导数$2Y$和$-h'(x)$都为$0$。所以$h$仅有单根。
:::

::: solution exr:cdiv-cubic-classes
1. *单射。* 若$p - O \sim q - O$，则$p \sim q$，且由@cor:cdiv-one-pole得$p = q$，因为$C$的亏格为$1$。*满射。* 设$E$的次数为$0$。$E + O$的次数为$1 \ge 2g - 1$，所以$l(E + O) = 1$。因此$E + O$等价于一个次数为$1$的有效除子，即一个点$p$，且$E \sim p - O$。该双射把$\operatorname{Cl}^0(C)$的群结构映到$C$上，且$O$对应于类$0$。
2. 群中有$p + q + r = 0$当且仅当作为除子有$p + q + r - 3O \sim 0$，也就是当且仅当除子$E = p + q + r$等价于$H = 3O$。线截等价于$H$。反之，设$E \sim H$。则$E = \operatorname{div} f + H$，其中$f \in L(H)$。由@thm:cdiv-plane-genus证明中的第1步，有$f = L/L_0$，其中$L$和$L_0$是线性形式，且$\operatorname{div} L_0 = H$。所以$E = \operatorname{div} L$是线截。
3. 无穷远直线给出$3O$，所以第2部分适用。对$p = (a, b)$，竖直线$x = a$给出$\operatorname{div}(x - az) = (a, b) + (a, -b) + O$。所以$-(a, b) = (a, -b)$。而$p + p = 0$意味着$p = -p$。这对$p = O$和$b = 0$都成立。四个点是$O$、$(0, 0)$、$(1, 0)$和$(-1, 0)$。
:::

::: solution exr:cdiv-lueroth
1. 若次数为$1$，则$\varphi^* : k(t) \to k(C)$是同构，且由@cor:cdiv-fields得$C \cong \mathbb{P}^1$。所以$g = 0$。
2. 设$n \ge 1$为次数。若$g' = 0$，则无需证明。设$g' \ge 1$。则$2g' - 2 \ge 0$，且@thm:cdiv-hurwitz给出
$$ 2g - 2 = n(2g' - 2) + \sum_p(e_p - 1) \ge 2g' - 2 . $$
   所以$g \ge g'$。当$C = \mathbb{P}^1$时，这表示$g' = 0$。
3. 取$z \in M$与$z \notin k$。则$k(t)$在$k(z)$上是有限的（@cor:cdiv-degree-zero），$M$也是如此。因此$M$在$k$上是有限生成的，超越次数为$1$。由@thm:cdiv-model可知，存在光滑射影曲线$C'$，满足$k(C') \cong M$。包含关系$M \subseteq k(t)$给出满射态射$\mathbb{P}^1 \to C'$（@cor:cdiv-fields）。由第2部分的$C'$可知，其亏格为$0$，所以由@prop:cdiv-low-genus得$C' \cong \mathbb{P}^1$。因此$M \cong k(\mathbb{P}^1)$，且$M = k(s)$，其中$s$是坐标的像。
:::

::: solution exr:cdiv-gaps
1. 数$n$是空缺，当且仅当$l(np) = l((n - 1)p)$成立。否则$l(np) = l((n - 1)p) + 1$。若$n - 1 \ge 2g - 1$，则两个值都由@cor:cdiv-canonical-degree推出，且两者不同。因此每个空缺都不超过$2g - 1$。对$g = 0$，没有空缺。设$g \ge 1$。我们有$l(0) = 1$和$l((2g - 1)p) = g$。所以从$0$到$2g - 1$的$2g - 1$步中，恰好有$g - 1$步提升$l$。其余$g$步是空缺。
2. 这里$g = 3$且$K = H$，所以$l(np) = n - 2 + l(H - np)$，所有空缺都不超过$5$。在@thm:cdiv-plane-genus的证明第1步中，$l(H - np)$是满足$\operatorname{ord}_pL \ge n$的线性形式$L$所成空间的维数。对$n = 1$，这是$2$；对$n = 2$，这是$1$。对$n \ge 3$，若$n \le m$，则为$1$；若$n > m$，则为$0$。

   | $m$ | $l(np)$ for $n = 0, 1, 2, 3, 4, 5$ | 缺失 |
   | --- | --- | --- |
   | $2$ | $1, 1, 1, 1, 2, 3$ | $1, 2, 3$ |
   | $3$ | $1, 1, 1, 2, 2, 3$ | $1, 2, 4$ |
   | $4$ | $1, 1, 1, 2, 3, 3$ | $1, 2, 5$ |
:::

::: solution exr:cdiv-clifford
1. 若$f \in L(D)$和$f' \in L(K - D)$都不为$0$，则$\operatorname{div}(ff') + K = (\operatorname{div} f + D) + (\operatorname{div} f' + K - D) \ge 0$。因此$ff'$是$L(K)$的非零元素，且$\dim L(K) = g$。在坐标下，该映射由没有公共零点的双线性形式给出。所以它是 Segre 映射（@prop:mrat-segre）与由线性形式给出的映射的复合，因而是态射（@prop:mrat-forms）。记$E = \operatorname{div} f + D$，并记$E' = \operatorname{div} f' + K - D$。这两个有效除子确定$[f]$和$[f']$。像点确定有效除子$E + E'$。有效除子写成两个有效除子之和的方式只有有限多种。因此纤维是有限的。
2. 簇（variety）$X = \mathbb{P}^r \times \mathbb{P}^s$不可约，维数为$r + s$（@prop:vdim-product）。它在$\mathbb{P}^{g - 1}$中的像$Y$是闭的（@cor:mrat-image），且不可约。由于纤维有限，故$\dim Y = r + s$（@thm:vdim-fibres）。所以$r + s \le g - 1$，即$l(D) + l(K - D) \le g + 1$。加入黎曼–罗赫定理$l(D) - l(K - D) = \deg D + 1 - g$，得$2 \, l(D) \le \deg D + 2$。
3. 亏格为$m$，且$K = (2m - 2)O$。所以$K - D = (2m - 2 - 2j)O$有效，假设成立。空间$L(2jO)$有基$1, x, \dots, x^j$，因为$y$有$2m + 1 > 2j$阶极点。所以$l(D) = j + 1 = \frac{1}{2}\deg D + 1$。
:::

::: solution exr:cdiv-tate
称线性映射的像为有限维时，它具有*有限秩*。迹在$A \to A$的有限秩映射上是线性的。若$X : U \to U'$和$Y : U' \to U$线性，且其中之一有限秩，则$\operatorname{Tr}(XY) = \operatorname{Tr}(YX)$。只需对秩为$1$的映射证明这一点；此时两边是同一线性形式的同一值。

1. $1 - \pi$的核是$A$。所以映射$(1 - \pi)g : A \to V$的像同构于$(gA + A)/A$，且对所有$g \in k(C)$，该映射有限秩。对$a \in A$，有$T_fT_g(a) = \pi f\pi g a = \pi fga - \pi f(1 - \pi)ga$。由于$fg = gf$，
$$ [T_f, T_g] = \pi g(1 - \pi)f - \pi f(1 - \pi)g \qquad \text{on } A , $$
   且两项都有限秩。

   *$\pi$的独立性。* 设$\pi'$是另一个投影，且$T'_f = T_f + X_f$，于是在$A$上有$X_f = (\pi' - \pi)f$。映射$\pi' - \pi$在$A$上是$0$，且$(fA + A)/A$有限维。所以$X_f$有限秩。于是$[T'_f, T'_g] - [T_f, T_g] = [X_f, T_g] + [T_f, X_g] + [X_f, X_g]$，且每个有限秩映射的交换子，其迹为$0$。

   *有限变化。* 设$\pi' : V \to A'$和$\rho : A' \to A$为投影算子，取$\pi = \rho\pi'$等于$A$。设$T'_f$属于$A'$。映射$T_f\rho$在$A'$上的作用与$T'_f$相差一个有限秩的映射：在$A$上，其差为$(1 - \rho)\pi'f$，且$1 - \rho$在$A'$上的限制具有有限秩。$\rho$的核是有限维的。如前所述，$\operatorname{Tr}[T'_f, T'_g] = \operatorname{Tr}[T_f\rho, T_g\rho]$。由于$\rho$在$A$上是恒等映射，故$[T_f\rho, T_g\rho] = [T_f, T_g]\rho$，其迹为$R_A(f, g)$。

2. 选取补空间：$V = V_1 \oplus V_2 \oplus V_3 \oplus V_4$，其中$A \cap B = V_1$，$A = V_1 \oplus V_2$且$B = V_1 \oplus V_3$。则$A + B = V_1 \oplus V_2 \oplus V_3$。令$e_i$为到$V_i$的投影。对指标集$I$，令$V_I$为所有满足$i \in I$的$V_i$之和。它稳定，当且仅当对所有$f$、$i \in I$和$j \notin I$，$e_jfe_i$都有限秩。对$A$，这些是数对$(i, j) = (1, 3), (1, 4), (2, 3), (2, 4)$；对$B$，是数对$(1, 2), (1, 4), (3, 2), (3, 4)$。对$A \cap B$，数对是$(1, 2), (1, 3), (1, 4)$；对$A + B$，是$(1, 4), (2, 4), (3, 4)$。它们都在前两个列表中。所以$A \cap B$和$A + B$稳定。对列表中的每个数对，令
$$ c_{ij} = \operatorname{Tr}(e_ige_jfe_i) - \operatorname{Tr}(e_ife_jge_i) . $$
   由第1部分中$[T_f, T_g]$的公式，$R_{V_I}(f, g)$是满足$i \in I$和$j \notin I$的$c_{ij}$之和。所以
$$ R_A + R_B - R_{A \cap B} - R_{A + B} = c_{23} + c_{32} . $$
   对数对$(2, 3)$和$(3, 2)$，四个块都有限秩。我们有$\operatorname{Tr}(e_2ge_3 \cdot e_3fe_2) = \operatorname{Tr}(e_3fe_2 \cdot e_2ge_3)$，将$f$和$g$互换也同样成立。所以$c_{23} + c_{32} = 0$。

3. 记$\mathcal{O} = \mathcal{O}_{C,p}$。它稳定，因为$f\mathcal{O} = t^n\mathcal{O}$，其中$n = \operatorname{ord}_pf$。$k(C)$的每个元素都可唯一地写成$\mathcal{O}$中一个元素与$t^{-1}, t^{-2}, \dots$的线性组合之和。令$\pi$为到第一部分的投影。

   *$t$的幂。* 设$f = t^i$，$g = t^j$，考察$Z = \pi g(1 - \pi)f$在$\mathcal{O}$上的作用。若$i \ge 0$，则$Z = 0$。设$i < 0$。则$Z$在$t^{-i}\mathcal{O}$上为$0$。对$0 \le n < -i$，它把$t^n$映到$t^{n + i + j}$或$0$。所以若$i + j \ne 0$，其迹为$0$；若$i + j = 0$，其迹为$-i$。同样可求$\pi f(1 - \pi)g$的迹。所以若$i + j \ne 0$，则$R(t^i, t^j) = 0$。若$i + j = 0$，则$R(t^i, t^j) = \max(-i, 0) - \max(-j, 0) = j$。$t^{-1}$在$t^i \cdot jt^{j - 1}$中的系数是同一个数。

   *小项。* 设$\operatorname{ord}_pf + \operatorname{ord}_pg \ge 1$。我们证明$R(f, g) = 0$。若两个阶都至少为$0$，则$T_f$和$T_g$都是乘法，且可交换。由于$R(f, g) = -R(g, f)$，现在可设$\operatorname{ord}_pf = M > 0$、$\operatorname{ord}_pg = -m < 0$，且$M > m$。则$(1 - \pi)f = 0$在$\mathcal{O}$上成立。设$Y = \pi f(1 - \pi)g$。对$n \ge m$，它在$t^n\mathcal{O}$上为$0$。对$0 \le n < m$，映射$(1 - \pi)g$把$t^n\mathcal{O}$映入$t^{n - m}\mathcal{O}$，而$Y$把它映入$t^{n - m + M}\mathcal{O} \subseteq t^{n + 1}\mathcal{O}$。所以$Y$幂零，迹为$0$。$t^{-1}$在$f \, dg/dt$中的系数也是$0$，因为该函数的阶至少为$\operatorname{ord}_pf + \operatorname{ord}_pg - 1 \ge 0$。

   *所有函数。* 两边关于$f$和$g$都是双线性的。我们分出$f$和$g$的洛朗级数的有限项。其余部分由第二种情况处理，第一种情况则完成证明。

4. 设$\omega = h \, dt = h_1 \, ds$，有两个一致化参数$t$和$s$。则$h_1 = h \, dt/ds$。对$f = h$和$g = t$应用第3部分，一次用一致化参数$t$，一次用$s$。数$R_{\mathcal{O}}(h, t)$是$t^{-1}$在$h$中的系数，也是$s^{-1}$在$h \, dt/ds = h_1$中的系数。所以两个留数相等。同样的论证表明，对所有$f, g \in k(C)$，$\operatorname{Res}_p(f \, dg) = R_{\mathcal{O}}(f, g)$成立。

5. *局部部分。* 空间$A = \mathcal{R}(0)$是稳定的，因为$f\mathcal{R}(0) = \mathcal{R}(-\operatorname{div} f)$和$\dim_k \mathcal{R}(E)/\mathcal{R}(D)$在$D \le E$处是有限的。我们在每个点上使用一个投影$\pi_p : k(C) \to \mathcal{O}_{C,p}$，这些投影构成一个投影$\pi : \mathcal{R} \to \mathcal{R}(0)$。然后$T_f$和$T_g$分别在每个点上作用。如果$f$和$g$在$p$处是正则的，那么它们在$p$处的部分可交换。这在所有但有限多个$p$处成立。所以
$$ R_{\mathcal{R}(0)}(f, g) = \sum_{p \in C} R_{\mathcal{O}_{C,p}}(f, g) = \sum_{p \in C}\operatorname{Res}_p(f \, dg) . $$

   *整体部分。* 在$B = k(C)$和$V = \mathcal{R}$上，映射$T_f$都是乘法。所以$R_B = R_V = 0$。空间$A \cap B = L(0) = k$有限维，由从空间$0$的有限变更，得$R_{A \cap B} = 0$。由@prop:cdiv-index，空间$A + B = \mathcal{R}(0) + k(C)$在$\mathcal{R}$中的余维为$i(0) = g$，所以$R_{A + B} = R_V = 0$。由第2部分，$R_A = 0$。由局部部分的公式，$f \, dg$的留数之和为$0$。每个有理微分都可写成$f \, dx$，其中$x$固定，且$dx \ne 0$。
:::

::: solution exr:cdiv-count-points
1. 对每个$x$，满足$y^2 = x^3 + ax + b$的$y$的个数为$0$、$1$或$2$。

```go file=examples/G7/divisors/divisors.go region=count
// Counts returns, for all smooth cubics y^2 = x^3 + ax + b over F_p with
// p > 3, how often each number of points occurs. The point O is counted.
func Counts(p int) map[int]int {
    r := map[int]int{}
    for a := 0; a < p; a++ {
        for b := 0; b < p; b++ {
            if (4*a*a*a+27*b*b)%p == 0 {
                continue // x^3 + ax + b has a double root
            }
            c, n := Curve{p, Poly{b, a, 0, 1}}, 1
            for x := 0; x < p; x++ {
                n += len(c.Over(x))
            }
            r[n]++
        }
    }
    return r
}
```

   对于$p = 13$有$156$条光滑三次曲线。

   | $n$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ | $18$ | $19$ | $20$ | $21$ |
   | ------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
   |椭圆曲线|$2$|$9$|$8$|$15$|$6$|$20$|$12$|$12$|$12$|$20$|$6$|$15$|$8$|$9$|$2$|

   所有$n$都满足$\lvert n - 14 \rvert \le 7 < 2\sqrt{13}$。
2. 三次曲线光滑当且仅当$h = x^3 + ax + b$仅有单根。多项式$h$若有重根$c$，则为$(x - c)^2(x + 2c)$，因为根的和为$0$。所以$a = -3c^2$且$b = 2c^3$。根$c$位于$\mathbb{F}_p$：若$a \ne 0$，则$c = -3b/(2a)$；若$a = 0$，则$c = 0$。不同的$c$对应不同的数对，由同一公式得出。因此，具有重根的数对有$p$个，其余的有$p^2 - p$个。对于$p = 13$，此结果为$156$，如第一部分所述。
3. 对于$x \in \mathbb{F}_p$设$h(x) = x^3 + ax + b$和$h_c(x) = x^3 + c^2ax + c^3b$。则$h_c(cx) = c^3h(x)$，且$c^3$不是平方数。若$h(x) = 0$，两条曲线在$x$和$cx$上各有一个点。若$h(x) \ne 0$，则$h(x)$和$c^3h(x)$中恰好一个是平方数。因此一条曲线有两个点，另一条没有点。所有情况下总和为$2$。加上两个点$O$，总数为$2p + 2$。

   映射$(a, b) \mapsto (c^2a, c^3b)$是光滑三次曲线集合的双射。因此，表中数字$n$和$28 - n$出现次数相等，平均值为$14$。
:::

::: solution exr:cdiv-lean
写出$f = a/b$，其中$a, b \in R$非零。由$R$的理想结构可知，有$a = ut^m$和$b = vt^n$，其单位分别为$u, v$和$m, n \ge 0$。因此$f = uv^{-1}t^{m - n}$。

```lean
import Mathlib.RingTheory.DiscreteValuationRing.Basic

example {R M : Type*} [CommRing R] [IsDomain R] [IsDiscreteValuationRing R]
    [Field M] [Algebra R M] [IsFractionRing R M] {t : R} (ht : Irreducible t)
    {f : M} (hf : f ≠ 0) :
    ∃ (n : ℤ) (u : Rˣ), f = algebraMap R M u * algebraMap R M t ^ n := by
  obtain ⟨a, b, hb, rfl⟩ := IsFractionRing.div_surjective (A := R) f
  have ha : a ≠ 0 := by
    rintro rfl
    simp at hf
  have hb0 : b ≠ 0 := nonZeroDivisors.ne_zero hb
  obtain ⟨m, u, rfl⟩ := IsDiscreteValuationRing.eq_unit_mul_pow_irreducible ha ht
  obtain ⟨n, v, rfl⟩ := IsDiscreteValuationRing.eq_unit_mul_pow_irreducible hb0 ht
  have htM : algebraMap R M t ≠ 0 := by
    simpa using ht.ne_zero
  have hv : algebraMap R M v ≠ 0 := by
    simp
  have hinv : algebraMap R M ((v⁻¹ : Rˣ) : R) * algebraMap R M v = 1 := by
    rw [← map_mul, ← Units.val_mul, inv_mul_cancel, Units.val_one, map_one]
  refine ⟨m - n, u * v⁻¹, ?_⟩
  rw [zpow_sub₀ htM, zpow_natCast, zpow_natCast, Units.val_mul, map_mul, map_mul,
    map_mul, map_pow, map_pow, div_eq_iff (mul_ne_zero hv (pow_ne_zero n htM))]
  field_simp
  linear_combination -hinv
```

前几行写出$f = a/b$，并把$a$和$b$替换为一个单位元乘以一个幂。其余部分是$v^{-1}v = 1$在$M$中的计算。
:::
