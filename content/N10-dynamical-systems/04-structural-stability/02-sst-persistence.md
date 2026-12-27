---
title: 双曲不动点的持久性
---

$f$的不动点是$f(x) - x$的零点。若$Df(p) - I$在零点$p$处可逆，即$1$不是$Df(p)$的特征值，则函数的微小变化只会使零点略微移动，而不会使其消失。这就是隐函数定理。本节用压缩映射证明双曲不动点的情形，并说明该点仍保持双曲。

## 不动点连续移动

设$A$是一个$n \times n$矩阵，其特征值都不在单位圆上。对$|z| = 1$，矩阵$A - zI$可逆，且$z \mapsto \lVert (A - zI)^{-1} \rVert$在圆周上连续，所以
$$ m(A) = \min_{|z| = 1} \frac{1}{\lVert (A - zI)^{-1} \rVert} > 0 . $$ {#eq:sst-margin}
若$\lVert B - A \rVert < m(A)$且$|z| = 1$，则$B - zI = (A - zI)\big( I + (A - zI)^{-1}(B - A) \big)$，且第二个因子可逆（由Neumann级数判别），因为$\lVert (A - zI)^{-1}(B - A) \rVert < 1$。因此$B$也没有特征值在单位圆上。在线段$A + t(B - A)$上，当$0 \le t \le 1$时，没有特征值穿过圆周，并且特征值随$t$连续变化，因此$B$在圆内的特征值个数和$A$一样多。

::: theorem thm:sst-persistence (双曲不动点的持久性)
设$f$是从开集$U \subseteq \mathbb{R}^n$到$\mathbb{R}^n$的$C^1$映射，有一个双曲不动点$p$，令$A = Df(p)$和$L = (A - I)^{-1}$。存在$r > 0$和$\varepsilon > 0$，具有如下性质：设$B$是以$p$为球心、半径为$r$的闭球。每个$C^1$映射$g \colon U \to \mathbb{R}^n$，若在$B$上满足$d_1(f, g) \le \varepsilon$，则在$B$中恰有一个不动点$p_g$。它仍是双曲的，$Dg(p_g)$在单位圆内的特征值个数与$A$相同，并且
$$ \lVert p_g - p \rVert \le 2 \lVert L \rVert \, d_1(f, g) . $$ {#eq:sst-move}
:::

::: proof
矩阵$A - I$可逆，因为$1$不是$A$的特征值。设$\eta = \min\big( 1/(4\lVert L \rVert), \, m(A)/3 \big)$。选取$r$，使当$x \in B$时$B \subseteq U$且$\lVert Df(x) - A \rVert \le \eta$成立，这是可能的，因为$Df$连续。设$\varepsilon = \min\big( \eta, \, r/(2\lVert L \rVert) \big)$和$\delta = d_1(f, g) \le \varepsilon$。若$g$的一个不动点也是
$$ \Phi(x) = x - L\big( g(x) - x \big) , $$
因为$L$是可逆的。它的导数是$D\Phi(x) = I - L(Dg(x) - I) = L\big( (A - I) - (Dg(x) - I) \big) = L(A - Dg(x))$。对于$x \in B$，
$$ \lVert A - Dg(x) \rVert \le \lVert A - Df(x) \rVert + \lVert Df(x) - Dg(x) \rVert \le \eta + \delta \le \frac{1}{2\lVert L \rVert} , $$
所以$\lVert D\Phi(x) \rVert \le \frac12$。球是凸的，因此$\Phi$在$B$上的利普希茨常数为$\frac12$。因为$f(p) = p$，有$\Phi(p) - p = -L(g(p) - f(p))$，其范数至多为$\lVert L \rVert \delta$。因此对$x \in B$，
$$ \lVert \Phi(x) - p \rVert \le \lVert \Phi(x) - \Phi(p) \rVert + \lVert \Phi(p) - p \rVert \le \frac r2 + \lVert L \rVert \varepsilon \le r , $$
且$\Phi$将完备集$B$映到自身。由@thm:cmap-banach，它在$B$中恰有一个不动点$p_g$。用$x = p_g$作同样的估计，得$\lVert p_g - p \rVert \le \frac12 \lVert p_g - p \rVert + \lVert L \rVert \delta$，即@eq:sst-move。最后$\lVert Dg(p_g) - A \rVert \le \eta + \delta \le 2m(A)/3 < m(A)$，所以由定理前面的说明，$Dg(p_g)$是双曲的，单位圆内的特征值个数与$A$相同。
:::

特别地，汇点保持为汇点，鞍点保持为鞍点，且维数不变，不动点依赖于$g$连续变化。该证明也给出了一个算法：从$p$迭代$\Phi$，收敛速度为$\frac12$或更快。

对于一组映射，隐函数定理有更进一步的结论。设$f_\mu(x)$为$C^1$在$(\mu, x) \in \mathbb{R} \times U$中的表达式，且$p_0$是$f_{\mu_0}$的一个不动点，使得$1$不是$D_x f_{\mu_0}(p_0)$的特征值。对@thm:bder-implicit-function应用于$F(\mu, x) = f_\mu(x) - x$，其在$x$处的导数在$(\mu_0, p_0)$处可逆。在$\mu_0$附近，$f_\mu$的不动点靠近$p_0$形成一条$C^1$曲线$p(\mu)$，对$f_\mu(p(\mu)) = p(\mu)$求导得
$$ p'(\mu) = -\big( D_x f_\mu(p(\mu)) - I \big)^{-1} \, \partial_\mu f_\mu(p(\mu)) . $$ {#eq:sst-branch}
该公式在$D_x f_\mu - I$为奇点处失效。此时固定点可能相撞并消失，如下例所示。

::: example ex:sst-fold-family (一个有两个折点的族)
设$f_\mu(x) = x + 0.2(\mu + x - x^3)$定义在$\mathbb{R}$上。其不动点是方程$\mu = x^3 - x$和$f_\mu'(x) = 1 + 0.2(1 - 3x^2)$的解。满足$|x| < \sqrt{11/3}$的不动点，即满足$|\mu| < 5.1$的不动点，是双曲的，除非$x = \pm 1/\sqrt3$，此时为$\mu = \mp 2/(3\sqrt3) = \mp 0.385$。在$x = \pm\sqrt{11/3}$处导数为$-1$。当$|\mu| < 0.385$时，有三个不动点：外侧两个是吸引的，中间一个是排斥的。当$|\mu| > 0.385$时，只有一个。在每条分支上，@eq:sst-branch给出$p'(\mu) = 1/(3p^2 - 1)$，该表达式在折点（@exr:sst-persistence-family）处发散。
:::

@fig:sst-persistence在$(\mu, x)$平面中绘制不动点。在折点处，一个吸引不动点和一个排斥不动点相遇，而在$\mu$超过折点后，两者都消失。

::: figure fig:sst-persistence {fig=n10-sst-persistence width=0.65}
$f_\mu(x) = x + 0.2(\mu + x - x^3)$相对于$\mu$的不动点，即三次曲线$\mu = x^3 - x$：吸引的（实线）和排斥的（虚线）。程序按$\mu$沿各分支跟踪，依据@thm:sst-persistence所示的收缩性，并验证这些点位于三次曲线上。只要仍为双曲，它们就连续移动，并在两个折点$\mu = \pm 0.385$（空心点，配以竖直虚线）处碰撞，此时$f_\mu'(x) = 1$。
:::

该定理适用于素周期为$k$的双曲周期点$p$，它是$f^k$的双曲不动点（@def:hgr-hyperbolic-fixed-point）。若$g$在$p$的轨道附近与$f$相差$C^1$小，那么在$p$附近，$g^k$与$f^k$相差$C^1$小（@exr:sst-periodic-persistence）。所以$g$在$p$附近有一个双曲周期点，其周期整除$k$。当$g$足够接近时，其素周期为$k$，因为其轨道上的点位于$p$的轨道上$k$个不同点的附近。

## 区间上的微分同胚

在区间上，递增映射的动力学由其不动点决定。在两个相邻不动点之间，每条轨道都朝其中一个不动点的方向移动。

::: lemma lem:sst-fundamental-domain (内部无不动点)
设$f$是$[a, b]$上的递增同胚，$g$是$[c, d]$上的递增同胚，且对所有$a < x < b$有$f(x) > x$，对所有$c < y < d$有$g(y) > y$。那么存在从$[a, b]$到$[c, d]$的递增同胚$h$，使得$h \circ f = g \circ h$。若将$f(x) < x$和$g(y) < y$改为在区间内部成立，结论同样成立。
:::

::: proof
固定$(a, b)$中的$x_0$，令$k \in \mathbb{Z}$中的$x_k = f^k(x_0)$。该序列是递增的。当$k \to \infty$时，其极限是$f$在$(x_0, b]$中的不动点，所以它等于$b$；同样，当$k \to -\infty$时，$x_k \to a$。因此区间$I_k = [x_k, x_{k+1})$覆盖$(a, b)$且互不重叠。对$g$也做同样的处理：取点$y_k = g^k(y_0)$，其中$y_0$属于$(c, d)$；这些点分别趋于$d$和$c$。设$h_0$是$[x_0, x_1]$到$[y_0, y_1]$上的任意递增同胚，例如线性映射。定义
$$ h(x) = g^k\big( h_0( f^{-k}(x) ) \big) \quad \text{for } x \in I_k , \qquad h(a) = c , \quad h(b) = d . $$
在$I_k$上，$h$是到$[y_k, y_{k+1})$上的递增同胚，且各部分拼接吻合：当$x$在$I_k$中增大到$x_{k+1}$时，$h(x) \to g^k(h_0(x_1)) = y_{k+1} = h(x_{k+1})$。所以$h$是$[a, b]$到$[c, d]$上的递增双射，因而是同胚。当$x \in I_k$时，有$f(x) \in I_{k+1}$，且
$$ h(f(x)) = g^{k+1}\big( h_0( f^{-k-1}(f(x)) ) \big) = g\big( g^k( h_0( f^{-k}(x) ) ) \big) = g(h(x)) . $$
第二种情况就是第一种情况，只需把$f^{-1}$和$g^{-1}$分别换成相应的逆映射。
:::

证明表明共轭有很大的自由度：可以任意指定$h_0$在基本域$[x_0, f(x_0)]$上的取值。所以即使$f$和$g$是光滑的，$h$在$a$和$b$处也不必可微。

::: theorem thm:sst-interval (区间上的稳定微分同胚)
设$f$是$[0, 1]$上的递增$C^1$微分同胚，其所有不动点都是双曲的，即在每个不动点$p$处都有$f'(p) \ne 1$。那么$f$是结构稳定的。
:::

::: proof
端点$0$和$1$是不动点。双曲不动点是孤立的，因此由紧致性可知，这样的点只有有限个：$0 = p_0 < p_1 < \cdots < p_m = 1$。在每个$(p_{i-1}, p_i)$上，函数$f(x) - x$没有零点，所以其符号为常数$s_i$。由于$f'(p_i) \ne 1$，函数$f(x) - x$在每个内部点$p_i$处变号，所以这些符号交替出现。

选取$r > 0$，它小于$p_i$中相邻点间距的一半，且在每个$J_i = [p_i - r, p_i + r] \cap [0, 1]$上满足$|f'(x) - 1| \ge c_1 > 0$。在$J_i$的并集之外，由紧致性有$|f(x) - x| \ge c_2 > 0$。设$g$是$[0, 1]$上的递增微分同胚，且满足$d_1(f, g) < \varepsilon = \min(c_1, c_2, c_1 r)$。任何满足$d_1(f, g) < \min_{[0, 1]} f'$的$C^1$映射$g$都有$g' > 0$，所以在$f$附近，“$g$递增”这一条件自动成立。于是$g(x) - x$在$J_i$之外没有零点，其符号与$f(x) - x$相同。在$J_i$上，其导数$g' - 1$与$f' - 1$同号且不为零，所以$g(x) - x$严格单调，在该区间上至多有一个零点。在$J_i$位于$(0, 1)$内部的端点处，$|f(x) - x| \ge c_1 r \ge \varepsilon > |g(x) - f(x)|$，所以$g(x) - x$在那里与$f(x) - x$同号，而该符号在跨过$J_i$时改变。因此$g$在每个$J_i$中恰有一个不动点$q_i$，且$q_0 = 0$、$q_m = 1$；并且$g(x) - x$在$(q_{i-1}, q_i)$上的符号为$s_i$。

由@lem:sst-fundamental-domain应用于$f$在$[p_{i-1}, p_i]$上及$g$在$[q_{i-1}, q_i]$上，存在一个从$[p_{i-1}, p_i]$到$[q_{i-1}, q_i]$的递增同胚$h_i$，具有性质$h_i \circ f = g \circ h_i$。映射$h_i$在公共端点处一致，因为每个映射都将$p_i$送至$q_i$。它们共同构成一个从$[0, 1]$到$h \circ f = g \circ h$的同胚$h$。
:::

这个条件不能省略。在满足$f'(p) = 1$的不动点附近，对$f$作微小改变，就可能产生不动点，或使其消失（@exr:sst-cubic，@exr:sst-linear-line）。

::: check chk:sst-persistence
1. 对于$f(x) = 2x$和$g(x) = 2x + \delta \cos x$，通过@eq:sst-move估算$g$在$0$附近的不动点，并与从$0$出发的$\Phi$的一次迭代结果进行比较。
2. 在@ex:sst-fold-family中，$f_{0.2}$有多少个不动点？哪些是吸引的？
3. 为什么@thm:sst-interval的证明需要$\varepsilon \le c_1 r$而不仅仅需要$\varepsilon \le c_1$？
:::
