---
title: 局部参数与幂级数
---

## 光滑点附近的坐标

在光滑点处，簇的坐标个数应与它的维数相同。在圆$x^2 + y^2 = 1$上，在$(0, 1)$附近只用函数$x$就够了，因为可由$x$解出$y$。若$\operatorname{char} k \ne 2$，$x$中没有多项式能给出$y$，但幂级数可以。

::: definition def:tspc-parameters (局部参数)
设$p$是$X$和$r = \dim_p X$的光滑点。函数$u_1, \dots, u_r \in \mathfrak{m}_p$在点$p$处是**局部参数**，如果它们的类构成$\mathfrak{m}_p/\mathfrak{m}_p^2$的一个基。
:::

::: lean def:tspc-parameters
:::

这是环$\mathcal{O}_{X,p}$的正则参数系（A7，@def:rlr-regular-parameters）。由@thm:tspc-cotangent，这等价于说微分$d_pu_1, \dots, d_pu_r$是$(T_pX)^*$的一组基。因此当$X \subseteq \mathbb{A}^n$时，我们总能从函数$x_i - p_i$中选取$r$个。由中山引理，局部参数生成理想$\mathfrak{m}_p$。

在圆上，设$\operatorname{char} k \ne 2$。在$p = (0, 1)$处切线为$2v_2 = 0$，所以$x$是局部参数，而$y - 1$不是。事实上$(y - 1)(y + 1) = -x^2$，且$y + 1$是$\mathcal{O}_{X,p}$中的单位，所以$y - 1 \in \mathfrak{m}_p^2$。

现在设$f \in \mathcal{O}_{X,p}$。差$f - f(p)$属于$\mathfrak{m}_p$，因此它可以写成$\sum_i c_iu_i$再加上$\mathfrak{m}_p^2$中的一个元素，其中$c_i \in k$。那个元素是$u_i$的二次型，系数为常数，精确到$\mathfrak{m}_p^3$中的一个元素。我们照这样继续下去。

::: proposition prop:tspc-power-series (在光滑点处的泰勒级数) {lean="none: Mathlib has no local ring of a variety at a smooth point, so the Taylor series in local parameters has no statement there"}
设$u_1, \dots, u_r$是$X$的光滑点$p$处的局部参数。对每个$f \in \mathcal{O}_{X,p}$，恰有一个形式幂级数$T(f) \in k[[U_1, \dots, U_r]]$满足
$$ f - T_m(f)(u_1, \dots, u_r) \in \mathfrak{m}_p^{m + 1} \qquad \text{for all } m \ge 0 , $$ {#eq:tspc-taylor}
其中$T_m(f)$是$T(f)$中次数不超过$m$的各项之和。映射$f \mapsto T(f)$是$k$-代数的单射同态。
:::

::: proof
*存在性。* $u_i$的$m$的所有乘积生成理想$\mathfrak{m}_p^m$。这种乘积中的系数$a \in \mathcal{O}_{X,p}$可以替换为$a(p)$，因为$a - a(p) \in \mathfrak{m}_p$。所以$\mathfrak{m}_p^m$的每个元素都是$u_i$中次数为$m$的齐次式，系数在$k$中，再加上一个$\mathfrak{m}_p^{m + 1}$中的元素。我们从$f(p)$开始，对每个次数添加一个齐次式。

*唯一性。* 假设两个级数都满足条件，且它们的差从$m$次齐次式$G \ne 0$开始。则$G(u_1, \dots, u_r) \in \mathfrak{m}_p^{m + 1}$。这在正则局部环中不可能：次数为$m$的单项式在$u_i$中构成$\mathfrak{m}_p^m/\mathfrak{m}_p^{m + 1}$的一组基（A7，@thm:rlr-graded）。

*同态。* 级数 $T(f) + T(g)$ 与 $f + g$ 对应，且 $T(f)T(g)$ 与 $fg$ 对应。由唯一性可知它们是 $T(f + g)$ 和 $T(fg)$。若 $T(f) = 0$，则对每个 $m$ 都有 $f \in \mathfrak{m}_p^m$。因此由克鲁尔交集定理（A7，@thm:acmp-krull-intersection）得 $f = 0$。
:::

::: example ex:tspc-circle-series (圆作为级数)
对于参数为$u = x$和$\operatorname{char} k \ne 2$的 $(0, 1)$ 处的圆，级数 $T(y)$ 满足 $T(y)^2 = 1 - u^2$，且从 $1$ 开始。我们比较系数。在特征 $0$ 下，这给出（@fig:tspc-power-series）
$$ T(y) = 1 - \frac{u^2}{2} - \frac{u^4}{8} - \frac{u^6}{16} - \dots . $$
每一步仅除以$2$。因此，该公式在除$2$外的所有特征中成立。在特征$2$下，方程为$(x + y + 1)^2 = 0$，且“圆”是一条直线。
:::

::: figure fig:tspc-power-series {fig=g7-tspc-power-series width=0.62}
在 $(0, 1)$ 附近的圆 $x^2 + y^2 = 1$，以及参数为 $x$ 的 $y$ 的级数在 $\mathbb{R}$ 和 $\mathbb{C}$ 上的最初几项部分和。它们在 $\lvert x \rvert < 1$ 处收敛。同余式 @eq:tspc-taylor 不需要极限。
:::

由 A7、@exr:rlr-completion，环$k[[U_1, \dots, U_r]]$是$\mathcal{O}_{X,p}$的完备化。因此维数为$r$的簇的所有光滑点都有相同的完备局部环。

## 交叉相交

::: definition def:tspc-transversal (相交于横截线)
设 $X$ 和 $Y$ 是 $\mathbb{A}^n$ 或 $\mathbb{P}^n$ 的开子集的闭子集，且 $p \in X \cap Y$。若 $p$ 是 $X$ 和 $Y$ 的光滑点，且 $T_pX + T_pY$ 是整个切空间 $T_p\mathbb{A}^n$ 或 $T_p\mathbb{P}^n$，则称代数簇 $X$ 与 $Y$ 在 $p$ 处 *横截相交*。**代数簇的横截相交**是指在每个公共点处都横截相交的相交。
:::

::: lean def:tspc-transversal
:::

::: proposition prop:tspc-transversal (横截相交是光滑的) {lean="none: Mathlib has no dimension of a variety at a point that would bound the tangent space of an intersection from below"}
设 $X$ 与 $Y$ 在 $p$ 处横截相交，且 $r = \dim_p X$ 和 $s = \dim_p Y$。则 $p$ 是 $X \cap Y$、$\dim_p(X \cap Y) = r + s - n$ 和 $T_p(X \cap Y) = T_pX \cap T_pY$ 的光滑点。
:::

::: proof
问题是局部的，所以设 $p \in \mathbb{A}^n$。由于 $X \cap Y$ 包含于 $X$ 和 $Y$，我们有 $T_p(X \cap Y) \subseteq T_pX \cap T_pY$。线性代数的维数公式给出 $\dim(T_pX \cap T_pY) = r + s - n$。由 @prop:tspc-one-component 可知，$X$ 通过 $p$ 只有一个分支，且其维数为 $r$。对 $Y$ 和 $s$ 也是如此。我们将 $X$ 和 $Y$ 替换为这两个分支的闭包，这在 $p$ 附近不会改变它们。由 @thm:vdim-intersection 可知，$X \cap Y$ 通过 $p$ 的每个分支的维数至少为 $r + s - n$。结合 @eq:tspc-dim-bound，
$$ r + s - n \le \dim_p(X \cap Y) \le \dim T_p(X \cap Y) \le \dim(T_pX \cap T_pY) = r + s - n . $$
所以这些数都相等。
:::

该证明不需要理想 $I(X \cap Y)$ 的生成元。

该条件是充分而非必要的。抛物线 $y = x^2$ 与直线 $y = 0$ 相交于一点，该点是光滑代数簇，维数为 $0 = 1 + 1 - 2$。但两条切线重合，因此它们不相交于横截方式。在第七章中，这样的点计两次。

::: check chk:tspc-parameters
1. 圆 $x^2 + y^2 = 1$ 上哪些点 $p$ 使 $x - p_1$ 成为局部参数，若 $\operatorname{char} k \ne 2$？
2. 设 $u = x$ 取在三次曲线 $y = x + y^3$ 的原点处。求 $y$ 的级数，精确到次数 $5$。
3. $\mathbb{A}^3$ 中的两个光滑曲面在 $p$ 处横截相交。交集在 $p$ 处的维数是多少？它的切空间是什么？
:::
