---
title: 李括号
---

由@prop:vff-derivation可知，光滑向量场是$C^\infty(M)$的导子。两个场$X$和$Y$可以当作算子复合，得到$f \mapsto X(Yf)$，但复合结果不是场：它涉及二阶导数。在$\mathbb{R}^2$上令$X = \partial/\partial x$和$Y = x \, \partial/\partial y$。于是
$$ X(Yf) = \frac{\partial}{\partial x}\Big( x \frac{\partial f}{\partial y} \Big) = \frac{\partial f}{\partial y} + x \frac{\partial^2 f}{\partial x \, \partial y} , \qquad Y(Xf) = x \frac{\partial^2 f}{\partial y \, \partial x} . $$
二阶导数在差中相互抵消，得到$X(Yf) - Y(Xf) = \partial f/\partial y$。这又成为一个场。

::: definition def:vff-lie-bracket (李括号)
设$X$和$Y$是$M$上的光滑向量场。它们的**李括号**$[X, Y]$是作用在$C^\infty(M)$上的算子，由下式给出
$$ [X, Y] f = X(Yf) - Y(Xf) . $$ {#eq:vff-bracket}
:::

::: lean def:vff-lie-bracket
:::

算子$[X, Y]$是线性的，并且满足乘积法则：展开$X(Y(fg)) - Y(X(fg))$时，只对一个因子求导的项会两两抵消，如@exr:vff-bracket-derivation要求你验证。@prop:vff-derivation由此可知，$[X, Y]$是光滑向量场，即向量场$X$和$Y$的**李括号**。在一点处，$[X, Y]_p f = X_p(Yf) - Y_p(Xf)$。

::: proposition prop:vff-bracket-coordinates (坐标中的括号) {lean="none: this library has not stated it yet"}
在坐标卡$(x^i)$中，有$X = \sum_j X^j \, \partial/\partial x^j$和$Y = \sum_j Y^j \, \partial/\partial x^j$，
$$ [X, Y] = \sum_{i=1}^n \sum_{j=1}^n \Big( X^j \frac{\partial Y^i}{\partial x^j} - Y^j \frac{\partial X^i}{\partial x^j} \Big) \frac{\partial}{\partial x^i} . $$ {#eq:vff-bracket-coordinates}
对于$\mathbb{R}^n$某个开集上的向量场，把它写成到$\mathbb{R}^n$的映射，这就是$[X, Y] = DY \, X - DX \, Y$。
:::

::: proof
由@eq:tgt-components可知，$[X, Y]$的$i$分量为$[X, Y] x^i = X(Y^i) - Y(X^i)$，且$X(Y^i) = \sum_j X^j \, \partial Y^i/\partial x^j$。
:::

对于$X = \partial/\partial x$和$Y = x \, \partial/\partial y$，只有含$X^1 \, \partial Y^2/\partial x = 1$的项保留下来，所以$[X, Y] = \partial/\partial y$与上面的结果一致。坐标向量场的括号为$0$：$[\partial/\partial x^i, \partial/\partial x^j] f = \partial_i \partial_j \hat{f} - \partial_j \partial_i \hat{f} = 0$。

## 括号的规则

::: theorem thm:vff-bracket-jacobi (括号的性质)
对于光滑向量场 $X$、$Y$、$Z$ 在 $M$ 和 $f, g \in C^\infty(M)$ 上：

1. 括号关于$\mathbb{R}$是双线性的，且$[Y, X] = -[X, Y]$。
2. **雅可比恒等式**成立：
$$ [X, [Y, Z]] + [Y, [Z, X]] + [Z, [X, Y]] = 0 . $$ {#eq:vff-jacobi}
3. $[fX, gY] = fg \, [X, Y] + f \, (Xg) \, Y - g \, (Yf) \, X$.
4. 设$F \colon M \to N$为光滑的。若$X_1$和$X_2$与$Y_1$和$Y_2$是$F$-相关的，则$[X_1, X_2]$与$[Y_1, Y_2]$是$F$-相关的。
:::

::: proof
1. 两者都可直接由@eq:vff-bracket得出。
2. 把三个括号分别作用在函数$h$上展开。第一个是$XYZh - XZYh - YZXh + ZYXh$，其中$XYZh$表示$X(Y(Zh))$。另外两个由循环替换$X \to Y \to Z \to X$得到：
$$ YZXh - YXZh - ZXYh + XZYh , \qquad ZXYh - ZYXh - XYZh + YXZh . $$
在$X$、$Y$、$Z$的所有六种排列中，每种都出现两次，且符号相反，所以总和为$0$。
3. 将$[fX, gY]$应用于$h$。由乘积法则，$fX(gYh) = fg \, XYh + f \, (Xg) \, Yh$，以及$gY(fXh) = gf \, YXh + g \, (Yf) \, Xh$。相减。
4. 由@lem:vff-related-functions用两次，得到$X_1 X_2 (f \circ F) = X_1 \big( (Y_2 f) \circ F \big) = (Y_1 Y_2 f) \circ F$。减去把两个指标$1$和$2$交换后得到的同样式子，再用一次@lem:vff-related-functions。
:::

::: lean thm:vff-bracket-jacobi
:::

第4项说明，对于微分同胚，$F_*[X, Y] = [F_*X, F_*Y]$。所以括号与坐标卡的选择无关，尽管@eq:vff-bracket-coordinates用到了坐标卡。第3项说明括号关于$C^\infty(M)$不是线性的：其中会出现$f$和$g$的导数。一个带有双线性乘积、满足反对称性和@eq:vff-jacobi的向量空间称为李代数。因此，$\mathfrak{X}(M)$在括号运算下构成李代数，并且当$\dim M \ge 1$时是无限维的。

## 球体的旋转场

对于$\mathbf{a} \in \mathbb{R}^3$，令$V_{\mathbf{a}}(\mathbf{x}) = \mathbf{a} \times \mathbf{x}$，即A1中的叉积。它是绕轴$\mathbf{a}$旋转的速度场，并且与$S^2$相切，因为$\mathbf{x} \cdot (\mathbf{a} \times \mathbf{x}) = 0$。球面@ex:vff-sphere-rotation上的场为$L_x = V_{\mathbf{e}_1} = (0, -z, y)$、$L_y = V_{\mathbf{e}_2} = (z, 0, -x)$和$L_z = V_{\mathbf{e}_3} = (-y, x, 0)$。

::: proposition prop:vff-rotation-brackets (旋转场的括号) {lean="none: this library has not stated it yet"}
对于$\mathbf{a}, \mathbf{b} \in \mathbb{R}^3$，在$\mathbb{R}^3$上和$S^2$上都有$[V_{\mathbf{a}}, V_{\mathbf{b}}] = -V_{\mathbf{a} \times \mathbf{b}}$。特别地
$$ [L_x, L_y] = -L_z , \qquad [L_y, L_z] = -L_x , \qquad [L_z, L_x] = -L_y . $$ {#eq:vff-rotation-brackets}
:::

::: proof
$V_{\mathbf{b}}$是线性的，所以$DV_{\mathbf{b}} \, \mathbf{v} = \mathbf{b} \times \mathbf{v}$。由@prop:vff-bracket-coordinates得
$$ [V_{\mathbf{a}}, V_{\mathbf{b}}](\mathbf{x}) = \mathbf{b} \times (\mathbf{a} \times \mathbf{x}) - \mathbf{a} \times (\mathbf{b} \times \mathbf{x}) . $$
叉积满足它自己的雅可比恒等式$\mathbf{a} \times (\mathbf{b} \times \mathbf{x}) + \mathbf{b} \times (\mathbf{x} \times \mathbf{a}) + \mathbf{x} \times (\mathbf{a} \times \mathbf{b}) = \mathbf{0}$，这由$\mathbf{a} \times (\mathbf{b} \times \mathbf{c}) = (\mathbf{a} \cdot \mathbf{c})\mathbf{b} - (\mathbf{a} \cdot \mathbf{b})\mathbf{c}$推出。与$\mathbf{x} \times \mathbf{a} = -\mathbf{a} \times \mathbf{x}$结合可得$\mathbf{b} \times (\mathbf{a} \times \mathbf{x}) - \mathbf{a} \times (\mathbf{b} \times \mathbf{x}) = \mathbf{x} \times (\mathbf{a} \times \mathbf{b}) = -V_{\mathbf{a} \times \mathbf{b}}(\mathbf{x})$。在$S^2$上，这些场与$\mathbb{R}^3$中的场$\iota$相关，因此@thm:vff-bracket-jacobi的第4项把这个结果推广过去。
:::

所以，旋转场的括号是它们旋转轴的叉积，最多相差一个符号。$L_x$、$L_y$、$L_z$在$\mathfrak{X}(S^2)$中张成一个维数为$3$的李代数，即旋转群$SO(3)$的李代数。第12章会再次讲到它，并说明符号的来源。

## 括号反映流之间的差异

沿$X$走$t$时间，然后沿$Y$走，再沿$X$返回，最后沿$Y$返回。若流动可交换，则会回到起点。对于$X = \partial/\partial x$和$Y = x \, \partial/\partial y$，你并不会如此。从$(x_0, y_0)$出发，四条路径通向
$$ (x_0 + t, \, y_0) , \quad (x_0 + t, \, y_0 + t(x_0 + t)) , \quad (x_0, \, y_0 + t(x_0 + t)) , \quad (x_0, \, y_0 + t(x_0 + t) - tx_0) , $$
最后一个点是$(x_0, y_0 + t^2)$。差距是$t^2 \, \partial/\partial y = t^2 [X, Y]$，如@fig:vff-bracket-gap的（a）图所示。

::: proposition prop:vff-bracket-gap (四流的间隙) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
设$X$和$Y$是定义在$M$上的光滑向量场，其流分别为$\theta$和$\psi$，且设$p \in M$。当$|t|$足够小时，该点
$$ c(t) = \psi_{-t} \circ \theta_{-t} \circ \psi_t \circ \theta_t(p) $$
已定义，且在图表$p$中，
$$ \hat{c}(t) = \hat{p} + t^2 \, [X, Y]^\wedge(\hat{p}) + O(t^3) , $$ {#eq:vff-gap}
其中$\hat{p}$是图表中的点，$[X, Y]^\wedge$是括号内的分量。
:::

::: proof
设$K$是$p$的一个紧邻域。由@lem:vff-uniform-time可知，对两个场以及流的连续性，以下四个点是有定义的，并且在小$|t|$时仍位于$K$内。在局部坐标系中，将$\mathbf{a} = X(\hat{p})$、$\mathbf{b} = Y(\hat{p})$、$A = DX(\hat{p})$和$B = DY(\hat{p})$写成场映射到$\mathbb{R}^n$的形式。由于$\theta$是光滑的，根据$t$中的泰勒定理可得
$$ \theta_t(\mathbf{x}) = \mathbf{x} + t \, X(\mathbf{x}) + \tfrac{t^2}{2} \, DX(\mathbf{x}) X(\mathbf{x}) + O(t^3) , $$
对$\mathbf{x}$在$\hat{p}$附近一致成立，因为$\frac{d^2}{dt^2} \theta_t(\mathbf{x}) = DX(\theta_t(\mathbf{x})) \, X(\theta_t(\mathbf{x}))$。同样的结论也适用于$\psi$和$Y$。下面四个点都是$\hat{p} + O(t)$，因此在这些点上，$X$和$Y$分别是$\mathbf{a}$和$\mathbf{b}$，再加上对位移应用$A$和$B$，再加上$O(t^2)$。保留到$t^2$项的项：
$$ \begin{aligned} \mathbf{x}_1 = \theta_t(\hat{p}) &= \hat{p} + t\mathbf{a} + \tfrac{t^2}{2} A\mathbf{a} , \\ \mathbf{x}_2 = \psi_t(\mathbf{x}_1) &= \mathbf{x}_1 + t(\mathbf{b} + tB\mathbf{a}) + \tfrac{t^2}{2} B\mathbf{b} = \hat{p} + t(\mathbf{a} + \mathbf{b}) + t^2 \big( \tfrac12 A\mathbf{a} + B\mathbf{a} + \tfrac12 B\mathbf{b} \big) , \\ \mathbf{x}_3 = \theta_{-t}(\mathbf{x}_2) &= \mathbf{x}_2 - t\big( \mathbf{a} + tA(\mathbf{a} + \mathbf{b}) \big) + \tfrac{t^2}{2} A\mathbf{a} = \hat{p} + t\mathbf{b} + t^2 \big( B\mathbf{a} - A\mathbf{b} + \tfrac12 B\mathbf{b} \big) , \\ \mathbf{x}_4 = \psi_{-t}(\mathbf{x}_3) &= \mathbf{x}_3 - t(\mathbf{b} + tB\mathbf{b}) + \tfrac{t^2}{2} B\mathbf{b} = \hat{p} + t^2 (B\mathbf{a} - A\mathbf{b}) , \end{aligned} $$
每一项至多$O(t^3)$。由@prop:vff-bracket-coordinates，得$B\mathbf{a} - A\mathbf{b} = DY \, X - DX \, Y = [X, Y]^\wedge(\hat{p})$。
:::

括号表示流的二阶缺陷。一阶项$t\mathbf{a}$和$t\mathbf{b}$对任意两个场都相互抵消，括号即为剩余部分。对于场$\partial/\partial x$和$x \, \partial/\partial y$，误差项$O(t^3)$消失。对于旋转向量场$L_x$和$L_y$，它不消失，且缺陷仅在二阶上表现为$t^2 [L_x, L_y] = -t^2 L_z$。图@fig:vff-bracket-gap(b)对其进行了测量。

::: figure fig:vff-bracket-gap {fig=g4-vff-bracket-gap width=1.0}
(a) 从$p = (0.3, 0.2)$出发、分别沿$X = \partial/\partial x$、$Y = x \, \partial/\partial y$、$-X$和$-Y$走出的四条路径，每条路径的运行时间均为$t = 0.8$。该路径与$p$相距$(0, t^2) = (0, 0.64)$。(b) 对于位于$(0.3, -0.5, 0.7)$的$L_x$和$L_y$，在$t = 0.2/2^k$的$k = 0, \dots, 5$取值下，与$t$之间的间隔长度以对数刻度表示。这些点落在一条斜率为$2$的直线上。
:::

缝隙提供了括号的另一种视角。流动$\theta_{-t}$将向量$Y$在$\theta_t(p)$处带回到点$p$。结果的导数就是括号。

::: proposition prop:vff-lie-derivative (括号作为沿流的导数) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
设$X$和$Y$是定义在$M$上的光滑矢量场，设$\theta$是$X$的流，且设$p \in M$。则
$$ [X, Y]_p = \frac{d}{dt}\Big|_{t = 0} \, d(\theta_{-t})_{\theta_t(p)} \big( Y_{\theta_t(p)} \big) . $$ {#eq:vff-lie-derivative}
:::

::: proof
右边的向量位于$T_pM$中，且在坐标图下在$t$中是光滑的。采用上一证明中的记号，$D\theta_{-t}(\mathbf{x}) = I - t \, DX(\mathbf{x}) + O(t^2)$，因为$\frac{\partial}{\partial t} D\theta_t(\mathbf{x}) = DX(\theta_t(\mathbf{x})) \, D\theta_t(\mathbf{x})$。在$\mathbf{x} = \theta_t(\hat{p}) = \hat{p} + t\mathbf{a} + O(t^2)$处有$Y(\mathbf{x}) = \mathbf{b} + tB\mathbf{a} + O(t^2)$。因此该向量是$(I - tA)(\mathbf{b} + tB\mathbf{a}) + O(t^2) = \mathbf{b} + t(B\mathbf{a} - A\mathbf{b}) + O(t^2)$，其在$t = 0$处的导数为$B\mathbf{a} - A\mathbf{b}$。
:::

## 交换流

括号决定了两个流是否可交换。我们对其完备场情形作出陈述；@exr:vff-commuting-local在某点附近消除了这一假设。

::: theorem thm:vff-commuting-flows (交换流) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
设$X$和$Y$是定义在$M$上的完备光滑流形，其流分别为$\theta$和$\psi$。下列条件等价。

1. $[X, Y] = 0$.
2. 每一个$\theta_t$都将其自身映射到$Y$：$(\theta_t)_* Y = Y$对所有$t$成立。
3. 流互相交换：$\theta_t \circ \psi_s = \psi_s \circ \theta_t$对所有$s, t$成立。
:::

::: proof
1 推出 2。固定 $p$，并代入 $V(t) = d(\theta_{-t})_{\theta_t(p)}\big( Y_{\theta_t(p)} \big) \in T_pM$。设 $q = \theta_t(p)$。由群律和链式法则，得 $V(t + h) = d(\theta_{-t})_q \Big( d(\theta_{-h})_{\theta_h(q)}\big( Y_{\theta_h(q)} \big) \Big)$。线性映射 $d(\theta_{-t})_q$与 $h$无关，因此由 @eq:vff-lie-derivative在 $q$处，得 $V'(t) = d(\theta_{-t})_q \big( [X, Y]_q \big) = 0$。所以 $V(t) = V(0) = Y_p$。由 @eq:vff-pushforward知，$V(t)$是 $(\theta_{-t})_* Y$在 $p$处的值，故对所有 $t$有 $(\theta_{-t})_* Y = Y$。

2 蕴含 1。由 2 和 @eq:vff-pushforward可知，@eq:vff-lie-derivative中的向量对所有$t$都是$\big( (\theta_{-t})_* Y \big)_p = Y_p$，因此其导数 $[X, Y]_p$为 $0$。

2 推出 3。由 2 知，$Y$与自身是$\theta_t$相关的。由@prop:vff-related-flows知，$\theta_t$将$Y$的流动传递给自身：$\theta_t \circ \psi_s = \psi_s \circ \theta_t$。

3 推出 2。对 $\theta_t(\psi_s(p)) = \psi_s(\theta_t(p))$ 关于 $s$ 在 $s = 0$ 处求导。链式法则给出 $d(\theta_t)_p(Y_p) = Y_{\theta_t(p)}$。
:::

对于$\partial/\partial x$和$\partial/\partial y$，流动是平移，它们可交换。对于$\partial/\partial x$和$x \, \partial/\partial y$，它们不可交换，而对于$\mathbb{R}^3$中关于两个轴的旋转，同样不可交换。先绕一个轴转四分之一圈，再绕另一个轴转，得到的位置与相反顺序不同。

## 计算一个括号

括号可由@eq:vff-bracket-coordinates利用数值导数计算，并与@prop:vff-bracket-gap的间隙进行验证。

::: algorithm alg:vff-bracket (一个括号和流量的间隙)
光滑场 $X$ 和 $Y$ 在 $\mathbb{R}^n$ 的一个开集上，一点 $\mathbf{x}$，一步长 $h$ 和一时间 $t$。

1. 用步长$h$的中心差分法计算$DY(\mathbf{x}) X(\mathbf{x})$和$DX(\mathbf{x}) Y(\mathbf{x})$，并将它们的差值作为$[X, Y](\mathbf{x})$返回。
2. 依照$X$、$Y$、$-X$和$-Y$从$\mathbf{x}$出发，每次历时$t$，以@alg:vff-flow为步长，得到终点减去$\mathbf{x}$作为间隙。

$[X, Y](\mathbf{x})$，误差为阶$h^2$，差距为$t^2 [X, Y](\mathbf{x}) + O(t^3)$。
:::

```go file=examples/G4/flow/flow.go region=bracket
// Bracket returns the Lie bracket [X, Y](x) = DY(x) X(x) - DX(x) Y(x) in coordinates, with the derivatives of the
// fields along X(x) and Y(x) by central differences with the step h.
func Bracket(X, Y Field, x []float64, h float64) []float64 {
    dyx := directional(Y, x, X(x), h)
    dxy := directional(X, x, Y(x), h)
    out := make([]float64, len(x))
    for i := range x {
        out[i] = dyx[i] - dxy[i]
    }
    return out
}

// directional returns DF(x) v = (F(x + hv) - F(x - hv))/(2h) for a field F.
func directional(F Field, x, v []float64, h float64) []float64 {
    p, m := F(axpy(x, h, v)), F(axpy(x, -h, v))
    out := make([]float64, len(x))
    for i := range x {
        out[i] = (p[i] - m[i]) / (2 * h)
    }
    return out
}

// Gap returns the point reached from x by following X, Y, -X and -Y for the time t each, minus x: the gap
// theta^Y_{-t} theta^X_{-t} theta^Y_t theta^X_t (x) - x, which is t^2 [X, Y](x) + O(t^3). Each flow takes n steps.
func Gap(X, Y Field, x []float64, t float64, n int) []float64 {
    y := Flow(X, x, t, n)
    y = Flow(Y, y, t, n)
    y = Flow(X, y, -t, n)
    y = Flow(Y, y, -t, n)
    return axpy(y, -1, x)
}
```

测验检查了$[\partial/\partial x, x \, \partial/\partial y] = \partial/\partial y$在$(0.4, -1.2)$处，以及$[L_x, L_y] = -L_z$在$(0.3, -0.5, 0.7)$处，两者均用于$10^{-9}$。在原点处，$t = 0.3$的$\partial/\partial x$与$x \, \partial/\partial y$之间的间隙为$(0, 0.09)$至$10^{-12}$，如上计算所示。对于$L_x$和$L_y$在$(0.3, -0.5, 0.7)$处，每一流程取$50$步，误差$\lvert \mathrm{gap}/t^2 - [L_x, L_y] \rvert$为

| $t$ | $0.2$ | $0.1$ | $0.05$ | $0.025$ |
| --- | --- | --- | --- | --- |
| 错误 | $0.090874$ | $0.047944$ | $0.024611$ | $0.012465$ |

它在$t$处减半，正如@eq:vff-gap中的$O(t^3)$项所预测的。

::: check chk:vff-bracket
1. 计算 $[x \, \partial/\partial y, \ y \, \partial/\partial x]$ 在 $\mathbb{R}^2$ 上的值。
2. 计算 $[\partial/\partial x, \ e^x \, \partial/\partial y]$，并求出四个流向原点的差距。
3. 使用@eq:vff-rotation-brackets求得$[L_x, [L_x, L_y]]$，并验证$L_x$、$L_y$和$L_z$的雅可比恒等式。
:::
