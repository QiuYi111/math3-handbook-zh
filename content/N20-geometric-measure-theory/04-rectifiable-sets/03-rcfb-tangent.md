---
title: 近似切平面
---

@ex:rcfb-dense 中的点集是稠密的，所以不存在通常的切线：在这个集合中每个点的附近，各个方向上都有 $E$ 的点。但方向不对的点携带的长度很少。我们需要一种只看测度、忽略其余部分的切平面。

回忆映射 $\eta_{x,r}(y) = \frac{y - x}{r}$，它把 $x$ 的邻域放大 $\frac1r$ 倍。由 @prop:haus-scaling 可知，集合 $E$ 与函数 $\varphi \in C_c(\mathbb{R}^n)$ 满足
$$ \int_{\eta_{x,r}(E)} \varphi \, d\mathcal{H}^m = r^{-m} \int_E \varphi \Big( \frac{y - x}{r} \Big) d\mathcal{H}^m(y) . $$ {#eq:rcfb-blow-up}

::: definition def:rcfb-tangent-plane (近似切平面)
设 $E \subset \mathbb{R}^n$ 可测，设 $x \in \mathbb{R}^n$ 是满足 $\mathcal{H}^m(E \cap B(x, R)) < \infty$（对某个 $R > 0$）的点。$E$ 在 $x$ 处的**近似切平面**是满足下式的空间 $T \in \mathbf{G}(n, m)$：
$$ \lim_{r \to 0} \ r^{-m} \int_E \varphi \Big( \frac{y - x}{r} \Big) d\mathcal{H}^m(y) = \int_T \varphi \, d\mathcal{H}^m \qquad \text{for all } \varphi \in C_c(\mathbb{R}^n) , $$ {#eq:rcfb-tangent}
如果存在这样的 $T$。我们记作 $T = T_xE$。
:::

所以当 $r \to 0$ 时，测度 $\mathcal{H}^m \llcorner \eta_{x,r}(E)$ 弱*收敛到 $\mathcal{H}^m \llcorner T$（@def:hcov-weak-star）。有三点说明。

- 至多存在一个这样的$T$，因为$T$是极限测度的支撑。
- $E$ 换成与之相差零测集的集合时，平面不变。点 $x$ 不一定属于 $E$。
- 如果$T_xE$存在，则@prop:hcov-weak-limits给出$r^{-m} \mathcal{H}^m(E \cap \overline{B}(x, r)) \to \omega_m$。因此$E$在$x$处的密度为$1$。

::: example ex:rcfb-corner (一个角)
设 $E \subset \mathbb{R}^2$ 由从 $0$ 出发的两条方向不同、且方向相反的射线组成。则对所有 $r$ 有 $\eta_{0,r}(E) = E$，所以 @eq:rcfb-tangent 中的极限是 $E$ 上的积分。没有任何直线给出相同的积分。所以 $E$ 在 $0$ 处没有近似切线，尽管该处的密度为 $1$。第三点的逆命题在单点处不成立。

对于带角的曲线，即由两条 $C^1$ 类弧线组成、在 $x$ 处终止且切线方向不同的曲线，其极限是沿两条切向射线的积分。这由下个证明的第一步分别应用于每段弧得到。曲线上除端点外的每一点，切线都存在。
:::

::: theorem thm:rcfb-tangent (切平面几乎处处存在)
设 $E \subset \mathbb{R}^n$ 是 $m$-可求长的，且对每个紧集 $K$ 有 $\mathcal{H}^m(E \cap K) < \infty$。

1. 在 $\mathcal{H}^m$-几乎每个 $x \in E$ 处，近似切平面 $T_xE$ 存在，且 $\Theta^m(\mathcal{H}^m \llcorner E, x) = 1$。
2. 若$M$是属于$C^1$类的$m$维子流形，则对$\mathcal{H}^m$几乎每一个$x \in E \cap M$有$T_xE = T_xM$。
:::

::: proof
*第一步：一个曲面。* 设 $G$ 是开集 $U \subset T$ 上 $C^1$ 函数 $\varphi \colon U \to T^\perp$ 的图像，且满足 $|D\varphi| \le 1$。设 $g(u) = u + \varphi(u)$，$x = g(u_0)$。由 @cor:arco-change 及代换 $u = u_0 + rv$，对 $\psi \in C_c(\mathbb{R}^n)$
$$ r^{-m} \int_G \psi \Big( \frac{y - x}{r} \Big) d\mathcal{H}^m(y) = \int_{\frac{U - u_0}{r}} \psi \Big( \frac{g(u_0 + rv) - g(u_0)}{r} \Big) Jg(u_0 + rv) \, dv . $$
若 $\psi = 0$ 在 $B(0, R)$ 之外，则对 $|v| \ge R$ 被积函数为 $0$，因为 $|g(u) - g(u')| \ge |u - u'|$。在 $B(0, R)$ 上它一致收敛。所以当 $r \to 0$ 时，我们得到
$$ r^{-m} \int_G \psi \Big( \frac{y - x}{r} \Big) d\mathcal{H}^m(y) \to \int_T \psi \big( Dg(u_0) v \big) Jg(u_0) \, dv = \int_{T_xG} \psi \, d\mathcal{H}^m . $$ {#eq:rcfb-smooth-blow-up}

*第二步：从表面到集合。* 设$M$为一类$C^1$的子流形。它被可数多个来自第一步、测度有限的图$G$所覆盖，且这些图在$M$中是相对开集。由@cor:hcov-density-bounds可知，集合$E \setminus G$和$G \setminus E$在$E \cap G$的几乎每一个点处具有密度$0$。在这样的点$x$处，对于$\psi$，其支撑位于$B(0, R)$内，
$$ r^{-m} \Big| \int_E \psi \Big( \frac{y - x}{r} \Big) d\mathcal{H}^m - \int_G \psi \Big( \frac{y - x}{r} \Big) d\mathcal{H}^m \Big| \le \sup |\psi| \; r^{-m} \mathcal{H}^m \big( (E \mathbin{\triangle} G) \cap B(x, Rr) \big) \to 0 . $$
所以 $E$ 在 $x$ 处有近似切平面 $T_xG = T_xM$。这是第2部分。第1部分由此推出，因为 $E$ 的几乎每个点都落在 @thm:rcfb-c1 的可数多个 $M_i$ 中的某一个里。
:::

::: corollary cor:rcfb-locality (切平面是局部的)
设 $E$ 和 $E'$ 是两个在每个紧集上测度有限的 $m$-可求长集。则对 $\mathcal{H}^m$-几乎每个 $x \in E \cap E'$ 有 $T_xE = T_xE'$。
:::

::: proof
$E \cap E'$ 的几乎每个点都落在属于 $E$ 的某个子流形 $M_i$ 中。由定理的第2部分，在 $E \cap E' \cap M_i$ 的几乎每个点处，两个平面都等于 $T_xM_i$。
:::

@fig:rcfb-tangent 展示了定理在一点处的含义。集合的其他部分并没有从画面中消失，但它们占的长度趋于 $0$。

::: figure fig:rcfb-tangent {fig=n20-rcfb-tangent width=0.95}
一条曲线和许多小线段，在圆盘 $B(x, r)$ 中针对三个半径 $r$ 绘制。每个圆盘都被放大到同样大小。曲线趋近于它的切线，小线段所占的长度比例越来越小。
:::

定理要求在每个紧集上测度有限：平面 $\mathbb{R}^2$ 包含一个 $1$-可求长集，它在每个球内都有无限长度，因此 @eq:rcfb-tangent 在任何点处都没有意义（@exr:rcfb-infinite）。另外，近似切线比切线弱。在几乎每个 $x \in E$ 处，都可以有 $E$ 的点沿法向靠近 $x$（@exr:rcfb-normal-cone）。

::: check chk:rcfb-tangent
1. 设$E$是平面上一条直线，不包含其上的某一点$x$。$T_xE$是什么？
2. @eq:rcfb-tangent在线段端点处的极限是什么？
3. 为什么不能在 @eq:rcfb-tangent 中取 $\varphi = 1$？
:::
