---
title: 投影梯度
---

许多问题要求在闭凸集$C$（如盒或单纯形）上求$f$的最小值。梯度下降的一步可能离开$C$，最简单的补救是回到$C$中最近的点。@sec:gdes-convex中的速率在这样改变后仍然成立。

## 方法

始终假设$C \subseteq \mathbb{R}^n$闭、凸且非空，$P_C$是到$C$上的投影（@def:cvxs-projection），由@eq:cvxs-obtuse刻画，依据@thm:cvxs-projection。

::: definition def:gdes-projected-gradient (投影梯度法)
设$f$可微且$t > 0$。**投影梯度法**从$x_0 \in C$出发，并令
$$ x_{k+1} = P_C \big( x_k - t \nabla f(x_k) \big) , \qquad k = 0, 1, 2, \dots $$ {#eq:gdes-projected}
:::

::: lean def:gdes-projected-gradient
:::

A. Goldstein于1964年提出该方法[@goldstein1964]，E. Levitin和B. Polyak于1966年研究了它[@levitin1966]。当$C = \mathbb{R}^n$时为梯度下降法。由@prop:kkt-fixed-point可知，其不动点正是满足条件@eq:kkt-variational的点，因此对凸$f$，这些点就是$f$在$C$上的最小点。

::: algorithm alg:gdes-projected (投影梯度法) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
输入：$f$及其梯度，投影$P_C$，起点$x_0$，步长$t > 0$，步数$n$。
1. 令$x = P_C(x_0)$
2. 对$k = 0, 1, \dots, n - 1$：
3. | 令$g = \nabla f(x)$和$y = x - t g$
4. | 令$x^{+} = P_C(y)$，并记录$f(x)$和$\lVert x - x^{+} \rVert / t$
5. | 令$x = x^{+}$
6. 返回$x$和记录
:::

函数`Projected`把投影作为Go函数传入，例如@alg:cvxs-project-box-ball或@alg:cvxs-project-simplex。步长为

```go file=examples/C4/gradient/gradient.go region=projected
for i := range x {
    y[i] = x[i] - t*g[i] // a step of gradient descent
}
xn := proj(y) // back to the nearest point of C
```

## 梯度映射

在$C$的边界上的极小点处，梯度不必为零，因此$\lVert \nabla f(x_k) \rVert$不能衡量进展。缩放后的步长可以。

::: definition def:gdes-gradient-mapping (梯度映射)
设$f$可微且$t > 0$。函数$f$在$C$上的**梯度映射**为
$$ G_t(x) = \frac{1}{t} \Big( x - P_C \big( x - t \nabla f(x) \big) \Big) , \qquad x \in C . $$ {#eq:gdes-gradient-mapping}
:::

::: lean def:gdes-gradient-mapping
:::

于是@eq:gdes-projected为$x_{k+1} = x_k - t \, G_t(x_k)$，且当$C = \mathbb{R}^n$时$G_t = \nabla f$。对凸$f$，$G_t(x) = 0$当且仅当$x$在$C$上最小化$f$，且由@prop:cvxs-nonexpansive$\lVert G_t(x) \rVert \le \lVert \nabla f(x) \rVert$成立（@exr:gdes-mapping-zero）。下一个不等式替换@eq:gdes-basic。

::: proposition prop:gdes-gradient-mapping (投影梯度法的一步) {lean="none: Mathlib has no results on the gradient mapping, and the proof needs a long chain of bounds"}
设$f$在$\mathbb{R}^n$上凸且L-光滑，$t = 1/L$，$x \in C$，$G = G_t(x)$，$x^{+} = x - t G$。则对所有$z \in C$
$$ f(x^{+}) \le f(z) + \langle G , x - z \rangle - \frac{t}{2} \lVert G \rVert^2 . $$ {#eq:gdes-key}
:::

::: proof
设$g = \nabla f(x)$。由下降引理@eq:cvxf-descent，取$x^{+} - x = -tG$和$L t^2 = t$，
$$ f(x^{+}) \le f(x) - t \langle g , G \rangle + \frac{t}{2} \lVert G \rVert^2 . $$
加上@eq:cvxf-first-order的凸性界$f(x) \le f(z) + \langle g , x - z \rangle$。由于$x - z - tG = x^{+} - z$，
$$ f(x^{+}) \le f(z) + \langle g , x^{+} - z \rangle + \frac{t}{2} \lVert G \rVert^2 . $$
现在$x^{+} = P_C(x - tg)$和$(x - tg) - x^{+} = t (G - g)$，所以由@eq:cvxs-obtuse得$\langle g , x^{+} - z \rangle \le \langle G , x^{+} - z \rangle$，对$z \in C$成立。将此代入最后一个界，并使用$\langle G , x^{+} - z \rangle = \langle G , x - z \rangle - t \lVert G \rVert^2$。
:::

::: theorem thm:gdes-projected-rate (投影梯度法的收敛速度) {lean="none: Mathlib has no convergence rates for the projected gradient method"}
设$f$在$\mathbb{R}^n$上凸且L-光滑，$x^*$在$C$上最小化$f$，且$f^* = f(x^*)$。从$x_0 \in C$出发，以$t = 1/L$运行投影梯度法。

1. $f(x_k)$的值不会增加，且对于$k \ge 1$
$$ f(x_k) - f^* \le \frac{L \lVert x_0 - x^* \rVert^2}{2k} . $$
2. 如果$f$也是$\mu$-强凸的，那么
$$ \lVert x_k - x^* \rVert^2 \le \Big( 1 - \frac{\mu}{L} \Big)^k \lVert x_0 - x^* \rVert^2 . $$
:::

::: proof
1. 在$x = x_j$处应用@eq:gdes-key，使$x^{+} = x_{j+1}$和$G = G_t(x_j)$。取$z = x_j$得$f(x_{j+1}) \le f(x_j) - \frac{t}{2} \lVert G \rVert^2$，因此值不增加。取$z = x^*$得
$$ f(x_{j+1}) - f^* \le \langle G , x_j - x^* \rangle - \frac{t}{2} \lVert G \rVert^2 = \frac{L}{2} \Big( \lVert x_j - x^* \rVert^2 - \lVert x_{j+1} - x^* \rVert^2 \Big) , $$
这里用了平方展开及$x_j - tG = x_{j+1}$。这就是@eq:gdes-basic。对$j = 0, \dots, k - 1$求和，如同@thm:gdes-convex-rate的证明：右端望远镜求和至多$\frac{L}{2} \lVert x_0 - x^* \rVert^2$，左端至少$k \big( f(x_k) - f^* \big)$。
2. 强凸性在@eq:gdes-key上加$-\frac{\mu}{2} \lVert x - z \rVert^2$，取$z = x^*$作同样计算得因子$1 - \mu/L$（@exr:gdes-projected-rate-proof）。
:::

约束每步消耗一次投影。`Projected`记录$\lVert G_t(x_k) \rVert$，用于@sec:gdes-practice的停止检验。

## 三角形上的例子

设$C$为三角形$x \ge 0$，$y \ge 0$，$x + y \le 1$，且
$$ f(x, y) = \frac12 \big( (x - 1)^2 + 4 (y - 0.8)^2 \big) . $$
这里 $L = 4$ 和 $t = \frac14$。在 $C$ 上的最小值是 $x^* = (0.36, 0.64)$，其中梯度 $(-0.64, -0.64)$ 垂直于边 $x + y = 1$。由 $x_0 = (0, 0)$ 可得步长为 $y_0 = (0.25, 0.8)$，投影将其移回 $x_1 = (0.225, 0.775)$ 上的边，迭代过程此后保持在此处。然后 $x_2 \approx (0.3094, 0.6906)$ 和 $x_3 \approx (0.3410, 0.6590)$，间隙 $f(x_k) - f^*$ 为 $1.524$，$0.0456$，$6.41 \cdot 10^{-3}$，$9.0 \cdot 10^{-4}$，对应于 $k = 0, \dots, 3$（`TestProjectedTriangle`）。沿边 $f$ 的曲率是 $\frac52$，因此到 $x^*$ 的距离每步缩小 $1 - \frac52 t = \frac38$，比第2部分中的因子 @fig:gdes-projected 更快。

::: figure fig:gdes-projected {fig=c4-gdes-projected width=0.95}
三角形$C$上取$t = \frac14$的投影梯度法。(a) $f$的等值线；等值线$f^*$在$x^*$处与$C$相切。虚线箭头是从$x_0$到$y_0$的一步，实线段是投影回$x_1$的过程。(b) 靠近边时，每一步离开边到$y_k$，投影以直角将其送回。
:::

取$f(x) = \frac12 \lVert Ax - b \rVert^2$和$C = \{ x \ge 0 \}$时，该方法只用$A$和$A^{\mathsf T}$的乘积来求解非负最小二乘问题，而Lawson和Hanson的方法（@alg:cvxs-nnls-cone）每一步都要求解一个最小二乘问题[@lawson1974]。

## 弗兰克-沃尔夫方法

当投影的代价很高时，在$C$上求解线性问题往往很便宜。M. Frank和P. Wolfe在1956年提出一种只用这类问题的方法[@frank1956]。对紧凸集$C$，**Frank-Wolfe方法**（又称条件梯度法）从$x_0 \in C$出发，并令
$$ s_k \in \operatorname*{arg\,min}_{s \in C} \, \langle \nabla f(x_k) , s \rangle , \qquad x_{k+1} = x_k + \gamma_k (s_k - x_k) , \qquad \gamma_k = \frac{2}{k + 2} . $$ {#eq:gdes-frank-wolfe}
点$x_{k+1}$留在$C$中。在标准单纯形上，$s_k$是梯度最小分量所对应的顶点$e_j$。

::: algorithm alg:gdes-frank-wolfe (标准单纯形上的Frank-Wolfe方法) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
输入：$f$及其梯度，标准单纯形（来自$\mathbb{R}^n$）内的起点$x_0$，以及步数$N$。
1. 令$x = x_0$
2. 对$k = 0, 1, \dots, N - 1$：
3. | 令$g = \nabla f(x)$，选择$j$使$g_j = \min_i g_i$
4. | 令$\gamma = 2/(k + 2)$，并记录间隙$\langle g , x \rangle - g_j$
5. | 令$x = (1 - \gamma) x + \gamma e_j$
6. 返回$x$和记录
:::

该包的函数`FrankWolfe`遵循以下算法：

```go file=examples/C4/gradient/gradient.go region=frank-wolfe
j := 0
for i := range g {
    if g[i] < g[j] {
        j = i // the vertex e_j minimizes <g, s> over the simplex
    }
}
gamma := 2 / float64(k+2)
gap := convex.Dot(g, x) - g[j] // <g, x − e_j>
for i := range x {
    x[i] *= 1 - gamma // x_{k+1} = (1 − γ) x_k + γ e_j
}
x[j] += gamma
```

这里$x^*$在$C$上最小化$f$，且$f^* = f(x^*)$。Frank-Wolfe间隙$\langle \nabla f(x_k) , x_k - s_k \rangle$不增加额外开销，由凸性和$s_k$的选取，它给出误差的界：
$$ f(x_k) - f^* \le \langle \nabla f(x_k) , x_k - x^* \rangle \le \langle \nabla f(x_k) , x_k - s_k \rangle . $$ {#eq:gdes-fw-gap}

::: proposition prop:gdes-frank-wolfe (Frank-Wolfe方法的收敛速率) {lean="none: Mathlib has no convergence rate for the Frank Wolfe method"}
设$C$为紧凸集，直径为$D = \max_{x, y \in C} \lVert x - y \rVert$，设$f$为凸集且是 L-光滑的，设$f^* = \min_C f$。弗兰克-沃尔夫方法@eq:gdes-frank-wolfe满足：对$k \ge 1$，
$$ f(x_k) - f^* \le \frac{2 L D^2}{k + 2} . $$
:::

::: proof
设 $h_k = f(x_k) - f^*$。由下降引理 @eq:cvxf-descent，结合 $x_{k+1} - x_k = \gamma_k (s_k - x_k)$ 和 $\lVert s_k - x_k \rVert \le D$，
$$ f(x_{k+1}) \le f(x_k) - \gamma_k \langle \nabla f(x_k) , x_k - s_k \rangle + \frac{L D^2}{2} \gamma_k^2 . $$
由@eq:gdes-fw-gap可知，内积至少为$h_k$，因此$h_{k+1} \le (1 - \gamma_k) h_k + \frac{L D^2}{2} \gamma_k^2$。当$k = 0$时，步长为$\gamma_0 = 1$，所以$h_1 \le \frac{L D^2}{2} \le \frac{2 L D^2}{3}$。若对某个$k \ge 1$有$h_k \le 2 L D^2/(k + 2)$，则取$\gamma_k = 2/(k + 2)$，
$$ h_{k+1} \le \frac{k}{k + 2} \cdot \frac{2 L D^2}{k + 2} + \frac{2 L D^2}{(k + 2)^2} = 2 L D^2 \, \frac{k + 1}{(k + 2)^2} \le \frac{2 L D^2}{k + 3} , $$
由于$(k + 1)(k + 3) = (k + 2)^2 - 1$。对$k$进行归纳可得该结论。
:::

收敛速度在强凸性下不会提升，但每一步计算都很便宜 [@beck2017]。`TestFrankWolfe`将三角形表示为$\mathbb{R}^3$的单纯形，并从顶点$(0, 0)$出发。第一步到达顶点$x_1 = (0, 1)$，然后迭代沿着边跳跃：$x_2 = (\frac23, \frac13)$，$x_3 = (\frac13, \frac23)$，$x_4 = (\frac35, \frac25)$。结合$L = 4$和$D^2 = 2$，误差界为$16/(k + 2)$。误差在$k = 3$处为$1.78 \cdot 10^{-3}$，但在$k = 4$处为$0.144$，因此不是单调的，且在$k = 100$处为$3.4 \cdot 10^{-4}$（@fig:gdes-frank-wolfe）。

::: figure fig:gdes-frank-wolfe {fig=c4-gdes-frank-wolfe width=0.95}
弗兰克-沃尔夫方法在@fig:gdes-projected问题上的应用。（a）迭代点沿着边依次跳向两个顶点，并逐渐逼近$x^*$。跳跃过程用画在边两侧的弧线表示，以避免重叠。（b）在对数坐标下：误差$f(x_k) - f^*$、其上方的弗兰克-沃尔夫间隙，以及上界$16/(k + 2)$。
:::

::: check chk:gdes-projected
设$C = \{ x \in \mathbb{R} : x \ge 0 \}$和$f(x) = \frac12 (x + 1)^2$，因此$L = 1$和$t = 1$。求$f$在$C$上的最小化点$x^*$，并计算$f'(x^*)$。计算梯度映射$G_1(x)$在$x = 0$处和在$x = 2$处的值，并与$f'(x)$比较。
:::
