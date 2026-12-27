---
title: 粘合
---

球面$S^2$是两个沿赤道粘合的圆盘。每个圆盘上的丛都是乘积，而整个丛由两个乘积沿赤道粘合的方式决定。粘合由一个矩阵回路给出。本节用这种方式理解切丛$TS^2$，并证明@thm:vbd-ts2-nontrivial。

## 由矩阵回路构造的丛

使用 $\varphi_N$ 在 $S^2 \setminus \{ N \}$ 上的球极投影坐标图，以及 $\varphi_S$ 在 $S^2 \setminus \{ S \}$ 上的球极投影坐标图（@eq:smf-stereographic）。它们的重叠区域 $S^2 \setminus \{ N, S \}$ 在坐标 $\mathbf{u} = \varphi_N(p)$ 下是 $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ 的一个副本，赤道是圆 $\lVert \mathbf{u} \rVert = 1$，在赤道上 $\varphi_S = \varphi_N$ 由 @eq:smf-inversion 给出。我们把 $S^1$ 的点写成 $\mathbf{u} = (\cos\theta, \sin\theta)$。

::: definition def:vbd-clutching (抓握函数) {lean="none: this library has no clutching functions yet"}
一个**粘合函数**是光滑映射 $c \colon S^1 \to \mathrm{GL}(k, \mathbb{R})$。覆盖 $S^2 \setminus \{ N \}$、$S^2 \setminus \{ S \}$ 上的丛 $E_c$（底空间为 $S^2$）是 @thm:vbd-cocycle 的丛，其过渡函数为
$$ g_{SN}(p) = c\Big( \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert} \Big) , \qquad \mathbf{u} = \varphi_N(p) \ne \mathbf{0} . $$ {#eq:vbd-clutching}
反之，若$E$是定义在$S^2$上的秩为$k$的向量丛，具有在$S^2 \setminus \{ N \}$和$S^2 \setminus \{ S \}$上的局部平凡化，则$E$的粘合函数为其在赤道上的过渡函数$g_{SN}$。
:::

只有两个集合时，上循环条件只要求 $g_{NS} = g_{SN}^{-1}$，因此每个光滑映射 $c$ 都给出一个丛。常数回路 $c = I$ 给出平凡丛。当 $k = 2$ 时，回路 $R_m(\theta)$（即旋转角度 $m\theta$，其中 $m$ 为整数）给出秩为 $2$ 的丛 $E_{R_m}$。对于用坐标平凡化的切丛，@eq:vbd-ts2-transition 给出粘合函数，
$$ c_{TS^2}(\theta) = I - 2\mathbf{u}\mathbf{u}^{\mathsf T} = \begin{pmatrix} -\cos 2\theta & -\sin 2\theta \\ -\sin 2\theta & \cos 2\theta \end{pmatrix} . $$ {#eq:vbd-ts2-clutching}
在圆 $\lVert \mathbf{u} \rVert = r$ 上，过渡函数是同一个矩阵的 $r^{-2}$ 倍。

## 矩阵回路的绕数

对于回路 $A \colon [0, 2\pi] \to \mathrm{GL}(2, \mathbb{R})$（满足 $A(0) = A(2\pi)$），第一列 $A(\theta)\mathbf{e}_1$ 永远不为 $\mathbf{0}$。因此它是 $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ 中的闭合曲线。我们称它绕 $\mathbf{0}$ 的绕数为回路 $w(A)$ 的绕数。矩阵 $A(\theta)$ 的行列式永远不为 $0$，所以它沿回路保持同一个符号。

::: example ex:vbd-winding-examples (三个绕行数)
1. 旋转回路 $R_m$ 的第一列是 $(\cos m\theta, \sin m\theta)$，因此 $w(R_m) = m$，且 $\det R_m = 1$。
2. @eq:vbd-ts2-clutching的第一列是$(-\cos 2\theta, -\sin 2\theta)$，即角度为$2\theta + \pi$的点。它绕原点转了两圈，所以$w(c_{TS^2}) = 2$，且$\det c_{TS^2} = -1$。
3. 一个常数回路的绕数是$0$。
:::

::: lemma lem:vbd-winding-homotopy (变形保持缠绕数) {lean="none: this library has not stated it yet"}
设 $A_s(\theta)$（其中 $0 \le s \le 1$，$0 \le \theta \le 2\pi$）为可逆的 $2 \times 2$ 矩阵，满足 $A_s(0) = A_s(2\pi)$，且 $A_s(\theta)$ 和 $\partial_\theta A_s(\theta)$ 关于 $(s, \theta)$ 连续。则 $w(A_s)$ 与 $s$ 无关。
:::

::: proof
设 $\boldsymbol{\gamma}_s(\theta) = A_s(\theta)\mathbf{e}_1 = (x, y)$。由 @eq:li-winding，
$$ w(A_s) = \frac{1}{2\pi} \int_0^{2\pi} \frac{x \, \partial_\theta y - y \, \partial_\theta x}{x^2 + y^2} \, d\theta . $$
被积函数在紧致矩形 $[0, 1] \times [0, 2\pi]$ 上连续，因为分母永远不为 $0$。所以它一致连续，积分是 $s$ 的连续函数。由 @thm:winding-integer 可知，这个函数取整数值。从 $[0, 1]$ 到 $\mathbb{Z}$ 的连续函数由介值定理可知是常数。
:::

::: proposition prop:vbd-clutching-degree (TS^2 的粘合函数绕两圈) {lean="none: this library has not stated it yet"}
$TS^2$ 的粘合函数 @eq:vbd-ts2-clutching 的绕数为 $2$，行列式为 $-1$。在每一个圆 $\lVert \mathbf{u} \rVert = r$ 上，过渡函数 $g_{SN}$ 的绕数也是 $2$。
:::

::: proof
第一部分是@ex:vbd-winding-examples。在半径为$r$的圆上，矩阵是$r^{-2} c_{TS^2}(\theta)$，正因子不会改变第一列的角度。
:::

@fig:vbd-clutching 展示了两个半球及其坐标标架，以及 $c_{TS^2}$ 的第一列在转两圈时的情形。

::: figure fig:vbd-clutching {fig=g4-vbd-clutching width=1.0}
(a) 球面上，在赤道的十二个点上，标出$\varphi_N$的坐标向量$\partial/\partial u^1$（蓝色）和$\varphi_S$的坐标向量（橙色）。这两个标架由@eq:vbd-ts2-clutching粘合。(b) 对$\theta$的十二个值，在点$(\cos\theta, \sin\theta)$处画出$c_{TS^2}(\theta)$的第一列。当点绕行一周时，它转了两圈。
:::

计算机从采样中读取绕数。

::: algorithm alg:vbd-clutching (矩阵回路的绕数)
输入：可逆 $2 \times 2$ 矩阵的回路 $A$，以及采样数 $n$。

1. 对于 $j = 0, 1, \dots, n$，设 $\theta_j = 2\pi j / n$，并设 $\mathbf{a}_j$ 为 $A(\theta_j)$ 的第一列。检查 $\det A(\theta_j)$ 的符号与 $\det A(0)$ 相同。
2. 对于 $j = 1, \dots, n$，设 $\delta_j$ 为 $(-\pi, \pi]$ 中从 $\mathbf{a}_{j-1}$ 到 $\mathbf{a}_j$ 的角，用叉积和点积的 $\operatorname{atan2}$ 来计算。

$w = \frac{1}{2\pi} \sum_j \delta_j$，以及行列式的符号。
:::

```go file=examples/G4/bundle/bundle.go region=clutching
// Loop is a loop of invertible 2 by 2 matrices, a map of the angle t in [0, 2 pi] with Loop(2 pi) = Loop(0).
type Loop func(t float64) Mat2

// Det returns the determinant of A.
func Det(A Mat2) float64 { return A[0][0]*A[1][1] - A[0][1]*A[1][0] }

// ErrDet reports a loop whose determinant is 0 or changes its sign at a sample point.
var ErrDet = errors.New("bundle: the determinant vanishes or changes its sign along the loop")

// Winding returns the winding number of the loop A, sampled at the n angles 2 pi k/n, and the sign of its
// determinant. The determinant must keep one sign, so the loop stays in one of the two parts of GL(2, R). The winding
// number is the sum of the angle steps of the first column, each step taken in (-pi, pi], divided by 2 pi. It is
// correct when each true step is less than pi in size, which holds for n large enough.
func Winding(A Loop, n int) (w float64, sign int, err error) {
    col := func(t float64) Vec2 { M := A(t); return Vec2{M[0][0], M[1][0]} }
    d0 := Det(A(0))
    if d0 == 0 {
        return 0, 0, ErrDet
    }
    sum := 0.0
    prev := col(0)
    for k := 1; k <= n; k++ {
        t := 2 * math.Pi * float64(k) / float64(n)
        if Det(A(t))*d0 <= 0 {
            return 0, 0, ErrDet
        }
        c := col(t)
        sum += math.Atan2(prev[0]*c[1]-prev[1]*c[0], prev[0]*c[0]+prev[1]*c[1])
        prev = c
    }
    sign = 1
    if d0 < 0 {
        sign = -1
    }
    return sum / (2 * math.Pi), sign, nil
}

// TS2Clutching is the clutching map of TS^2 for the stereographic charts: the transition from North to South on the
// circle |u| = r, at the angle t. On the equator r = 1 it is the reflection I - 2 u u^T.
func TS2Clutching(r float64) Loop {
    return func(t float64) Mat2 { return InversionJacobian(Vec2{r * math.Cos(t), r * math.Sin(t)}) }
}

// Rotation returns the loop of rotations by the angle k t.
func Rotation(k float64) Loop {
    return func(t float64) Mat2 {
        c, s := math.Cos(k*t), math.Sin(k*t)
        return Mat2{{c, -s}, {s, c}}
    }
}
```

测验`TestWinding`利用行列式符号$-1$，在圆周$r = 0.3$、$1$和$2.5$上的传递函数中找出$w = 2.000000000000$，并满足$n = 100$。当每个真实角度步长小于$\pi$时，该方法正确。在$n = 3$下，$c_{TS^2}$的真实步长为$4\pi/3$，每项读作$-2\pi/3$，输出为$-1$。在$n = 5$和$n = 8$下，输出再次为$2$（@exr:vbd-compute）。

## S^2 的切丛不是平凡的

现在我们证明@thm:vbd-ts2-nontrivial。假设$X_1, X_2$是$TS^2$的一个全局框架。在$S^2 \setminus \{ N \}$上，将$X_j = \sum_i a_{ij} \, \partial/\partial u^i$用$\varphi_N$的坐标表示。这得到一个值域在$\mathrm{GL}(2, \mathbb{R})$的光滑映射$a \colon S^2 \setminus \{ N \} \to \mathrm{GL}(2, \mathbb{R})$，因为$X_1, X_2$是基。同样，$\varphi_S$的坐标给出一个光滑映射$b \colon S^2 \setminus \{ S \} \to \mathrm{GL}(2, \mathbb{R})$。在重叠区域，$b$的列是$a$的列经$g_{SN}$变换所得，因此$b = g_{SN} \, a$，且
$$ g_{SN}(p) = b(p) \, a(p)^{-1} , \qquad p \in S^2 \setminus \{ N, S \} . $$ {#eq:vbd-frame-split}
现在把赤道收缩到两极。对于 $0 \le s \le 1$，令
$$ A_s(\theta) = b\big( \varphi_S^{-1}((1 - s)\mathbf{u}) \big) \, a\big( \varphi_N^{-1}((1 - s)\mathbf{u}) \big)^{-1} , \qquad \mathbf{u} = (\cos\theta, \sin\theta) . $$
点$\varphi_S^{-1}((1 - s)\mathbf{u})$从赤道移动到$N$，在$b$处定义；点$\varphi_N^{-1}((1 - s)\mathbf{u})$移动到$S$，在$a$处定义。因此，$A_s(\theta)$在$(s, \theta)$内是可逆且光滑的。在$s = 0$处，两个点都重合于赤道上的点$\mathbf{u}$，且$A_0 = c_{TS^2}$由@eq:vbd-frame-split决定。在$s = 1$处，循环$A_1(\theta) = b(N) \, a(S)^{-1}$为常量。由@lem:vbd-winding-homotopy知，$w(c_{TS^2}) = w(A_1) = 0$。这与@prop:vbd-clutching-degree矛盾，因此不存在全局框架。

同样的论证说明更多。若覆盖 $S^2$ 的丛在两个帽上有平凡化，且该丛平凡，则其粘合函数可以变形为常数回路，其绕数为 $0$。所以当 $m \ne 0$ 时，$E_{R_m}$ 不平凡。可以证明，$S^2$ 上秩为 $2$ 的定向丛的同构类与整数一一对应，对应方式取粘合函数的绕数（行列式为正）[@steenrod1951]。若用反射 $(u^1, u^2) \mapsto (u^1, -u^2)$ 改变坐标图 $\varphi_S$，则 $TS^2$ 的粘合函数变为绕数为 $-2$ 的旋转回路（@exr:vbd-clutching-ts2）。

## 圆上的线丛

圆是把两段弧在两个位置粘合而成的，圆上的线丛由两个符号决定。

::: theorem thm:vbd-line-bundles-circle (圆上的线丛) {lean="none: the proof is long and is left to a later pass"}
$S^1$ 上的每个光滑线丛都同构于柱面 $E_0$ 或莫比乌斯带 $E_1$，而不会同时同构于两者。
:::

::: proof
设 $L$ 是 $S^1$ 上的线丛。每个点都有一个邻域，$L$ 在该邻域上平凡。固定 $\eta = 0.1$。由紧致性，当 $m \ge 3$ 足够大时，对 $j = 1, \dots, m$，$L$ 在每个开弧 $I_j$（角介于 $(2\pi(j - 1) - \eta)/m$ 与 $(2\pi j + \eta)/m$ 之间）上平凡。则 $I_j$ 只与 $I_{j-1}$ 和 $I_{j+1}$ 相交（下标按模 $m$ 计），且每个重叠区域 $I_j \cap I_{j+1}$ 是一段短弧，因而是连通的。固定 $I_j$ 上的局部平凡化 $\Phi_j$。

过渡函数 $g_{j, j+1}$ 是连通弧 $I_j \cap I_{j+1}$ 上的连续函数，且没有零点，所以它有恒定符号 $\epsilon_j$。令 $\epsilon(L) = \epsilon_1 \cdots \epsilon_m$。每个在 $I_j$ 上的其他平凡化都具有形式 $\lambda_j \Phi_j$，其中 $\lambda_j$ 在弧 $I_j$ 上没有零点，所以有恒定符号。新的过渡函数是 $\lambda_j g_{j, j+1} / \lambda_{j+1}$。每个 $\lambda_j$ 在乘积中出现两次，所以 $\epsilon(L)$ 与平凡化的选取无关。同构 $L \to L'$ 把 $L'$ 的平凡化变为 $L$ 的平凡化，且过渡函数相同，所以 $\epsilon(L) = \epsilon(L')$。

假设 $\epsilon(L) = 1$。若 $\epsilon_1 = -1$，则改变 $\Phi_2$的符号；若新的 $\epsilon_2 = -1$，则改变 $\Phi_3$的符号，依此类推，直到 $\Phi_m$。于是得到 $\epsilon_1 = \dots = \epsilon_{m-1} = 1$，以及 $\epsilon_m = \epsilon(L) = 1$。现在所有过渡函数均为正数。令 $\sigma_j = \Phi_j^{-1}(\cdot, 1)$在 $I_j$上定义，且在 $S^1$上定义一个光滑的划分单位 $\psi_j$，满足 $\operatorname{supp} \psi_j \subseteq I_j$，由 @thm:pou-partition-exists得到。截面 $s = \sum_j \psi_j \sigma_j$是光滑的。在一点 $p \in I_l$处，其在平凡化 $\Phi_l$下的值为 $\sum_j \psi_j(p) \, g_{lj}(p)$，这是对所有 $j$的求和，其中满足 $p \in I_j$。每个 $g_{lj}(p)$均为正数，且各项 $\psi_j(p)$不为负，其总和为 $1$，因此该值为正。所以 $s$没有零点，且 $L$由 @thm:vbd-frame-trivial平凡化。

对于莫比乌斯带，取$\Phi_j$减去@eq:vbd-mobius-chart，其中$I_j$的角度在上述区间内。在$I_j \cap I_{j+1}$上（$j < m$），两者使用相同的角度，因此$g_{j, j+1} = 1$。在$I_m \cap I_1$上，$\Phi_1$的角度是$\Phi_m$的角度减去$2\pi$，如同@prop:vbd-mobius的证明一样，$g_{m, 1} = -1$。所以$\epsilon(E_1) = -1$，而$\epsilon(E_0) = 1$，这两个丛不同构。

假设$\epsilon(L) = -1$。丛$\mathrm{Hom}(E_1, L)$的过渡函数为$g^L_{j, j+1} / g^{E_1}_{j, j+1}$，由@sec:vbd-constructions，其符号为$\epsilon_j(L) \, \epsilon_j(E_1)$。它们的乘积是$(-1)(-1) = 1$，因此$\mathrm{Hom}(E_1, L)$是平凡的，并且有一个无零点的截面$F$。于是$F$是丛同态$E_1 \to L$，在每一纤维上都是同构，由@lem:vbd-fibrewise-iso知其整体也是同构。
:::

所以符号积$\epsilon(L)$是圆上线丛的完全不变量。线丛的张量积使其相乘，因为过渡函数相乘。所以$E_1 \otimes E_1 \cong E_0$再次成立，$S^1$上的线丛在$\otimes$下构成一个有两个元素的群。

::: check chk:vbd-clutching
1. $\theta \mapsto \operatorname{diag}(e^{\cos\theta}, 1) \, R_3(\theta)$所画的闭合曲线的环绕数是多少？
2. 设$S^1$上的线丛由三个弧覆盖，过渡符号为$\epsilon_1 = -1$、$\epsilon_2 = -1$、$\epsilon_3 = 1$。求它的$\epsilon(L)$。它是哪种丛？
3. 证明对于旋转环路，$w(R_m R_l) = m + l$成立。
:::
