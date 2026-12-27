---
title: 解何时破裂
---

考虑方程
$$ u_t + a(u) \, u_x = 0 , \qquad u(x, 0) = g(x) , $$ {#eq:pfo-conservation}
在直线上，设$a$和$g$在$\mathbb{R}$上属于$C^1$类。由@ex:pfo-implicit，值$g(\xi)$沿直线$x = \xi + a(g(\xi))t$传播。一个值的速度取决于这个值本身。

如果$a \circ g$增大，线条会分开。如果$a \circ g$在某处减小，那么较快速度的值会落后于较慢速度的值，并追上它。@fig:pfo-breaking展示了$a(u) = u$和$g(x) = \frac{1}{1 + x^2}$的线条。

::: figure fig:pfo-breaking {fig=n9-pfo-breaking width=0.8}
$u_t + uu_x = 0$在$g(x) = \frac{1}{1 + x^2}$下的特征线。它们在时间$T = 1.5396$之前两两不相交。此后，相邻的线在阴影区域内相交，该区域从点$(\sqrt3, T)$开始。
:::

邻线在何时相交？从$\xi$出发的线上，在$t$处的点是
$$ \Phi_t(\xi) = \xi + t F(\xi) , \qquad F = a \circ g . $$ {#eq:pfo-phi}
只要$\Phi_t'(\xi) = 1 + tF'(\xi) > 0$，映射$\Phi_t$就保持各点的顺序。第一次对某个$\xi$不成立的时间是$-1/F'(\xi)$，此时$F'(\xi)$最负。

::: theorem thm:pfo-breaking (断裂的时间) {lean="none: Mathlib has no method of characteristics for a quasilinear first-order equation and no time of breaking"}
设$a, g \in C^1(\mathbb{R})$，设$F = a \circ g$，并设$m = \inf_{\xi \in \mathbb{R}} F'(\xi)$，其中允许$m = -\infty$。若$m \ge 0$，设$T = \infty$；若$-\infty < m < 0$，设$T = -\frac1m$；若$m = -\infty$，设$T = 0$。

1. 若$T > 0$，则@eq:pfo-conservation在$\mathbb{R} \times [0, T)$上恰有一个$C^1$类解$u$。它对所有$\xi \in \mathbb{R}$和$0 \le t < T$满足$u(\Phi_t(\xi), t) = g(\xi)$。
2. 若$T < \infty$和$T' > T$，则@eq:pfo-conservation在$\mathbb{R} \times [0, T')$上无属于$C^1$类的解。
3. 若$0 < T < \infty$，则对$0 \le t < T$，第一部分的解满足
$$ \inf_{x \in \mathbb{R}} \frac{\partial}{\partial x} a\big( u(x, t) \big) = -\frac{1}{T - t} . $$ {#eq:pfo-slope}
:::

::: proof
步骤分为三步。

1. 证明在任意带状区域上的$C^1$解沿线条@eq:pfo-lines为常数。这给出了唯一性。
2. 对于$t < T$，证明$\Phi_t$是$\mathbb{R}$的一个双射，并定义$u$为$u(\Phi_t(\xi), t) = g(\xi)$。
3. 关于$\xi$对这个恒等式求导。它表明没有$C^1$解能越过$T$，并且给出了斜率。

步骤1：设$u$是$\mathbb{R} \times [0, T_1)$上的$C^1$解，其中$0 < T_1 \le \infty$。固定$\xi$，令$\ell(t) = \xi + tF(\xi)$为过$\xi$的直线，并令$w(t) = u(\ell(t), t)$。方程给出$u_t = -a(u)u_x$，所以
$$ w' = u_t + F(\xi) u_x = \big( F(\xi) - a(w) \big) \, u_x(\ell(t), t) . $$
这是一个常微分方程 $w' = q(t) \big( F(\xi) - a(w) \big)$，其右端是连续函数 $q(t) = u_x(\ell(t), t)$。其右端在 $w$ 上属于类 $C^1$。常数 $w = g(\xi)$ 满足该方程，因为 $F(\xi) = a(g(\xi))$，且它在 $t = 0$ 处具有相同的值 $g(\xi)$。由唯一性（@lem:exu-uniqueness）
$$ u(\Phi_t(\xi), t) = g(\xi) \qquad (\xi \in \mathbb{R} , \; 0 \le t < T_1) . $$ {#eq:pfo-carried}

步骤2. 设$T > 0$和$0 \le t < T$。若$m \ge 0$，则$\Phi_t' = 1 + tF' \ge 1$；若$m < 0$，则$\Phi_t' \ge 1 + tm = 1 - \frac tT > 0$。在两种情况下，$\Phi_t'$都有正的下界，因此$\Phi_t$在两个方向上都是严格递增且无界的。它是$\mathbb{R}$上的双射。结合@eq:pfo-carried，这证明了在$\mathbb{R} \times [0, T)$上至多有一个解。

对于存在性，考虑 $\Psi(\xi, t) = (\Phi_t(\xi), t)$。它在 $\mathbb{R}^2$上属于类 $C^1$，并将 $\mathbb{R} \times [0, T)$单射映射到自身。其导数在该处的行列式为 $1 + tF'(\xi) > 0$。由 @thm:inverse-function可知，$\Psi$在该条带内的每一点附近有 $C^1$逆映射，且这个局部逆将具有 $t \ge 0$的点映射为具有 $t \ge 0$的点。因此，在该条带上它与全局逆一致。我们记全局逆为 $(x, t) \mapsto (\xi(x, t), t)$；则 $\xi(x, t)$在 $\mathbb{R} \times [0, T)$上属于类 $C^1$。令 $u(x, t) = g(\xi(x, t))$。则 $u$在 $C^1$、$u(x, 0) = g(x)$和 $u(\Phi_t(\xi), t) = g(\xi)$上成立。在 $t$中对它求导，其中 $\xi$固定：
$$ u_t + F(\xi) u_x = 0 \quad \text{at } (\Phi_t(\xi), t) , \qquad F(\xi) = a(g(\xi)) = a(u) . $$
所以@eq:pfo-conservation在条带内的每一点都成立。这证明了第一部分。

步骤3：设$T < \infty$，并假设$u$是$\mathbb{R} \times [0, T')$上的$C^1$解，其中$T' > T$。由$T$的定义，存在$\xi$，使得$F'(\xi) < 0$且$t_1 = -1/F'(\xi) < T'$。关于$\xi$在$t = t_1$处对@eq:pfo-carried求导：
$$ u_x(\Phi_{t_1}(\xi), t_1) \, \big( 1 + t_1 F'(\xi) \big) = g'(\xi) . $$ {#eq:pfo-ux}
括号中的项为$0$，所以$g'(\xi) = 0$。但由此得到$F'(\xi) = a'(g(\xi)) g'(\xi) = 0$，矛盾。这证明了第2部分。

对于第3部分，将$a$应用于@eq:pfo-carried：$a(u(\Phi_t(\xi), t)) = F(\xi)$。关于$\xi$求导，得$0 \le t < T$：
$$ \frac{\partial}{\partial x} a(u) \Big|_{(\Phi_t(\xi), t)} = \frac{F'(\xi)}{1 + tF'(\xi)} . $$ {#eq:pfo-slope-formula}
函数$p \mapsto \frac{p}{1 + tp}$在$[m, \infty)$上连续且单调递增，因为$1 + tm > 0$及其导数为$(1 + tp)^{-2}$。所以$\xi$上的下确界是$\frac{m}{1 + tm} = \frac{-1/T}{1 - t/T} = -\frac{1}{T - t}$。
:::

对于$a(u) = u$，第3部分指出$u$的最负斜率为$-\frac{1}{T - t}$。对于$0 < T < \infty$，$u$的值始终介于$\inf g$与$\sup g$之间，但随着$t \to T$，斜率的下确界趋于$-\infty$。因此，该解不会像$y' = y^2$的解那样爆炸；它的图像变得越来越陡，没有上界。

::: definition def:pfo-catastrophe (梯度灾变)
设$u$是$\mathbb{R} \times [0, T)$上的$C^1$解，其中$T < \infty$。如果$u$有界，并且对每个$t_0 < T$，$u_x$在$\mathbb{R} \times [t_0, T)$上无界，则该解在时间$T$发生**梯度灾变**。
:::

::: lean def:pfo-catastrophe
:::

若$T$有限且为正，且$g$有界，则@thm:pfo-breaking的解在$T$发生梯度灾变。确实，$\frac{\partial}{\partial x} a(u) = a'(u)u_x$，而$a'$在$g$的有界范围内有界。由@eq:pfo-slope可知$u_x$无界。

::: example ex:pfo-breaking-bump (一个浪峰破裂)
设$a(u) = u$和$g(x) = \frac{1}{1 + x^2}$。这里$F' = g' = -\frac{2x}{(1 + x^2)^2}$和
$$ g''(x) = \frac{6x^2 - 2}{(1 + x^2)^3} , $$
所以$g'$在$\xi_0 = \frac{1}{\sqrt3}$处取得最小值。其值为$m = -\frac{2}{\sqrt3} \cdot \frac{9}{16} = -\frac{3\sqrt3}{8}$，且
$$ T = \frac{8}{3\sqrt3} = 1.5396 . $$
值$g(\xi_0) = \frac34$在位置$x = \xi_0 + \frac34 T = \frac{1}{\sqrt3} + \frac{2}{\sqrt3} = \sqrt3$处破裂。@fig:pfo-steepening显示了截至此时刻的五条波形。
:::

::: figure fig:pfo-steepening {fig=n9-pfo-steepening width=0.9}
@ex:pfo-breaking-bump在时刻$0$、$0.4$、$0.8$、$1.2$和$T = 1.5396$的解。波形的前沿变得越来越陡；在时刻$T$，它在$x = \sqrt3$处的切线变为竖直。高度保持为$1$。
:::

::: example ex:pfo-breaking-sine (正弦波破裂)
设$a(u) = u$和$g(x) = \sin x$。则$m = \min \cos \xi = -1$和$T = 1$。最小值在$\xi_0 = \pi$处取得，并在$2\pi k$处再次取得，其中$k$为整数。由于$g(\pi) = 0$，断裂点$x = \pi$不动。由@eq:pfo-slope-formula，$x = \pi$处的斜率为$\frac{-1}{1 - t}$，在$t = \frac12$处等于$-2$，在$t = 0.9$处等于$-10$。
:::

在时刻$T$本身会发生什么？如果下确界$m$在某个$\xi_0$处取得，那么由@eq:pfo-slope-formula，沿从$\xi_0$出发的直线，$a(u)$的斜率趋于$-\infty$。因此，$u$在点$\Phi_T(\xi_0)$处没有$C^1$延拓到$t = T$。两个例子都是这种情况。如果$m$取不到，那么斜率只在远处变大，解可能在闭带$\mathbb{R} \times [0, T]$上是$C^1$类。由第2部分，它仍然在那里终止。

::: pitfall pit:pfo-crossing (画出$T$之后的轮廓)
对于$t > T$，点$(\xi + tg(\xi), g(\xi))$在$(x, u)$平面中仍构成一条光滑曲线。它像破碎的波一样向外翻卷，在某些$x$处有三个高度。这条曲线不是某个函数的图像，因此不是解。第10章用跳跃代替翻卷的部分，并求出它的速度。
:::

::: check chk:pfo-breaking
1. 对$u_t + uu_x = 0$，分别取$g(x) = \arctan x$和$g(x) = -\arctan x$，求$T$。
2. 兰兰和本在$x = 0$附近取$a(u) = u^2$和$g(x) = \frac{1}{1 + x}$。值向哪个方向移动？该处的波形是否变陡？
3. 设 $a(u) = u$ 和 $g(x) = -x^3$。证明对任意 $T' > 0$，在 $\mathbb{R} \times [0, T')$ 上不存在 $C^1$ 解。
:::
