---
title: 典范曲线与平面曲线
---

到目前为止的嵌入都依赖于一个除子。亏格为$g \geq 2$的曲面的全纯微分给出一个到射影空间的映射，无需任何选择。

## 典范映射

::: definition def:acrv-canonical-map (典范映射) {lean="none: the definition needs that the canonical system has no base points, which rests on the Riemann-Roch theorem, and maps to projective space, and Mathlib has neither"}
设$X$为一个亏格为$g \geq 2$的紧黎曼面，$\omega_1, \dots, \omega_g$为$\Omega(X)$的一个基。黎曼面$X$的**典范映射**是全纯映射
$$ \varphi_K \colon X \to \mathbb{P}^{g - 1} , \qquad \varphi_K(p) = (\omega_1(p) : \dots : \omega_g(p)) , $$ {#eq:acrv-canonical-map}
其中在$p$附近的一张坐标图$z$里，微分$\omega_j = F_j \, dz$换成$F_j$。若$\varphi_K$是嵌入，其像是一条*典范曲线*。
:::

在另一张坐标图里，所有$F_j$乘以同一个因子；由@prop:rroc-canonical可知，$F_j$没有公共零点。对非零的$\omega \in \Omega(X)$，令$K = \operatorname{div} \omega$。则$f \mapsto f \omega$是从$L(K)$到$\Omega(X)$的同构，因此$\varphi_K$是第5.6节意义下线性系$|K|$的映射。该线性系没有基点。换一个基，$\varphi_K$只相差一个线性映射。

::: theorem thm:acrv-canonical (典范映射) {lean="none: the proof uses the canonical map and the Riemann-Roch theorem, which Mathlib does not have"}
设$X$为亏格$g \geq 2$的紧黎曼面。典范映射是嵌入，当且仅当$X$不是超椭圆的。
:::

::: proof
因为$|K|$无基点，所以$\varphi_K$是嵌入当且仅当对所有$p, q \in X$都有$l(K - p - q) = g - 2$（@prop:acrv-separate）。由@thm:rroc-riemann-roch，$l(p + q) - l(K - p - q) = 3 - g$。所以该条件说的是：对所有$p, q$都有$l(p + q) = 1$。若它不成立，则存在函数$f$，它在$L(p + q)$中不是常数。它的次数是$1$或$2$，并且由@cor:brc-simple-pole可知它不是$1$，因为$g \neq 0$。所以$X$是超椭圆曲线。反之，若$f$的次数为$2$，其极点为$p, q$，则$1, f \in L(p + q)$且$l(p + q) \geq 2$。
:::

::: proposition prop:acrv-hyperelliptic-canonical (超椭圆情形) {lean="none: the proof uses the theorem on the canonical map, which rests on the Riemann-Roch theorem that Mathlib does not have"}
设$X$为亏格为$g \geq 2$的双有理曲面，设$f$为在$X$上的次数为$2$的函数。在$\Omega(X)$的一个适当基底下，
$$ \varphi_K = (1 : f : f^2 : \dots : f^{g - 1}) . $$ {#eq:acrv-hyperelliptic-canonical}
所以$\varphi_K$是先取$f$，再把$\mathbb{P}^1$嵌入为次数为$g - 1$的有理正规曲线。函数$X$上次数为$2$的其他函数都可写成$(af + b)/(cf + e)$，其中$ae - bc \neq 0$成立。
:::

::: proof
设$E$为$f$的极点除子，次数为$2$。函数$1, f, \dots, f^{g - 1}$属于$L((g - 1) E)$且线性无关，所以$l((g - 1) E) \geq g$。由@thm:rroc-riemann-roch得$l(K - (g - 1) E) = l((g - 1) E) - 2(g - 1) - 1 + g \geq 1$。除子$K - (g - 1) E$的次数为$0$，其空间$L$中的非零函数说明它等价于一个次数为$0$的有效除子。所以$K \sim (g - 1) E$，且$l((g - 1) E) = l(K) = g$。这$g$个函数是$L((g - 1) E)$的一组基。等价除子的映射只相差一个线性映射，因为对函数$u$有$L(D') = u L(D)$。这就得到@eq:acrv-hyperelliptic-canonical；第二条结论是@ex:divl-rational-normal-curve。

设$f'$是另一个次数为$2$的函数。函数$f$与$f'$的纤维都是函数$\varphi_K$的纤维，因此$f' = m \circ f$与$\mathbb{P}^1$上的双射$m$。在$\mathbb{P}^1$上某一点且该点不是$f$的分支点附近，$m$是$f'$与$f$的局部反函数的复合，因此它是全纯的。它是一个同胚，因为$f$与$f'$是开集且连续。所以它的其余奇点是可去奇点，$m$是$\mathbb{P}^1$（@thm:rsurf-automorphisms）的一个自同构。
:::

当$g = 2$时，目标是$\mathbb{P}^1$，$\varphi_K$是次数为$2$的函数。所以亏格为$2$的曲面都是超椭圆的，如@prop:rroc-genus-two所示。当$y^2 = h(x)$时，基是$x^j \, dx/y$，其中$0 \leq j \leq g - 1$且@prop:sdf-hyperelliptic-differentials。当$g = 3$时，像是一条圆锥曲线，被覆盖两次（@fig:acrv-canonical-hyperelliptic）。

::: figure fig:acrv-canonical-hyperelliptic {fig=g6-acrv-canonical-hyperelliptic width=0.8}
$y^2 = - (x^2 - 1)(x^2 - 4)(x^2 - 9)(x^2 - 16)$的典范映射，属数为$3$，绘制了实点。上方是带有四个卵形的实曲线；$y$轴被压缩。下方是图像$(1 : x : x^2)$，一个圆锥曲线。具有相同$x$的两个点映射到圆锥曲线上的同一个点。粗弧是卵形的像。
:::

::: proposition prop:acrv-genus-three (亏格 3) {lean="none: the proof uses the theorem on the canonical map, which rests on the Riemann-Roch theorem that Mathlib does not have"}
设$X$为亏格$3$的紧黎曼面，且它不是超椭圆的。它的典范映射是到一条光滑射影平面曲线的双全纯映射，该曲线的次数为$4$。
:::

::: proof
由@thm:acrv-canonical可知，$\varphi_K \colon X \to \mathbb{P}^2$是一个嵌入。设$L_0, L_1$是$\varphi_K(X)$上的线性形式，且它们没有公共零点。由@thm:divl-linear-system-map的第3部分可知，这些线性形式来自$f_0, f_1 \in L(K)$，使得有效除子$D_j = \operatorname{div} f_j + K$没有公共点。因此，$D_0$是函数$L_1/L_0 = f_1/f_0$极点的除子，该函数的次数为$\deg K = 4$。该结论为@lem:acrv-plane-image。
:::

## 光滑平面曲线

第2章通过数分支点求出了光滑平面曲线的亏格。典范除子给出另一种看法。设$C$是次数为$d$的光滑射影平面曲线$F = 0$，坐标为$(x : y : z)$。设$L = 0$是一条直线，在整个$C$上$L$不恒为$0$。它的除子$H$在$C$上每一点处的阶，就是$L/L'$的零点阶，其中$L'$是一个在线性系中各点都不恒为$0$的线性形式。

::: proposition prop:acrv-plane-genus (平面曲线的典范除子) {lean="none: the proof uses the differentials on a plane curve and the normalization of a plane curve, which Mathlib does not have"}
设$C$是次数为$d$的光滑射影平面曲线，$H$是一条直线的除子。则$\deg H = d$，且$(d - 3) H$是典范除子。所以$C$的亏格$g$满足$2g - 2 = d(d - 3)$，即
$$ g = \frac{(d - 1)(d - 2)}{2} . $$ {#eq:acrv-plane-genus}
:::

::: proof
两条直线的除子相差一个除子$L_1/L_2$，所以可以任选一条直线。选取坐标使$(0 : 1 : 0) \notin C$，令$H$为$z = 0$的除子。则$f(x, y) = F(x, y, 1)$作为$y$中的函数，次数为$d$，首项系数为常数。函数$x$在$C$上的次数为$d$。在$z = 0$处有$x \neq 0$，所以$H$是$x$的极点除子，且$\deg H = d$。令$\omega = dx/f_y$。函数$f_y$在整个$C$上不是$0$，因为$y$在一般$x$上的$d$个值互不相同。因此$\omega$有定义，且不是$0$。

*满足$z \neq 0$的点。* 由$f_x \, dx + f_y \, dy = 0$也可得到$\omega = - dy/f_x$。在$f_y \neq 0$处，$x$是一张坐标图。在$f_x \neq 0$处，$y$是一张坐标图。所以$\omega$在这里既无零点也无极点。

*满足$z = 0$的点。* 这里$x \neq 0$，我们用$u = 1/x$、$v = y/x$和$\hat{f}(u, v) = F(1, v, u)$。由$f(x, y) = x^d \hat{f}(u, v)$得$f_y = x^{d - 1} \hat{f}_v$和$dx = - du/u^2$，所以$\omega = - u^{d - 3} \, du/\hat{f}_v$。与前面一样，$du/\hat{f}_v$既无零点也无极点。函数$u = z/x$在每个这样的点$p$处的阶为$H(p)$。所以$\operatorname{div} \omega = (d - 3) H$。由@thm:sdf-degree知，其次数为$2g - 2$。
:::

这就是**平面曲线的亏格公式**。$d = 1, 2, 3, 4, 5, 6$时的值为$0, 0, 1, 3, 6, 10$。

::: proposition prop:acrv-not-plane (亏格 2 不是平面曲线) {lean="none: the proof uses the genus of a smooth plane curve, which Mathlib does not have"}
亏格为$2$的任何紧黎曼面都不与光滑射影平面曲线双全纯同构。
:::

::: proof
当$d = 1$时，亏格为$0$。当$d \geq 2$时，数$(d - 1)(d - 2)/2$随$d$增大，并且在$d = 3$处从$1$跳到$d = 4$处的$3$。
:::

当$d = 4$时，除子$H$是典范除子。函数$x, y, 1$在$L(H)$中线性无关，因为$C$不在任何一条直线上，且$l(H) = 3$。所以包含映射$C \to \mathbb{P}^2$在适当的基下就是典范映射：每条光滑平面四次曲线都是自身的典范曲线。由@thm:acrv-canonical知它不是超椭圆的。所以亏格为$3$的曲面中，非超椭圆的正是光滑平面四次曲线。

::: example ex:acrv-klein-canonical (克莱因四次曲线的微分)
对于$f = x^3 y + y^3 + x$，全纯微分是$P \, dx/f_y$，其中$\deg P \leq 1$（@prop:rroc-plane-differentials）。当$f_y = x^3 + 3 y^2$时，基$\omega_1 = x \, dx/f_y$、$\omega_2 = y \, dx/f_y$、$\omega_3 = dx/f_y$给出$\varphi_K = (x : y : 1)$。因此，齐次坐标就是这三个微分，至多相差一个公共因子。直线$x = 0$与曲线相交于$y^3 z = 0$。在$(0 : 0 : 1)$附近，有$x = - y^3 + \cdots$；在$(0 : 1 : 0)$附近，坐标$x$是一个局部坐标图。所以$\operatorname{div} \omega_1 = 3 (0 : 0 : 1) + (0 : 1 : 0)$，次数为$4 = 2g - 2$。曲面上的一个自同构通过可逆线性变换作用于$\Omega(X)$。因此，克莱因四次曲线的每个自同构都是$\mathbb{P}^2$上某个线性变换的限制。
:::

## 平面曲线的奇点

设$F$是关于$x, y, z$的不可约齐次多项式，次数为$d$。令$C$为它在$\mathbb{P}^2$中的零点集。若点$C$满足$\nabla F = 0$，则称该点为奇点。我们假设$f(x, y) = F(x, y, 1)$关于$y$的次数为正；这可以通过线性坐标变换做到。令$X$为由$f$得到的@thm:brc-algebraic-function的紧致曲面，并令$\nu = (x : y : 1) \colon X \to \mathbb{P}^2$。$X$与$\nu$的组合是$C$的*正规化*。

::: lemma lem:acrv-normalization (正规化) {lean="none: the proof uses the theorem that a compact Riemann surface is an algebraic curve, which Mathlib does not have"}
$\nu$的像为$C$，且$\nu$在有限集外是单射的。在非奇点的点$q \in C$处，有且仅有一个$X$的点，且$\nu$将该点的邻域双全纯地映射到$C$中$q$的邻域上。
:::

::: proof
在$X$上，$F(x, y, 1) = 0$，所以$\nu(X) \subseteq C$。设$G$是在$\nu(X)$上恒为零的齐次多项式。由@thm:acrv-primitive知，$f$整除$G(x, y, 1)$。由于$z$不整除$F$，故$F$整除$G$。因此$G$在$C$上恒为零。由@thm:acrv-algebraic的第 1 部分知，$C \subseteq \nu(X)$。在$X$的有限多个点之外，一个点由它在$(x, y)$处的值唯一确定。

在非奇点$q$附近，由@thm:rsurf-affine-curve在仿射坐标图中的应用，$C$是黎曼面。在$q$上方的点$p$处，映射$\nu$到该面的全纯映射是非常数的，因此其像包含$q$的一个邻域。若$q$上方有两个点，或$\nu$在$p$处的重数至少为$2$，则$C$上有无穷多个点有两个原像。
:::

域$\mathcal{M}(X)$由坐标的商生成，因此其他坐标由@thm:acrv-equivalence给出一个双全纯曲面。曲线$y^2 = h(x)$的闭包表明，奇点可能使亏格低于$(d - 1)(d - 2)/2$。为了衡量这一损失，我们比较奇点附近的两个函数环。

::: definition def:acrv-delta (一点的δ值) {lean="none: the definition counts the points of the normalization over a singular point, and Mathlib has no normalization of a plane curve as a Riemann surface"}
设$q \in C$。令$p_1, \dots, p_r$为$X$在$q$上方的点。令$a, b$为$\mathbb{P}^2$中以$q$为中心的仿射坐标。设$\tilde{\mathcal{O}}$为所有$r$元组$(h_1, \dots, h_r)$构成的环，其中$h_i$是$X$上全纯函数在$p_i$处的芽。设$\mathcal{O} \subseteq \tilde{\mathcal{O}}$为下述元组的子环：元组中的每个分量都是同一个二元收敛幂级数$H$的芽$H(a, b) \circ \nu$在$p_i$处的芽。那么
$$ \delta_q = \dim_{\mathbb{C}} \tilde{\mathcal{O}}/\mathcal{O} . $$ {#eq:acrv-delta}
:::

在非奇点处，$a$或$b$是唯一的点$p_1$处的坐标图，所以$\delta_q = 0$。*节点*是这样一个点$q$：它有$X$中两个点$p_1, p_2$在其上方，并且$\nu$在这两个点处都是浸入，而且这两处的切线不同。

::: proposition prop:acrv-nodes (节点) {lean="none: the proof uses the number delta of a point and the genus of a plane curve, which Mathlib does not have"}
一个节点有$\delta_q = 1$。如果$C$的所有奇点都是节点，并且共有$k$个，那么$X$的亏格为$(d - 1)(d - 2)/2 - k$。
:::

::: proof
*数$\delta$。* 选择$a, b$，使得在$p_1$处的切线为$b = 0$，在$p_2$处的切线为$a = 0$。在$p_1$附近，像是一条图$b = \beta(a)$，且$\beta'(0) = 0$；在$p_2$附近，像是$a = \alpha(b)$，且$\alpha'(0) = 0$。由反函数定理，$a_1 = a - \alpha(b)$和$b_1 = b - \beta(a)$是$\mathbb{C}^2$在$0$附近的全纯坐标。关于$a, b$的幂级数就是关于$a_1, b_1$的幂级数。在$p_1$附近有$b_1 = 0$，且$a_1$是坐标图。在$p_2$附近有$a_1 = 0$，且$b_1$是坐标图。因此，一对$(h_1, h_2)$与$h_1(p_1) = h_2(p_2) = c$就是一对$H = h_1(a_1) + h_2(b_1) - c$。$\mathcal{O}$中的每一对在$p_1$和$p_2$处的值都相等。所以$\mathcal{O}$由一个线性条件给出，且$\delta_q = 1$。

*亏格。* 选择坐标，使得$(0 : 1 : 0) \notin C$、没有节点在$z = 0$上，且节点处任何分支的切线都不经过$(0 : 1 : 0)$。令$\omega = dx/f_y$在$X$上。由@lem:acrv-normalization，@prop:acrv-plane-genus的证明在$X$中不在节点上方的点处成立。函数$x$在$X$上的次数为$d$，因此这些点对$\operatorname{div} \omega$的次数贡献$d(d - 3)$。令$p_1, p_2$在节点$(x_0, y_0)$上方。在那里，$x$在这两点处都是坐标图，且在其附近有$y = y_1(x)$和$y = y_2(x)$，其中$y_1'(x_0) \neq y_2'(x_0)$。对于$x_0$附近的$t$，令$p_1(t), \dots, p_d(t)$为$t$上方的点。那么
$$ f(t, T) = A \prod_{i = 1}^d (T - y(p_i(t))) $$ {#eq:acrv-node-product}
对一般的 $t$，由 $X$ 的定义，有常数 $A \neq 0$；对所有 $t$，由连续性成立。所以在 $T = y_1(t)$ 处有 $f_y = A (y_1(t) - y_2(t)) \prod_{i \geq 3} (y_1(t) - y(p_i(t)))$。第一个因子在 $x_0$ 处有单零点。其余因子在那里不为 $0$，因为只有 $p_1$ 和 $p_2$ 位于节点上方。所以 $\omega$ 在 $p_1$ 处有单极点，同样在 $p_2$ 处也有。因此 $2g - 2 = d(d - 3) - 2k$。
:::

例如，@fig:acrv-projection中的三次曲线$y^2 = x^3 + x^2$有一个节点，其正规化为$\mathbb{P}^1$，亏格为$1 - 1 = 0$。

对每条次数为$d$的不可约平面曲线$C$，各数$\delta_q$都是有限的，并且
$$ g = \frac{(d - 1)(d - 2)}{2} - \sum_{q} \delta_q , $$ {#eq:acrv-delta-genus}
其中求和项为奇点。我们陈述这个一般公式而不给出证明；它通常被称为诺特公式@kirwan1992。@alg:acrv-genus中使用了该公式。在下一个例子中计算了$\delta$，且已知亏格，因此可以检验该公式。

::: proposition prop:acrv-hyperelliptic-closure (亏格为 2 的曲面的闭包)
曲线$y^2 = x^5 - 1$的射影闭包$C$是$y^2 z^3 = x^5 - z^5$，它有一个奇点$q = (0 : 1 : 0)$。该奇点上方有$X$的一个点，且$\delta_q = 4$。
:::

::: proof
设$F = y^2 z^3 - x^5 + z^5$。那么$F_x = -5 x^4$、$F_y = 2 y z^3$、$F_z = 3 y^2 z^2 + 5 z^4$。在公共零点处$x = 0$。若$z \neq 0$，则$y = 0$和$F_z = 5 z^4 \neq 0$。因此$z = 0$，该点是$q$，它在$C$上。正规化$X$是曲面$y^2 = x^5 - 1$，并且只有$\infty$在$q$上方。

在$q$处的仿射坐标是$a = x/y$和$b = z/y = 1/y$。在$\infty$处，它们的阶为$-2 + 5 = 3$和$5$。单项式$a^i b^j$的阶为$3i + 5j$。这些阶为
$$ 0, \ 3, \ 5, \ 6, \ 8, \ 9, \ 10, \ 11, \dots , $$ {#eq:acrv-semigroup}
所有整数$m \geq 0$，但$1, 2, 4, 7$除外。设$\tilde{\mathcal{O}}_8$为在$\infty$处阶至少为$8$的芽构成的空间。

*$\tilde{\mathcal{O}}_8 \subseteq \mathcal{O}$。* 令$s$是$\infty$处的坐标图，其中$s^3 = a$。把$s$中的幂级数的指数按模$3$的余数分组，可以看出$\tilde{\mathcal{O}}_8$中每个芽都可写成$A_1(a) s^8 + A_2(a) s^9 + A_3(a) s^{10}$，其中$A_i$是收敛幂级数。$\mathcal{O}$中的芽$e_1 = ab$、$e_2 = a^3$、$e_3 = b^2$的阶为$8, 9, 10$。把它们写成这种形式。九个系数的矩阵在$a = 0$处是三角形矩阵，且对角元非零。因此它有逆矩阵，其元素是$a$中的收敛幂级数。所以$s^8, s^9, s^{10}$是$e_1, e_2, e_3$的组合，系数为这种收敛幂级数，因而它们属于$\mathcal{O}$。

*维数。* 空间$\tilde{\mathcal{O}}/\tilde{\mathcal{O}}_8$的维数为$8$。$\mathcal{O}$在其中的像是阶小于$8$的单项式的张成空间，这些单项式是$1, a, b, a^2$。它们的阶$0, 3, 5, 6$各不相同，因此线性无关。所以$\delta_q = 8 - 4 = 4$。
:::

::: lean prop:acrv-hyperelliptic-closure
:::

次数是$5$，而@eq:acrv-delta-genus给出$6 - 4 = 2$，即$X$的已知亏格。这里$\delta$是@eq:acrv-semigroup中*缺口*$1, 2, 4, 7$的个数。靠近$q$的方程是$b^3 = a^5 - b^5$，尖点$b^3 = a^5$具有相同的$\delta$（@exr:acrv-cusp）。

::: algorithm alg:acrv-genus (平面曲线的亏格)
输入：不可约平面曲线$C$的次数$d \geq 1$，以及它的奇点对应的数$\delta_q$。

输出：$C$的正规化的亏格，或报错。

1. 设 $g = (d - 1)(d - 2)/2$。
2. 每个奇点$q$处，用$g$减去$\delta_q$。
3. 若$g < 0$，报错：不存在具有这些数据的不可约曲线。否则输出$g$。
:::

::: lean alg:acrv-genus
:::

*正确性。* 这就是@eq:acrv-delta-genus；这里对奇点全为节点的曲线证明了它，一般情况下则引用该结果。包`curves`中的函数`Genus`就是这个算法。

::: check chk:acrv-canonical
1. 对于$y^2 = x^7 - 1$，写出典范映射，并找出它不是浸入的点。
2. 次数为$4$的平面曲线有三个节点，没有其他奇点，并且它的多项式不可约。它的正规化的亏格是多少？
3. 求克莱因四次曲线的$\operatorname{div} \omega_2$。
:::
