---
title: 莫尔斯函数有很多
---

躺着的环是个例外。本节说明，一个微小的线性变换会使每个函数都成为莫尔斯函数。然后它使临界值互不相同，并讨论带边界的流形。

## 线性变换

::: theorem thm:mrse-existence (几乎每个线性变换都给出莫尔斯函数) {lean="none: Mathlib has no Morse functions"}
设 $M \subseteq \mathbb{R}^N$ 是子流形，无边界，可以紧致，也可以不紧致；设 $f \colon M \to \mathbb{R}$ 光滑。对 $\mathbf{a} \in \mathbb{R}^N$，令 $l_{\mathbf{a}}(\mathbf{x}) = \mathbf{a} \cdot \mathbf{x}$。使 $f + l_{\mathbf{a}}|_M$ 不是莫尔斯函数的全体 $\mathbf{a}$ 在 $\mathbb{R}^N$ 中测度为零。
:::

::: proof
设 $n = \dim M$。当 $n = 0$ 时，每个函数都是莫尔斯函数。设 $n \geq 1$ 且 $p \in M$。微分 $dx_1, \dots, dx_N$ 张成 $T_pM$ 的对偶空间，所以其中有 $n$ 个构成一组基。由反函数定理，这 $n$ 个是 $\mathbb{R}^N$ 的坐标，在 $p$ 的邻域 $U$ 上给出 $M$ 的一个坐标图。由于 $M$ 是第二可数的，可数个这样的集合 $U$ 覆盖 $M$。所以只需证明：使 $f + l_{\mathbf{a}}$ 在 $U$ 中有退化临界点的全体 $\mathbf{a}$ 构成的集合 $S$ 测度为零。

经排列，设 $x_1, \dots, x_n$ 是 $U$ 上的坐标，像为开集 $\Omega \subseteq \mathbb{R}^n$。在 $U$ 上，把 $f$ 和 $x_{n+1}, \dots, x_N$ 看作 $\mathbf{u} = (x_1, \dots, x_n) \in \Omega$ 的函数。写成 $\mathbf{a} = (\mathbf{b}, \mathbf{c})$，其中 $\mathbf{b} \in \mathbb{R}^n$ 且 $\mathbf{c} \in \mathbb{R}^{N-n}$。固定 $\mathbf{c}$，令 $g = f + c_1 x_{n+1} + \dots + c_{N-n} x_N$。那么
$$ f + l_{\mathbf{a}} = g(\mathbf{u}) + \mathbf{b} \cdot \mathbf{u} . $$
一个点$\mathbf{u}$是临界点当且仅当$\nabla g(\mathbf{u}) = -\mathbf{b}$。在该点处的海森矩阵是映射$\nabla g \colon \Omega \to \mathbb{R}^n$的导数。因此，存在退化的临界点当且仅当$-\mathbf{b}$是$\nabla g$的临界值。根据萨尔德定理（@thm:msrd-morse-sard），这些$\mathbf{b}$的集合测度为零。

所以，对固定的$\mathbf{c}$，$S$的每个切片测度为零。集合$S$是如下集合在到$\mathbb{R}^N$的投影下的像：这个集合由所有满足$f + l_{\mathbf{a}}$的梯度及其 Hessian 矩阵的行列式都为零的$(\mathbf{u}, \mathbf{a}) \in \Omega \times \mathbb{R}^N$组成。该集合在$\Omega \times \mathbb{R}^N$中是闭的，因此是可数个紧集的并。于是$S$也是可数个紧集的并，而@lem:msrd-slices表明$S$的测度为零。当$N = n$时，不存在$\mathbf{c}$，Sard 定理就足够了。
:::

对于$f = 0$，该定理说明：在几乎每个方向上，只要按该方向定义点的高低，高度函数就是莫尔斯函数。对于@ex:mrse-torus的环面，只有两个方向不成立，即沿其轴线的两个方向。

*$f + l_{\mathbf{a}}$距离$f$有多近？* 在$M$的紧子集上，当$\mathbf{a}$增加时，$l_{\mathbf{a}}$的所有直到给定阶的导数都趋于$0$。因此，在紧的$M$上，就第二章中的每一种距离$d_r$而言，都有接近$f$的莫尔斯函数。由@cor:trnv-generic可知，在紧的$M$上与某个莫尔斯函数在$C^2$-范数下接近的函数，本身也是莫尔斯函数。在非紧的$M$上，函数$l_{\mathbf{a}}$可能无界，我们只能在紧子集上作逼近。

::: figure fig:mrse-tilt {fig=g9-mrse-tilt width=0.95}
环面上高度的等值线，采用@eq:mrse-torus中的坐标$u$和$v$。(a) 平放的环有两个由临界点组成的圆。(b) 在取$\sin\alpha = 0.15$和$r/R = 0.4$后倾斜，出现四个临界点，其指标如图所示。
:::

::: corollary cor:mrse-proper (平方距离) {lean="none: Mathlib has no Morse functions"}
设$M \subseteq \mathbb{R}^N$是无边界的子流形，且是闭集。对几乎每个$\mathbf{p} \in \mathbb{R}^N$，$M$上的函数$L_{\mathbf{p}}(\mathbf{x}) = |\mathbf{x} - \mathbf{p}|^2$是取值于$[0, \infty)$的恰当莫尔斯函数。特别地，每个无边界的流形都有一个有下界的恰当莫尔斯函数。
:::

::: proof
我们有$L_{\mathbf{p}} = |\mathbf{x}|^2 + l_{\mathbf{a}}(\mathbf{x}) + |\mathbf{p}|^2$，其中$\mathbf{a} = -2\mathbf{p}$。由@thm:mrse-existence可知，对$f = |\mathbf{x}|^2$，它在几乎每个$\mathbf{p}$处都是莫尔斯函数。集合$L_{\mathbf{p}} \leq c$在$M$中是闭且有界的，因此在$\mathbb{R}^N$中是紧的。由@thm:msrd-whitney可知，每个无边界的流形都与这样的一个$M$微分同胚。
:::

## 不同的临界值

::: lemma lem:mrse-distinct (移动临界值) {lean="none: Mathlib has no Morse functions"}
设$f$是莫尔斯函数，具有有限个临界点$p_1, \dots, p_k$；设$U_i$是$p_i$的一个邻域，并且设$\varepsilon > 0$。存在莫尔斯函数$g$，满足$|f - g| < \varepsilon$，具有相同的临界点和相同的指标，且$g(p_1), \dots, g(p_k)$互不相同。此外，在$U_1 \cup \dots \cup U_k$之外$g = f$，并且在每个$p_i$附近$g - f$为常数。
:::

::: proof
我们改变一个临界点$p = p_i$处的值，其余临界点不变。在$p$处取一个坐标图，并在该图中取围绕$p$的球$B_1 \subset B_2$，其中$\overline{B_2}$是紧的、包含于$U_i$，且不含其他临界点。设$\beta$是取值于$[0, 1]$的光滑函数，它在$\overline{B_1}$的一个邻域上为$1$，在$B_2$的一个紧子集之外为$0$。在紧集$\overline{B_2} \setminus B_1$上，该坐标图中$df$的长度至少为某个$m > 0$，而$d\beta$的长度至多为某个$K$。取$c$，使得$|c| < \varepsilon/k$且$|c| K < m$。函数$f + c\beta$在$\overline{B_2} \setminus B_1$内没有临界点。在$B_1$中，它与$f$相差一个常数，因此在那里$p$是它的唯一临界点，且黑塞矩阵相同。它在$p$处的值为$f(p) + c$，我们可以选取$c$，使该值不同于其余有限个临界值。对$p_1, \dots, p_k$依次进行上述操作。
:::

## 有边界的流形

第七章将有边界的流形分割成若干部分。为此它需要一个在边界每一段上都为常数的函数。

::: corollary cor:mrse-cobordism (两个边界之间的莫尔斯函数) {lean="none: Mathlib has no Morse functions and no collar of a boundary"}
设$X$是带有$\partial X = V \sqcup V'$的紧流形，其中$V$和$V'$是$\partial X$中的开闭集，可能为空。存在莫尔斯函数$f \colon X \to [0, 1]$，满足$f^{-1}(0) = V$和$f^{-1}(1) = V'$，并且在$\partial X$的某个邻域内没有临界点。它有有限个临界点，且临界值互不相同。
:::

::: proof
*具有正确边界值的函数。* 设$\kappa \colon \partial X \times [0, 1) \to X$是一个领圈（@thm:tubn-collar）。集合$O = \kappa(V \times [0, 1))$、$O' = \kappa(V' \times [0, 1))$和$X \setminus \partial X$都是开集，并且覆盖$X$。设$(\psi, \psi', \psi_0)$是从属于它们的单位分解。利用领圈坐标$s$，令
$$ g = \psi \, s + \psi' \, (1 - s) + \tfrac12 \psi_0 . $$
$\psi_0$和$\psi'$的支集都不与紧集$V$相交，所以在$V$附近$\psi = 1$。同样，在$V'$附近$\psi' = 1$。因此存在$\delta \in (0, 1)$，满足在$\kappa(V \times [0, \delta])$上$g = s$，在$\kappa(V' \times [0, \delta])$上$g = 1 - s$。在$\partial X$之外，$g$的值是$(0, 1)$中若干数的平均，因此它位于$(0, 1)$内。

*非退化临界点。* 由@thm:msrd-whitney可知，可以把$X \setminus \partial X$看作某个$\mathbb{R}^N$的子流形。对于$0 < t \leq \delta$，令$K_t = X \setminus \kappa(\partial X \times [0, t))$，它是$X \setminus \partial X$的紧子集。设$\beta$是$X$上取值于$[0, 1]$的光滑函数，在$K_{\delta/2}$上为$1$，在$K_{\delta/4}$外为$0$。令$f = g + \beta l_{\mathbf{a}}$。

- 在$\kappa(\partial X \times [0, \delta/4))$上，我们有$f = g$，并且$dg \neq 0$。
- 在紧集$\kappa(\partial X \times [\delta/4, \delta/2])$上，在某个黎曼度量下，$dg$的长度有正的下界。当$\mathbf{a}$充分小时，$d(\beta l_{\mathbf{a}})$的长度更小。因此在同一点处$df \neq 0$。
- 在$K_{\delta/2}$上，有$f = g + l_{\mathbf{a}}$。由@thm:mrse-existence可知，对几乎每个$\mathbf{a}$，它的临界点都是非退化的。

在紧集$K_{\delta/4}$上，$g$的值与$0$和$1$之间都有正距离；当$\mathbf{a}$充分小时，$f$的值也有同样的性质。因此，在零测集之外取充分小的$\mathbf{a}$，就能得到除最后一条之外的所有性质。临界点是孤立的，并且位于紧集$K_{\delta/2}$中，因此其个数有限。现在，由@lem:mrse-distinct和适当小的$\varepsilon$，取位于$X \setminus \partial X$内的邻域$U_i$，即可将这些值区分开。
:::

对于$\partial X = \emptyset$，推论给出了一个闭流形上的莫尔斯函数，其临界值互不相同。若$X \neq \emptyset$且$V = \emptyset$，则$f$在内部有一个极小值，其临界点的索引为$0$。若$V$和$V'$均非空，则可能存在没有临界点的函数，例如在$V \times [0, 1]$上。下一节将证明这是唯一的例子。

::: check chk:mrse-existence
1. 设$M$为平面内的抛物线$y = x^2$。在哪些方向$(a, b)$下，$ax + by$是$M$上的莫尔斯函数？
2. 在球面$S^2 \subset \mathbb{R}^3$上，哪些线性函数不是 Morse 函数？与环面作比较。
3. 为什么@cor:mrse-cobordism的证明要用$\beta$，而不在$X$上处处使用$g + l_{\mathbf{a}}$？
:::
