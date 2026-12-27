---
title: 标准形式
---

流形上函数的二阶导数依赖于坐标卡。在临界点处，它们给出一个不依赖于坐标卡的二次型。如果这个二次型非退化，就能在坐标变换意义下描述该点附近的函数。

## 在临界点处的海森矩阵

设$f \colon M \to \mathbb{R}$光滑，$\dim M = n$，且设$p$为临界点，因此$df_p = 0$。对于$v, w \in T_pM$，选取在$p$附近的光滑向量场$V$和$W$，满足$V_p = v$和$W_p = w$，并定义
$$ \operatorname{Hess}_p f(v, w) = V(Wf)(p) . $$ {#eq:mrse-hessian}
我们有$V(Wf)(p) - W(Vf)(p) = df_p([V, W]_p) = 0$，所以其值在$v$和$w$之间是对称的。其值为$v(Wf)$，因此它仅依赖于$V$通过$v$。由对称性可知，它仅依赖于$W$通过$w$。所以$\operatorname{Hess}_p f$是定义在$T_pM$上的对称双线性形式，且未使用坐标系。在坐标下$x_1, \dots, x_n$，其矩阵为海森矩阵$\bigl( \partial_i \partial_j f(p) \bigr)$。对于曲线$\gamma$在$M$中，满足$\gamma(0) = p$和$\gamma'(0) = v$，我们有
$$ (f \circ \gamma)''(0) = \operatorname{Hess}_p f(v, v) , $$ {#eq:mrse-second-derivative}
因为含$\gamma''(0)$的项乘以了$df_p = 0$。

::: pitfall pit:mrse-hessian (远离临界点的二阶导数)
在$df_p \neq 0$的点处，如果缺少坐标图，矩阵$(\partial_i\partial_j f)$就没有意义。函数$x$在$\mathbb{R}$上于$0$处的二阶导数为$0$。在坐标$y$中，当$x = y + y^2$时，它是$2$。所以不要问非临界点的索引。
:::

::: definition def:mrse-index (非退化的临界点、索引、Morse函数) {lean="none: Mathlib has the Hessian of maps between vector spaces as a second derivative, and no Hessian of a function on a manifold"}
设$f \colon M \to \mathbb{R}$为光滑的。

- 如果$\operatorname{Hess}_p f$是非退化形式，则临界点$p$称为**非退化临界点**。
- **临界点$p$的索引**，是$T_pM$中使$\operatorname{Hess}_p f$负定的子空间的最大维数。我们记为$\lambda$。
- $f$是一个**莫尔斯函数**，当它的所有临界点都是非退化的。如果流形有边界，我们还要求没有任何临界点位于边界上。
:::

由惯性定律（@thm:form-sylvester）可知，索引是矩阵$(\partial_i\partial_j f(p))$在任意坐标图中的负特征值个数。在维度$0$中，每个点都是索引为$0$的非退化临界点。非退化的局部极小值索引为$0$，局部极大值索引为$n$。本章不允许边界上有临界点。那里的坐标图只是半个坐标图，下面的正规形无法描述这个函数。

::: example ex:mrse-torus (环的四个位置)
倾斜@eq:mrse-torus的环。设其轴线与竖直方向成角度$\alpha \in [0, \pi/2]$，则高度为
$$ h_\alpha(u, v) = r \sin u \cos\alpha + (R + r\cos u)\cos v \sin\alpha . $$

*平放*，$\alpha = 0$。此时$h_0 = r \sin u$。满足$u = \pi/2$或$u = 3\pi/2$的点都是临界点，形成两个完整的圆。海森矩阵在这些圆上为$0$，所以$h_0$不是莫尔斯函数。

*倾斜*，$\alpha > 0$。由$\partial_v h_\alpha = 0$得$\cos v = \pm 1$，因为$R + r \cos u > 0$。于是$h_\alpha = \pm R\sin\alpha + r\sin(u \pm \alpha)$，再由$\partial_u h_\alpha = 0$得$\sin(u \pm \alpha) = \pm 1$，符号可正可负。所以共有四个临界点。在这些点上$\partial_u\partial_v h_\alpha = 0$，且$\partial_v^2 h_\alpha$的符号与$-\cos v$相同。我们即可从表中读出结果。

| 数值 | $R\sin\alpha + r$ | $R\sin\alpha - r$ | $-R\sin\alpha + r$ | $-R\sin\alpha - r$ |
| --- | --- | --- | --- | --- |
| 索引 | $2$ | $1$ | $1$ | $0$ |

当$\sin\alpha < r/R$时，第二个点比第三个点低。当$\sin\alpha = r/R$时，两点高度都是$0$：一个水平面在两点处与环相切。当$\sin\alpha > r/R$时，尤其是竖立的环且$\alpha = \pi/2$时，第三个点较低。所以莫尔斯函数可以有两个临界点在同一高度上，@fig:mrse-tilt则展示了轻微倾斜会使它怎样变化。
:::

## 莫尔斯引理

由带积分余项的泰勒公式，在$\mathbf{0}$处有临界点的函数可以写成一个二次型，其系数依赖于该点。

::: lemma lem:mrse-hadamard (二阶阿达马引理) {lean="none: Mathlib has Taylor's formula with an integral remainder and no form with a symmetric matrix of smooth coefficients"}
设$U \subseteq \mathbb{R}^n$是开凸集，且$\mathbf{0} \in U$，设$f \colon U \to \mathbb{R}$光滑，且$f(\mathbf{0}) = 0$、$df_{\mathbf{0}} = 0$。那么$U$上存在光滑函数$h_{ij} = h_{ji}$，使得
$$ f(\mathbf{x}) = \sum_{i, j} h_{ij}(\mathbf{x}) \, x_i x_j , \qquad h_{ij}(\mathbf{0}) = \tfrac12 \partial_i\partial_j f(\mathbf{0}) . $$
:::

::: proof
固定$\mathbf{x}$，对$t \in [0, 1]$令$g(t) = f(t\mathbf{x})$。则$g(0) = g'(0) = 0$。分部积分得$g(1) = \int_0^1 g'(t) \, dt = \int_0^1 (1 - t) g''(t) \, dt$。这里$g''(t) = \sum_{i,j} \partial_i\partial_j f(t\mathbf{x}) \, x_i x_j$。所以函数$h_{ij}(\mathbf{x}) = \int_0^1 (1 - t) \, \partial_i\partial_j f(t\mathbf{x}) \, dt$具有所求性质。它们是光滑的，因为可以在积分号下求导。
:::

::: theorem thm:mrse-morse-lemma (莫尔斯引理) {lean="none: Mathlib has no Morse functions"}
设$p$是$n$维流形$M$上的光滑函数$f$的索引为$\lambda$的非退化临界点。那么在$p$处存在$M$的坐标图$(x_1, \dots, x_n)$，原点处$p$，在其中
$$ f = f(p) - x_1^2 - \dots - x_\lambda^2 + x_{\lambda+1}^2 + \dots + x_n^2 . $$ {#eq:mrse-normal-form}
:::

::: proof
当$n = 0$时，无需证明。取一个坐标图，使其在$\mathbf{0}$处为$p$，像为$\mathbf{0}$附近的球，再减去常数$f(p)$。由@lem:mrse-hadamard得$f(\mathbf{x}) = \mathbf{x}^T H(\mathbf{x}) \mathbf{x}$，其中$H(\mathbf{x})$是光滑对称矩阵，且$H_0 = H(\mathbf{0})$可逆。我们寻找矩阵$Q(\mathbf{x})$，满足$Q^T H_0 Q = H$，也就是寻找一个平方根。

设 $B(\mathbf{x}) = H_0^{-1} H(\mathbf{x})$。当 $\mathbf{x}$ 较小时，它接近单位矩阵 $I$。由于 $H$ 和 $H_0$ 是对称矩阵，
$$ B^T H_0 = H H_0^{-1} H_0 = H = H_0 B . $$
由归纳法，对所有 $k$ 都有 $(B^T)^k H_0 = H_0 B^k$。所以对每个多项式 $q$，以及在 $B$ 处收敛的每个幂级数，都有 $q(B)^T H_0 = H_0 q(B)$。设 $Q = \sum_k \binom{1/2}{k} (B - I)^k$ 是 $B^{1/2}$ 的二项式级数。当 $\lVert B - I \rVert < 1$ 时，它与其各阶导数都收敛，所以 $Q(\mathbf{x})$ 在 $\mathbf{0}$ 附近光滑。它满足 $Q^2 = B$ 和 $Q(\mathbf{0}) = I$。因此
$$ Q^T H_0 Q = H_0 Q^2 = H_0 B = H . $$
令 $\mathbf{y} = Q(\mathbf{x})\mathbf{x}$。该映射在 $\mathbf{0}$ 处的导数是 $Q(\mathbf{0}) = I$，所以 $\mathbf{y}$ 给出了 $p$ 附近的坐标。在这些坐标中，$f = \mathbf{x}^T Q^T H_0 Q \mathbf{x} = \mathbf{y}^T H_0 \mathbf{y}$ 是一个固定的二次型。对 $\mathbf{y}$ 作线性变换，可把它变成带符号 $\pm 1$ 的平方和；负号的个数 $\lambda$ 由 @thm:form-sylvester 给出。
:::

这就是**莫尔斯引理**。我们称这样的坐标图为 $p$ 处的*莫尔斯坐标图*。@fig:mrse-lemma 展示了一个有公式的例子。

::: figure fig:mrse-lemma {fig=g9-mrse-lemma width=0.95}
$f(x, y) = x^2 + x^3 - y^2$ 在鞍点附近的等值线。(a) 在坐标 $x$ 和 $y$ 下。(b) 在坐标 $X = x\sqrt{1 + x}$ 和 $Y = y$ 下，其中 $f = X^2 - Y^2$。(b) 中的网格也画在 (a) 中。
:::

::: example ex:mrse-coordinates (一个带公式的坐标图)
对于$f(x, y) = x^2 + x^3 - y^2$，矩阵@lem:mrse-hadamard可以$H = \operatorname{diag}(1 + x, -1)$。证明给出$X = x\sqrt{1 + x}$和$Y = y$。函数$X$的导数是$(1 + \frac32 x)/\sqrt{1 + x}$，因此$X$仅是$x > -\frac23$的一个坐标。在$x = -\frac23$处位于函数$f$的另一个临界点。在那里，$f$的海森矩阵是$\operatorname{diag}(-2, -2)$，索引为$2$。不存在包含它的坐标图$f = X^2 - Y^2$。
:::

::: corollary cor:mrse-isolated (非退化的临界点是孤立的) {lean="none: Mathlib has no Morse functions"}
一个非退化的临界点具有一个不含其他临界点的邻域。在紧致流形上，一个莫尔斯函数仅有有限多个临界点。
:::

::: proof
在莫尔斯图中$df = 2(-x_1, \dots, -x_\lambda, x_{\lambda+1}, \dots, x_n)$仅在原点处消失。所有临界点的集合是闭集，因此在紧致流形上它是紧致的。一个所有点都是孤立的紧致集合必然是有限的。
:::

::: example ex:mrse-degenerate (退化临界点)
函数 $x^3$ 在 $\mathbb{R}$ 上有退化临界点 $0$。当 $\varepsilon > 0$ 时，函数 $x^3 + \varepsilon x$ 没有临界点，而 $x^3 - \varepsilon x$ 有两个临界点：一个极大值点和一个极小值点。所以退化点在微小的改变下没有固定的标准形。

猴鞍面 $f(x, y) = x^3 - 3xy^2$ 在原点处的海森矩阵为 $0$。从原点出发有三条山谷：两条对应腿，一条对应尾巴。它是 $z^3$ 的实部。用线性函数推动它，即 $cz$ 的实部，其中 $c \neq 0$。函数 $\operatorname{Re}(z^3 + cz)$ 的临界点是 $3z^2 + c$ 的两个不同的零点。这些点处的海森矩阵行列式为 $-|6z|^2 < 0$，所以它们都是指标为 $1$ 的鞍点。沿任意方向推动，猴鞍面都会分裂成两个普通的鞍点。
:::

::: check chk:mrse-lemma
1. 求 $f(x, y) = x^3 - 3x + y^2$ 的临界点及其指标。这些点对 $-f$ 的指标是多少？
2. 设$f$在通过临界点$p$的曲线上为常数。$p$可以是非退化的吗？如果$f$在曲线上的每一点都是临界的呢？
3. 在证明 @thm:mrse-morse-lemma 时，为什么只找一个满足 $Q^2 = B$ 的光滑 $Q$ 还不够？
:::
