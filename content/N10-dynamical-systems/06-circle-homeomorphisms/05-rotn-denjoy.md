---
title: Denjoy 定理
---

Denjoy 的例子是$C^1$微分同胚，其游荡区间沿轨道的收缩速度是导数跟得上的。如果导数变化太小，区间就无法足够快地收缩。本节证明 Denjoy 定理：旋转数为无理数的$C^2$圆微分同胚与旋转共轭。

## 最接近的返回

证明比较轨道回到最接近起点时对应的映射。对实数$t$，令$\| t \|$为它到最近整数的距离，于是$\| n\rho \|$是圆上从$0$到$R_\rho^n(0)$的距离。

设$\rho$为无理数。数$q \ge 1$称为$\rho$的*最近返回时间*，若对$1 \le j < q$有$\| q\rho \| < \| j\rho \|$。数$1$就是一个，并且有无穷多个，因为$\| j\rho \|$永不为$0$，但可以取到任意小的值，这由@thm:orb-irrational-rotation保证。@sec:rotn-link-t1根据$\rho$的连分数找出它们全部；对于黄金比例，它们是斐波那契数$1, 2, 3, 5, 8, \ldots$。

::: lemma lem:rotn-disjoint-arcs (直到最近返回的弧)
设$f$是旋转数为无理数$\rho$的圆同胚，$q$是$\rho$的一个最近返回时间，且$x \in \mathbb{S}$。设$J_0$是以$-q\rho$和$0$为端点的两条开弧中较短的一条，长度为$\| q\rho \|$。设$J$是以$f^{-q}(x)$和$x$为端点、与$J_0$同向的开弧。于是，若$J_0$正向从$-q\rho$到$0$，则$J$正向从$f^{-q}(x)$到$x$；否则从$x$到$f^{-q}(x)$。那么，弧$J, f(J), \ldots, f^{q-1}(J)$两两不交。
:::

::: proof
先设$f = R_\rho$且$x = 0$。则$J = J_0$是长度为$\| q\rho \|$、端点为$0$和$-q\rho$的弧，而$R_\rho^i(J)$是同一条弧平移$i\rho$得到的。两条同长为$\| q\rho \|$且相交的弧，其对应端点相距小于$\| q\rho \|$。对$0 \le i < k < q$，$R_\rho^i(J)$与$R_\rho^k(J)$的端点相差$(k - i)\rho$（模$1$），并且由于$0 < k - i < q$有$\| (k - i)\rho \| > \| q\rho \|$。所以这些弧两两不交。

对一般的$f$，弧$f^i(J)$的端点都在$x$的轨道上，分别位于第$i - q$和第$i$处。@prop:rotn-order表明，点$f^n(x)$、$-q \le n < q$在圆上的循环顺序与点$n\rho$相同。端点都在同一轨道上的两条弧是否相交，只取决于四个端点的循环顺序和弧的方向。所以，由于弧$R_\rho^i(J_0)$不交，弧$f^i(J)$也不交。
:::

## 定理

我们用$\log f'$绕圆的总变差来度量导数的变化，如 N3 的@def:bv-variation中所做：
$$ V = \sup \sum_{i = 1}^{k} | \log f'(t_i) - \log f'(t_{i-1}) | , $$
对所有点$t_0 < t_1 < \cdots < t_k = t_0 + 1$取上确界。若$f$为$C^2$，则由@prop:bv-lipschitz知$\log f'$为$C^1$，且$V = \int_0^1 |f''/f'| \, dt$有限。

::: theorem thm:rotn-denjoy (Denjoy 定理)
设$f$是旋转数为无理数$\rho$的$C^1$圆微分同胚，并且假设$\log f'$具有有界变差$V < \infty$。特别地，$f$可以是任意的$C^2$圆微分同胚。则$f$没有游荡区间，且$f$与旋转$R_\rho$共轭。
:::

::: proof
证明依赖于$f^q$的失真界。设$x$和$y$是两点，使得对$0 \le i < q$，$f^i(x)$与$f^i(y)$之间的弧两两不交。由链式法则，
$$ | \log (f^q)'(x) - \log (f^q)'(y) | \le \sum_{i=0}^{q-1} | \log f'(f^i(x)) - \log f'(f^i(y)) | \le V , $$ {#eq:rotn-distortion}
因为$q$项是$\log f'$在不相交弧上的差，而它们的和至多为总变差。

设$q$为最近返回时间，$x \in \mathbb{S}$，并令$y = f^{-q}(x)$。由@lem:rotn-disjoint-arcs，对$0 \le i < q$，$f^i(y)$与$f^i(x)$之间的弧$f^i(J)$两两不交。因此@eq:rotn-distortion成立；又因为$(f^{-q})'(x) = 1/(f^q)'(y)$，
$$ (f^q)'(x) \, (f^{-q})'(x) = \frac{(f^q)'(x)}{(f^q)'(y)} \ge e^{-V} . $$ {#eq:rotn-denjoy-product}

现在设$I$是游荡区间，用$|I|$表示弧长。弧$f^n(I)$（$n \in \mathbb{Z}$）两两不交，所以$\sum_n |f^n(I)| \le 1$，且当$|n| \to \infty$时$|f^n(I)| \to 0$。对每个$q$，弧$I, f(I), \ldots, f^{q-1}(I)$两两不交，所以对$I$中任意两点@eq:rotn-distortion成立；同理，对$f^{-q}$和弧$f^{-1}(I), \ldots, f^{-q}(I)$也成立。由中值定理，在$I$中存在$\xi$和$\eta$，使得$|f^q(I)| = (f^q)'(\xi) |I|$和$|f^{-q}(I)| = (f^{-q})'(\eta) |I|$。固定$x \in I$。那么，两次使用失真界并结合@eq:rotn-denjoy-product，
$$ |f^q(I)| \, |f^{-q}(I)| \ge e^{-2V} (f^q)'(x) (f^{-q})'(x) |I|^2 \ge e^{-3V} |I|^2 $$
对每个最近返回时间$q$都成立。这样的时间有无穷多个，且沿它们左边趋于$0$。这是矛盾，所以$f$没有游荡区间。

由@def:rotn-wandering-interval之后的讨论，@thm:rotn-poincare的集合$\Omega$便是整个圆，每条轨道都稠密，并且由该定理的第2部分，$f$与$R_\rho$共轭。
:::

Denjoy 定理的共轭$h$是一个同胚，但不一定光滑。Arnold 证明了：当$f$是接近旋转的解析映射，且$\rho$满足 Diophantine 条件（使其远离分母较小的有理数）时，$h$是解析的。Herman 证明了一个全局版本：对于几乎所有的$\rho$，存在一个光滑的$f$，它与$R_\rho$光滑共轭[@arnold1961; @herman1979]。对于其他无理数$\rho$，共轭可能不光滑，甚至可能不绝对连续。

Denjoy 定理的结论可以推广到像 Arnold 映射$f_{\omega, 1}$这样的映射上，这些映射在某一点处不是微分同胚。Yoccoz 通过更细致地研究临界点附近的畸变，证明了这些映射也没有游荡区间[@demelo1993]。因此，对于$0 \le K \le 1$，Arnold 族中每个具有无理旋转数的成员都与某个旋转共轭，并且每条轨道都是稠密的。

::: check chk:rotn-denjoy
1. 计算 Arnold 映射$F_{\omega, K}$在$K = \frac12$条件下，函数$\log F'$的变分$V$。
2. 为什么 Denjoy 定理不适用于 Denjoy 给出的@prop:rotn-denjoy-example的例子？
3. Arnold 映射$f_{\omega, 1}$是$C^2$微分同胚吗？
:::
