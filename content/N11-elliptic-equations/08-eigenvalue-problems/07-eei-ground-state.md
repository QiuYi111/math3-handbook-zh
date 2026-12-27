---
title: 一个非线性特征值问题
---

## 在另一个球面上的极小值

第一特征函数在满足$\lVert v \rVert_{L^2} = 1$的函数中使$\lVert \nabla v \rVert^2$最小。如果我们改为固定$L^p$的范数，会得到什么？方程变成非线性的，它描述聚焦光的介质中的驻波。我们寻找下列方程的正解：
$$ -\Delta u = |u|^{p-2} u \ \text{ in } U , \qquad u = 0 \ \text{ on } \partial U . $$ {#eq:eei-power}

对于$n \ge 3$，令$2^* = \frac{2n}{n-2}$，这是@def:esm-sobolev-exponent在$p = 2$处的 Sobolev 指数。对于$n \le 2$，记$2^* = \infty$。$w \in H_0^1(U)$的*能量*是
$$ J(w) = \frac12 \int_U |\nabla w|^2 \, dx - \frac1p \int_U |w|^p \, dx . $$ {#eq:eei-energy}

::: theorem thm:eei-ground-state (能量最小的正解)
设$U$有界且连通，边界属于类$C^\infty$，且$2 < p < 2^*$。

1. 数$m = \min \{ \lVert \nabla v \rVert^2 : v \in H_0^1(U), \, \lVert v \rVert_{L^p} = 1 \}$为正，且能被某个$v \ge 0$取得。
2. 函数$u = m^{1/(p-2)} v$是@eq:eei-power的解。它对所有$\gamma \in (0, 1)$属于$C^{2,\gamma}(\bar U)$，在$U$上为正，且$u \in C^\infty(U)$。
3. $H_0^1(U)$中@eq:eei-power的每个弱解$w \ne 0$都满足$J(w) \ge J(u) = \big( \frac12 - \frac1p \big) m^{p/(p-2)}$。
:::

在所有不是$0$的解中，能量最小的解称为**基态解**。

::: proof
*第一部分。* 设$v_j$是一列，满足$\lVert v_j \rVert_{L^p} = 1$且$\lVert \nabla v_j \rVert^2 \to m$，即下确界。该序列在$H_0^1(U)$中有界。取一个子列，它在$H_0^1(U)$中弱收敛到某个$v$，并由@thm:esm-rellich-kondrachov在$L^p(U)$中强收敛，因为$p < 2^*$。于是$\lVert v \rVert_{L^p} = 1$且$\lVert \nabla v \rVert^2 \le m$。因此$v$取得最小值，且$m > 0$，因为$v \ne 0$。由@lem:esb-truncation，函数$|v|$有相同的范数。所以令$v \ge 0$。

*方程。* 设$\psi \in H_0^1(U)$。函数$s \mapsto \lVert \nabla (v + s\psi) \rVert^2 \, \lVert v + s\psi \rVert_{L^p}^{-2}$在$s = 0$处取得最小值。由控制收敛定理，$\int |v + s\psi|^p$在$0$处的导数为$p \int v^{p-1} \psi$。所以
$$ \int_U \nabla v \cdot \nabla \psi \, dx = m \int_U v^{p-1} \psi \, dx . $$
令$u = \alpha v$，其中$\alpha = m^{1/(p-2)}$。则$\alpha m = \alpha^{p-1}$，且$u$是$-\Delta u = u^{p-1}$的弱解。

*解是有界的。* 设$n \ge 3$。已知当$q = 2^*$时$u \in L^q(U)$。假设$u \in L^q(U)$且$q \ge 2^*$。则$u^{p-1} \in L^r(U)$，其中$r = \frac{q}{p-1} > 1$。由@thm:ecz-solvability的第 2 部分得$u \in W^{2,r}(U)$。若$r > \frac n2$，则由@thm:esm-embedding知$u$有界。若$r < \frac n2$，则$u \in L^{q'}(U)$，其中$\frac{1}{q'} = \frac1r - \frac2n$。对于$x = \frac1q$，这一步是
$$ x \mapsto (p - 1) x - \frac2n , \qquad \text{with the fixed point } x_* = \frac{2}{n (p - 2)} . $$ {#eq:eei-ladder}
每一步中，到$x_*$的距离都乘以因子$p - 1 > 1$。第一个值$\frac{1}{2^*} = \frac{n-2}{2n}$小于$x_*$，正是因为$p < 2^*$。所以数值不断下降，经过有限步后$r > \frac n2$。如果出现$r = \frac n2$，则在这一步之前把$q$调小一点。对于$n \le 2$，开始时对所有$q < \infty$都有$u \in L^q(U)$，一步就够了。

*解是光滑的。* 现在$u^{p-1}$有界，所以对所有$r < \infty$都有$u \in W^{2,r}(U)$，且$u \in C^1(\bar U)$。函数$s \mapsto s^{p-1}$对$s \ge 0$属于类$C^1$，所以对所有$\gamma < 1$都有$u^{p-1} \in C^{0,\gamma}(\bar U)$。由@thm:esc-solvability，存在右端为该项的$C^{2,\gamma}(\bar U)$中的解。它也是弱解，且唯一。因此$u \in C^{2,\gamma}(\bar U)$。我们有$-\Delta u \ge 0$、$u \ge 0$和$u \ne 0$。由@cor:emx-positive得在$U$中$u > 0$。在球$B$中，$\bar B \subset U$，$u$的值落在区间$[\delta, M]$内，其中$\delta > 0$。在那里，$s^{p-1}$与$C^\infty(\mathbb{R})$中的一个函数一致，且由@prop:esc-semilinear得$u \in C^\infty(B)$。

*第三部分.* 设$w \ne 0$为弱解。测试函数$w$代入得$\lVert \nabla w \rVert^2 = \lVert w \rVert_{L^p}^p$，因此$J(w) = \big( \frac12 - \frac1p \big) \lVert w \rVert_{L^p}^p$。由$m$的定义可知$m \lVert w \rVert_{L^p}^2 \le \lVert w \rVert_{L^p}^p$，故$\lVert w \rVert_{L^p}^{p-2} \ge m$。对于$w = u$，有等式成立。
:::

::: example ex:eei-ladder (需要多少步)
设$n = 3$。于是$2^* = 6$，且第一个$q$是$6$。对于$p = 4$得到$r = \frac63 = 2 > \frac32$，而$u$走一步后有界。对于$p = 5.5$得到$r = \frac{6}{4.5} = \frac43$和$\frac{1}{q'} = \frac34 - \frac23 = \frac1{12}$。于是$q$从$6$变为$12$，下一个$r = \frac{12}{4.5} = 2.67$足够大。对于$p = 6$，点$\frac16$是不动点，阶梯不再前进。
:::

::: example ex:eei-cubic (区间上的方程)
设$-u'' = u^3$在$(0, 1)$上成立，且$u(0) = u(1) = 0$，$u > 0$。乘以$u'$：$\frac12 u'^2 + \frac14 u^4 = \frac14 M^4$，其中$M$是最大值，在$x = \frac12$处取到。所以
$$ \frac12 = \int_0^M \frac{\sqrt2 \; du}{\sqrt{M^4 - u^4}} = \frac{\sqrt2}{M} \int_0^1 \frac{ds}{\sqrt{1 - s^4}} , \qquad M = 2 \sqrt2 \cdot 1.311029 = 3.7081 . $$
这样的$M$只有一个，所以正解只有一个。对线性方程，解的倍数仍是解。这里方程决定了大小。
:::

## 临界指数

$p \ge 2^*$时会发生什么？紧嵌入丢失了，证明的第一部分也随之失效。这可能是方法的弱点。其实不是。

::: theorem thm:eei-pohozaev (Pohozaev恒等式)
设$U$有界，其边界属于$C^\infty$类，且设$p > 2$。

1. 设$u$是@eq:eei-power在$\bar U$上的$C^2$类解。则
$$ \Big( \frac np - \frac{n-2}{2} \Big) \int_U |u|^p \, dx = \frac12 \int_{\partial U} (\partial_\nu u)^2 \; x \cdot \nu \, dS . $$ {#eq:eei-pohozaev}
2. 设$n \ge 3$，且设$U$关于$0$是连通且星形的。对于$p > 2^*$，在$\bar U$上不存在类$C^2$的解$u \ne 0$。对于$p = 2^*$，不存在正解。
:::

::: proof
*第一部分.* 对于$F = (x \cdot \nabla u) \nabla u - \frac12 |\nabla u|^2 x + \frac1p |u|^p x$我们进行计算
$$ \operatorname{div} F = \nabla (x \cdot \nabla u) \cdot \nabla u + (x \cdot \nabla u) \Delta u - \frac n2 |\nabla u|^2 - \frac12 x \cdot \nabla |\nabla u|^2 + \frac np |u|^p + |u|^{p-2} u \, x \cdot \nabla u . $$
第一项是$|\nabla u|^2 + \frac12 x \cdot \nabla |\nabla u|^2$。（所有出现的导数都连续，因为$u$属于$C^2$类。）由方程，第二项和最后一项相消。所以
$$ \operatorname{div} F = - \frac{n-2}{2} |\nabla u|^2 + \frac np |u|^p . $$
在$\partial U$上，有$u = 0$和$\nabla u = (\partial_\nu u) \nu$，所以$F \cdot \nu = \frac12 (\partial_\nu u)^2 \, x \cdot \nu$。积分，并利用$\int |\nabla u|^2 = \int |u|^p$，它由检验函数$u$得到。

*第二部分.* 若$x \in \partial U$，则从$0$到$x$的线段落在$\bar U$内。所以方向$-x$不严格指向$U$的外部，即$x \cdot \nu \ge 0$。式@eq:eei-pohozaev右边$\ge 0$。当$p > 2^*$时，左边的因子为负，所以$\int |u|^p = 0$。当$p = 2^*$时，左边为$0$。若$u > 0$，则由@cor:emx-positive得$\partial_\nu u < 0$在$\partial U$上成立，于是$x \cdot \nu = 0$在整个$\partial U$上成立。但$\int_{\partial U} x \cdot \nu \, dS = n |U| > 0$。
:::

等式@eq:eei-pohozaev就是**Pohozaev恒等式**。其证明与哈达玛公式相同：把区域按$V(x) = x$移动，比较前后的变化。式$J$中的两个积分按不同幂次缩放。若再把$u$乘以保持第一个积分不变因子，则第二个积分仅在$p = 2^*$时保持不变。此时解可以缩成一点而能量不变，极小化序列正是如此。在单位球中，@fig:eei-pohozaev显示了$p$在$2^*$附近的情形。

::: figure fig:eei-pohozaev {fig=n11-eei-pohozaev width=0.8}
$-\Delta u = u^{p-1}$在$\mathbb{R}^3$的单位球中正径向解的最大值$u(0)$与$p$的关系曲线。在$p = 4$处为$6.897$，在$p = 5.5$处为$7.22$。它在$p = 4.75$附近取最小值$5.98$，当$p \to 6 = 2^*$和$p \to 2$时无界增长。
:::

星形是关于形状的条件，我们确实需要它。在环域$1 < |x| < 2$中，对每个$p > 2$，在*径向*函数中存在极小值，因为环域中的径向函数是单变量函数。在球上，该恒等式说得更多（@exr:eei-pohozaev-ball）。

::: check chk:eei-ground-state
1. @thm:eei-ground-state的证明在哪里用到了$p > 2$？
2. 设$u$在$U$中解@eq:eei-power。$u(x / R)$的哪个倍数在$RU$中解此方程？
3. 在@eq:eei-pohozaev中，设$n = 1$，$U = (-\frac12, \frac12)$，$p = 4$。用@ex:eei-cubic检验该恒等式。
4. 用检验函数$\varphi_1$证明：当$\mu \ge \lambda_1$时，$-\Delta u = \mu u + u^{p-1}$没有正解。
:::
