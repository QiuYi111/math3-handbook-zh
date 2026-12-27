---
title: 练习
---

::: exercise exr:vff-saddle {level=1}
设 $X = x \, \partial/\partial x - y \, \partial/\partial y$在 $\mathbb{R}^2$上。求经过每个点 $(x_0, y_0)$的积分曲线，以及流 $\theta_t$。验证群运算，并证明每条曲线位于双曲线 $xy = c$上或在坐标轴上。有多少条积分曲线位于两条坐标轴上？$X$是否完备？
:::

::: exercise exr:vff-circle-sine {level=1}
在$S^1$上，以角度$\theta$，设$X = \sin\theta \, \partial_\theta$，其中$\partial_\theta$是@ex:vff-circle的旋转场。

1. 把$X$写成沿$S^1$的$\mathbb{R}^2$上的向量场，并求其零点。
2. 证明经过角度$\theta_0 \in (0, \pi)$的积分曲线满足$\tan(\theta/2) = e^t \tan(\theta_0/2)$。
3. 当$t \to \infty$时和当$t \to -\infty$时，这条曲线分别趋于何处？$X$完备吗？
:::

::: exercise exr:vff-plane-brackets {level=1}
用@eq:vff-bracket-coordinates计算$\mathbb{R}^2$上的这些括号。

1. $[x \, \partial/\partial y - y \, \partial/\partial x, \ x \, \partial/\partial x + y \, \partial/\partial y]$。这个答案对旋转和缩放说明了什么？
2. $[\partial/\partial x, \ x^2 \, \partial/\partial y]$和$[x \, \partial/\partial x, \ x^2 \, \partial/\partial y]$。
:::

::: exercise exr:vff-linear-pushforward {level=1}
设$A$和$B$为实$n \times n$矩阵，其中$A$可逆，并设$X(\mathbf{x}) = B\mathbf{x}$为$\mathbb{R}^n$上的场。证明$A_*X$是场$\mathbf{x} \mapsto ABA^{-1}\mathbf{x}$。对于$A = \operatorname{diag}(2, 1)$和旋转场$X = -y \, \partial/\partial x + x \, \partial/\partial y$，求$A_*X$以及$A_*X$的曲线。
:::

::: exercise exr:vff-stereographic-coordinate {level=2}
设$\varphi_N$和$\varphi_S$为$S^2$的立体投影坐标图，具有$\varphi_S \circ \varphi_N^{-1}(\mathbf{u}) = \mathbf{u}/\lVert \mathbf{u} \rVert^2$。用$\mathbf{u} = (u^1, u^2)$表示$\varphi_N$的坐标，用$\mathbf{w} = (w^1, w^2)$表示$\varphi_S$的坐标。

1. 证明在两个坐标图重叠的部分上
$$ \frac{\partial}{\partial u^1} = \big( (w^2)^2 - (w^1)^2 \big) \frac{\partial}{\partial w^1} - 2 w^1 w^2 \, \frac{\partial}{\partial w^2} . $$
2. 可得$\partial/\partial u^1$在$S^2$上延拓为一个光滑向量场，且恰好有一个零点。零点位于何处？
:::

::: exercise exr:vff-bracket-derivation {level=2}
设$X$和$Y$是定义在$M$上的光滑场，且设$f, g \in C^\infty(M)$。证明$[X, Y](fg) = f \, [X, Y]g + g \, [X, Y]f$。然后通过在$\mathbb{R}$上的一个例子说明算子$f \mapsto X(Yf)$单独并不满足此乘积法则。
:::

::: exercise exr:vff-s3-frame {level=2}
在$S^3 \subseteq \mathbb{R}^4$上，设
$$ X_1 = (-x_2, x_1, -x_4, x_3) , \quad X_2 = (-x_3, x_4, x_1, -x_2) , \quad X_3 = (-x_4, -x_3, x_2, x_1) . $$

1. 证明$X_1$、$X_2$和$X_3$是在$S^3$上的光滑场，并且在每个点$p$上，它们构成$T_pS^3$的一个正交归一基。
2. 对于矩阵$A$和$B$，证明线性场$A\mathbf{x}$和$B\mathbf{x}$具有括号$[A\mathbf{x}, B\mathbf{x}] = (BA - AB)\mathbf{x}$。
3. 计算$[X_1, X_2]$、$[X_2, X_3]$和$[X_3, X_1]$。
:::

::: exercise exr:vff-linear-growth {level=2}
设$X$是定义在$\mathbb{R}^n$上的光滑场，满足$\lVert X(\mathbf{x}) \rVert \le C(1 + \lVert \mathbf{x} \rVert)$，其中$C$为常数。证明$X$是完备的。使用@prop:vff-escape，并将$1 + \lVert \gamma(t) \rVert$有界地限制在$(1 + \lVert \gamma(0) \rVert) e^{Ct}$对于$t \ge 0$。
:::

::: exercise exr:vff-reparametrize {level=2}
设$X$是定义在$\mathbb{R}^n$上的光滑向量场，设$f$是满足$f > 0$的光滑函数。

1. 设$\gamma \colon J \to \mathbb{R}^n$为$fX$的积分曲线，且满足$0 \in J$。定义$\tau(s) = \int_0^s f(\gamma(r)) \, dr$。证明$\tau$是$J$到区间$J'$的微分同胚，并且$\beta = \gamma \circ \tau^{-1}$是$X$的积分曲线。
2. 证明$X / \sqrt{1 + \lVert X \rVert^2}$是完备的。

因此，$\mathbb{R}^n$上的每个场都与某个完备场有相同的曲线，只是速度不同。
:::

::: exercise exr:vff-cube {level=2}
设$F \colon \mathbb{R} \to \mathbb{R}$，$F(x) = x^3$。证明$d/dx$不与$\mathbb{R}$上的任何光滑场$F$-相关。证明$x \, d/dx$与$3y \, d/dy$是$F$-相关的，并用两个流验证@prop:vff-related-flows的第2项。
:::

::: exercise exr:vff-projective {level=2}
设$X_0 = d/dx$、$X_1 = x \, d/dx$和$X_2 = x^2 \, d/dx$在$\mathbb{R}$上。

1. 证明$[f \, d/dx, \ g \, d/dx] = (fg' - gf') \, d/dx$，并计算$i < j$时的三个括号$[X_i, X_j]$。
2. 求$X_0$、$X_1$和$X_2$的流及其定义域。证明每个映射$\theta_t$都具有形式$x \mapsto (ax + b)/(cx + d)$。
3. 这三个场中哪些是完备的？
:::

::: exercise exr:vff-stereographic-x {level=2}
设$L_x = (0, -z, y)$在$S^2$上，设$(u, v)$为$\varphi_N(x, y, z) = (x, y)/(1 - z)$的坐标。

1. 证明$(\varphi_N)_* L_x = uv \, \partial/\partial u + \frac12 (1 - u^2 + v^2) \, \partial/\partial v$，并求其零点。
2. $L_x$的曲线位于平面$x = c$上。用@prop:vff-related-flows证明：$(\varphi_N)_* L_x$的曲线位于直线$u = 0$上，也位于满足$0 < |c| < 1$的圆$(u - 1/c)^2 + v^2 = 1/c^2 - 1$上。
3. 直接验证该向量场与这些圆相切。
:::

::: exercise exr:vff-kronecker-period {level=2}
设$\gamma$为曲线@eq:vff-kronecker。

1. 设$\alpha = a/b$，其中$a$和$b > 0$是互素的整数。证明：使$\gamma(t + T) = \gamma(t)$成立的最小$T > 0$为$2\pi b$。曲线在角度$u$和角度$v$中分别绕行多少次后才闭合？
2. 设$\alpha$为无理数。证明对任意$T \ne 0$，$\gamma(t + T) = \gamma(t)$不成立。
:::

::: exercise exr:vff-rotation-derivative {level=2}
在$S^2$上检查@eq:vff-lie-derivative对$X = L_z$和$Y = L_x$是否成立。$L_z$的流是@ex:vff-sphere-flow的$R_t$，且对每个旋转$R$都有$R(\mathbf{a} \times \mathbf{b}) = R\mathbf{a} \times R\mathbf{b}$。证明@eq:vff-lie-derivative在$p$处的向量为$(R_{-t}\mathbf{e}_1) \times p$，并把它在$t = 0$处的导数与@eq:vff-rotation-brackets比较。
:::

::: exercise exr:vff-commuting-local {level=3}
设$X$和$Y$是定义在$M$上的光滑向量场，不一定完备，其流分别为$\theta$和$\psi$。假设$[X, Y] = 0$在$p$的一个邻域$W$内成立。证明存在一个$\varepsilon > 0$和一个开集$U \ni p$，使得$\theta_t \circ \psi_s(q)$和$\psi_s \circ \theta_t(q)$在$q \in U$和$|s|, |t| < \varepsilon$上均有定义且相等。
:::

::: exercise exr:vff-two-parameter {level=3}
设$X$和$Y$是定义在$M$上的光滑向量场，其流分别为$\theta$和$\psi$，且设$p \in M$。对于较小的$s$和$t$，令$c(s, t) = \psi_{-s} \circ \theta_{-t} \circ \psi_s \circ \theta_t(p)$。证明在点$p$处的一个局部坐标系中，
$$ \hat{c}(s, t) = \hat{p} + st \, [X, Y]^\wedge(\hat{p}) + O\big( (|s| + |t|)^3 \big) . $$
用$c(s, 0) = c(0, t) = p$和@eq:vff-gap。
:::

::: exercise exr:vff-linear-part {level=3}
设$X$是定义在$M$上的光滑场，具有$X_p = 0$。设$\hat{X}$和$\tilde{X}$是该场在$p$处两个坐标图中的局部表示，过渡映射为$\tau$。

1. 证明 $\tilde{X}(\tau(\mathbf{x})) = D\tau(\mathbf{x}) \, \hat{X}(\mathbf{x})$。
2. 证明 $D\tilde{X}(\tau(\hat{p})) = D\tau(\hat{p}) \, D\hat{X}(\hat{p}) \, D\tau(\hat{p})^{-1}$。为何需要 $X_p = 0$？
3. 设$X = d/dx$作用在$\mathbb{R}$上，第二张坐标图为$y = e^x$。求$\tilde{X}$，并证明第2项的公式在每一点都不成立。
:::

::: exercise exr:vff-lie {level=4 source=lie1888}
阅读 Lie 与 Engel 合著《变换群理论》第一卷的前几章@lie1888。Lie 如何表示无穷小变换？它与一参数变换群有什么关系？他把两个无穷小变换$Xf$和$Yf$作怎样的组合？为什么组合后仍是无穷小变换？对$r$个无穷小变换生成一个群，他给出了什么条件？
:::

::: exercise exr:vff-jacobi {level=4 source=jacobi1862}
阅读雅可比《新方法》[@jacobi1862]的开篇部分，该书由克莱布希在雅可比去世后出版。雅可比希望解决关于偏微分方程的哪一个问题？他组合了哪两个线性一阶算子$A(f)$和$B(f)$，并为何该组合不包含$f$的二阶导数？他证明了三个括号之间的哪一个恒等式，以及它与@eq:vff-jacobi有何关系？
:::

::: exercise exr:vff-compute {level=2 compute=true}
程序包`examples/G4/flow`包含`Flow`、`Hopf`、`Rotation`和`Gap`。

1. 运行 `Flow` 计算字段 `Hopf` 从 $(\frac12, \frac12, \frac12, \frac12)$ 到 $t = 2$ 的值，步长为 $n = 10$、$20$ 和 $40$，并与精确曲线 $t \mapsto e^{it}z$ 比较。当 $n$ 变为原来的两倍时，误差缩小多少倍？这说明了该方法的什么特性？
2. 设 $\mathbf{q} = (0.3, -0.5, 0.7)$。计算 $\lVert \texttt{Gap}(L_x, L_y, \mathbf{q}, t, 50) \rVert / t^2$ 对于 $t = 0.2, 0.1, \dots, 0.00625$。它趋近于哪个数，以及趋近速度如何？当将误差除以 $t^2$ 时，它趋近于哪个向量？
:::

::: exercise exr:vff-lean {level=2 lean=true}
在 Mathlib 中，`VectorField.lieBracket 𝕜 V W x`是赋范空间上两个向量场的括号，由映射$V, W \colon E \to E$给出。它是$DW(x) \, V(x) - DV(x) \, W(x)$，见@prop:vff-bracket-coordinates。证明括号是反交换的，即@thm:vff-bracket-jacobi中的第1项。

```lean
example (V W : ℝ × ℝ → ℝ × ℝ) (x : ℝ × ℝ) :
    VectorField.lieBracket ℝ V W x = - VectorField.lieBracket ℝ W V x := by
  sorry
```
:::

::: lean exr:vff-lean
:::
