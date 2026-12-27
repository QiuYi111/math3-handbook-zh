---
title: 在凸集上求最小值
---

在将约束写成函数之前，先将可行集$C$视为整体。在边界上的极小点处，梯度不必为零。真正成立的是：$f$在任何仍保持在$C$内的方向上都不会减小。本节将使这些方向变得明确。

## 切锥与法锥

::: definition def:kkt-tangent-cone (切锥)
设$C \subseteq \mathbb{R}^n$且$x \in C$。若存在点$x_k \in C$和数$t_k > 0$，满足$x_k \to x$、$t_k \to 0$和$(x_k - x)/t_k \to d$，则称向量$d$是$C$在$x$处的**切方向**。这些向量组成的集合$T_C(x)$称为$C$在$x$处的**切锥**。
:::

::: lean def:kkt-tangent-cone
:::

向量$0$总是切向量，取$x_k = x$即可。若$d$是切向量，则对$s > 0$，$s d$也是切向量：把$t_k$换成$t_k / s$。所以$T_C(x)$是锥。它也是闭集。设$d^{(l)} \in T_C(x)$趋于$d$。对每个$l$，选取$k_l$，满足$t_{k_l} < \frac1l$和$\lVert d^{(l)}_{k_l} - d^{(l)} \rVert < \frac1l$，其中$t_k$和$d_k$属于$d^{(l)}$。由这些步长和方向可知$d$是切向量。在$C$的内点处，它是整个$\mathbb{R}^n$。在光滑曲线上，它是切线；在光滑区域边界上，它是半空间。@fig:kkt-tangent-cone展示了开口区域的第一种和第三种情形，以及角点处的新情形。

::: figure fig:kkt-tangent-cone {fig=c4-kkt-tangent-cone width=0.75}
区域@eq:kkt-running在三个点处的切锥，每个切锥都着色画在该点处。在内部点$(-1, -\frac12)$处，切锥是整个平面。在圆上的点$(-1, -2)$处，切锥是切线以上的半平面；在角点$(2, 1)$处，切锥是圆的切线与直线$y = 1$之间的锥。
:::

对于凸集，切锥有简单的描述。设$C$为凸集，且$x \in C$。对$y \in C$，点$x_k = x + \frac1k (y - x)$都在$C$中，所以$y - x$是切向量，取$t_k = \frac1k$。由于$T_C(x)$是闭锥，它包含所有满足$y \in C$和$s \ge 0$的向量$s(y - x)$所成锥的闭包。反过来，每个商$(x_k - x)/t_k$都在该锥中，所以它的极限也在闭包中。因此
$$ T_C(x) = \overline{ \{ s (y - x) : y \in C , \ s \ge 0 \} } \qquad \text{for convex } C . $$ {#eq:kkt-tangent-convex}

::: definition def:kkt-normal-cone (法向锥)
设$C \subseteq \mathbb{R}^n$为凸集且$x \in C$成立。$C$在$x$处的**法锥**是
$$ N_C(x) = \{ g \in \mathbb{R}^n : \langle g, y - x \rangle \le 0 \text{ for all } y \in C \} . $$
:::

::: lean def:kkt-normal-cone
:::

这就是第2章中的集合@eq:cvxf-normal-cone，当时它是示性函数的次微分。向量$g$在$x$处是法向量，当且仅当$x$在$C$上最大化线性函数$\langle g, \cdot \rangle$。由@eq:kkt-tangent-convex，$g \in N_C(x)$当且仅当对所有$d \in T_C(x)$，$\langle g, d \rangle \le 0$。用第1章的话说，$N_C(x) = -T_C(x)^*$，即对偶锥（@def:cvxs-dual-cone）的负集。法锥是闭凸锥。在内点处它是$\{ 0 \}$；边界越尖，它越大，如@fig:kkt-normal-cone所示。

::: figure fig:kkt-normal-cone {fig=c4-kkt-normal-cone width=0.7}
五边形在各顶点处的法锥。在一条边的内部一点处，锥是沿该边外法线方向的射线。在顶点处，锥是两条相交边的法线之间的彩色楔形区域。这些楔形区域以及边的射线扫过的条带覆盖了五边形外部的平面，因为每个外部点$z$都位于其投影$x = P_C(z)$对应的$x + N_C(x)$中。
:::

::: proposition prop:kkt-normal-cone-examples (三个法锥) {lean="none: the three computations of normal cones are not in Mathlib and need long coordinate arguments"}
1. 对于盒子$C = \{ x : l \le x \le u \}$，其中$l_i < u_i$，向量$g$属于$N_C(x)$当且仅当：当$x_i = l_i$时$g_i \le 0$，当$x_i = u_i$时$g_i \ge 0$，当$l_i < x_i < u_i$时$g_i = 0$。
2. 对于球$C = \{ x : \lVert x \rVert \le r \}$，当$\lVert x \rVert = r$时，$N_C(x) = \{ s x : s \ge 0 \}$。
3. 对于标准单纯形$\Delta_n$，向量$g$属于$N_{\Delta_n}(x)$当且仅当存在数$s$，使得当$x_i > 0$时$g_i = s$，当$x_i = 0$时$g_i \le s$。
:::

::: proof
1. 和 $\langle g, y - x \rangle = \sum_i g_i (y_i - x_i)$ 分解为各项，且每个 $y_i$ 各自独立地取遍 $[l_i, u_i]$。因此，该和至多为 $0$ 对所有 $y \in C$ 成立，当且仅当每一项都如此。项 $g_i (y_i - x_i)$ 对所有 $y_i \in [l_i, u_i]$ 至多为 $0$，当且仅当满足所述符号条件。
2. 由 Cauchy-Schwarz 不等式$\langle g, y \rangle \le r \lVert g \rVert$在$C$上成立，仅当$y = r g / \lVert g \rVert$时成立，且满足$g \ne 0$。因此，一个$g \ne 0$在$x$处正交当且仅当$x = r g / \lVert g \rVert$，即$g = s x$且$s = \lVert g \rVert / r > 0$。
3. 在$\Delta_n$上的线性函数在顶点$e_i$处取最大值，因此$\max_{y \in \Delta_n} \langle g, y \rangle = \max_i g_i = s$。于是$g$在$x$处正交当且仅当$\sum_i g_i x_i = s$。由于$x \ge 0$和$\sum_i x_i = 1$，这成立当且仅当$g_i = s$对每个$i$满足$x_i > 0$。
:::

## 一阶条件

::: theorem thm:kkt-variational (集合上的一阶条件)
设$f \colon \mathbb{R}^n \to \mathbb{R}$可导且$x^* \in S \subseteq \mathbb{R}^n$。

1. 如果$x^*$是$f$在$S$上的局部极小值点，则$\langle \nabla f(x^*), d \rangle \ge 0$对所有$d \in T_S(x^*)$成立。
2. 若 $S = C$ 是凸集且 $x^*$ 是局部极小点，则
$$ \langle \nabla f(x^*), y - x^* \rangle \ge 0 \quad \text{for all } y \in C , \qquad \text{that is,} \qquad -\nabla f(x^*) \in N_C(x^*) . $$ {#eq:kkt-variational}
3. 若$C$和$f$是凸函数，且@eq:kkt-variational成立，则$x^*$是$f$在$C$上的全局最小值点。
:::

::: proof
第一部分是@exr:kkt-variational-proof：将$x_k = x^* + t_k d_k$用$d_k \to d$表示，并将$f(x_k) \ge f(x^*)$展开到一阶。第二部分随之得出，因为$y - x^* \in T_C(x^*)$对$y \in C$成立。第三部分中，@thm:cvxf-first-order给出$f(y) \ge f(x^*) + \langle \nabla f(x^*), y - x^* \rangle \ge f(x^*)$对$y \in C$成立。
:::

::: lean thm:kkt-variational
:::

在内点 $N_C(x^*) = \{ 0 \}$ 处，该定理就是费马法则。在边界上，$-\nabla f(x^*)$ 指向 $C$ 外侧，进入法锥：所有指向 $C$ 的方向都是上坡方向。结合 @prop:kkt-normal-cone-examples，该定理给出了三个集合上的条件。

- 盒中：$\partial f / \partial x_i (x^*)$是$\ge 0$，其中$x^*_i = l_i$，$\le 0$是$x^*_i = u_i$，$0$在中间。
- 球：$\nabla f(x^*) = 0$在内部，且$\nabla f(x^*) = -s x^*$与$s \ge 0$在球面上。
- 单纯形：偏导数$\partial f / \partial x_i (x^*)$等于一个数值$c$，其中$x^*_i > 0$，且在$c$处至少为$x^*_i = 0$。

最后是边际成本相等法则。当预算分配给若干用途时，若无法通过将少量金额从一个用途转移到另一个用途而降低总成本，则此分配为最优。

## 投影的不动点

条件@eq:kkt-variational具有第一章投影$P_C$的准则@eq:cvxs-obtuse的形式。这提供了一个程序可以运行的检验方法。

::: proposition prop:kkt-fixed-point (条件作为不动点)
设 $C$ 非空、闭且凸，设 $f$ 可微，$x^* \in C$ 且 $t > 0$。则 @eq:kkt-variational 成立当且仅当
$$ x^* = P_C \big( x^* - t \nabla f(x^*) \big) . $$ {#eq:kkt-fixed-point}
:::

::: proof
由@thm:cvxs-projection，$x^* = P_C(z)$ 当且仅当 $\langle z - x^*, y - x^* \rangle \le 0$ 对所有 $y \in C$ 成立。由 $z = x^* - t \nabla f(x^*)$，这可写成 $-t \langle \nabla f(x^*), y - x^* \rangle \le 0$；又因 $t > 0$，这等价于 @eq:kkt-variational。
:::

::: lean prop:kkt-fixed-point
:::

映射 $x \mapsto P_C(x - t \nabla f(x))$ 沿下坡方向走一步并回到 $C$。它的不动点就是满足一阶条件的点。第六章把这个映射迭代起来，就是投影梯度法。距离 $\lVert x - P_C(x - t \nabla f(x)) \rVert$ 衡量 $x$ 与这类点相距多远，并且恰好在这些点处为零。

::: check chk:kkt-convex-set
在盒状区域 $[0, 1]^3$上最小化 $f(x) = (x_1 - 2)^2 + (x_2 + 1)^2 + x_3^2$。通过裁剪猜测极小值点，并验证上述盒状条件。
:::
