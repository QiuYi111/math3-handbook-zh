---
title: 幂、指数与稳定性
---

A1 已经对可对角化的$A$求解了$x' = Ax$和$u_{k+1} = Au_k$，并说明亏损矩阵会产生$t e^{\lambda t}$这样的项（@rem:eig-jordan）。若尔当标准形一般地给出这些项。如果$A = S J S^{-1}$，那么$A^m = S J^m S^{-1}$和$e^{tA} = S e^{tJ} S^{-1}$，论证与@thm:exp-diagonal中相同。分块对角矩阵的幂或指数，等于各块的幂或指数组成的分块对角矩阵。所以只需知道一个块$J_k(\lambda) = \lambda I + N$的情形，其中$N = N_k$。

矩阵$\lambda I$和$N$可交换，且矩阵$N^j$在位置$(i, i + j)$处的元素为1，其余元素为0，且满足$N^k = 0$。因此可以应用二项式定理，其求和在$k$项后终止。

::: proposition prop:jor-power (若尔当块的幂) {lean="none: this library has not stated it yet: the proof is the binomial theorem for the commuting matrices lambda I and N"}
对于$m \geq 0$，
$$ J_k(\lambda)^m = \sum_{j=0}^{k-1} \binom{m}{j} \lambda^{m-j} N^j . $$
所以$J_k(\lambda)^m$的$(i, i + j)$项是$\binom{m}{j} \lambda^{m-j}$，其中当$j > m$时$\binom{m}{j} = 0$，对角线以下的项都是$0$。
:::

例如，
$$ J_3(\lambda)^m = \begin{bmatrix} \lambda^m & m \lambda^{m-1} & \binom{m}{2} \lambda^{m-2} \\ 0 & \lambda^m & m \lambda^{m-1} \\ 0 & 0 & \lambda^m \end{bmatrix}. $$

::: theorem thm:jor-exp-block (若尔当块的指数) {lean="none: Mathlib has the matrix exponential, but not its value on a Jordan block"}
对于每一个实数 $t$，
$$ e^{t J_k(\lambda)} = e^{\lambda t} \sum_{j=0}^{k-1} \frac{t^j}{j!} N^j = e^{\lambda t} \begin{bmatrix} 1 & t & \frac{t^2}{2!} & \cdots & \frac{t^{k-1}}{(k-1)!} \\ & 1 & t & \ddots & \vdots \\ & & \ddots & \ddots & \frac{t^2}{2!} \\ & & & 1 & t \\ & & & & 1 \end{bmatrix}. $$
:::

::: proof
矩阵$t\lambda I$和$tN$可交换，因此$e^{t\lambda I + tN} = e^{t\lambda I} e^{tN}$（@pit:dyn-exp-sum）。第一个因子是$e^{\lambda t} I$。在$e^{tN}$的级数中，所有含$j \geq k$的项都是$0$，因为$N^k = 0$。剩下的部分是一个有限和。
:::

$e^{tJ}$主对角线以上第$j$条对角线上的每一个元素都是$t^j e^{\lambda t} / j!$。因此，程序$e^{tJ_k(\lambda)}$计算这些$k$个数，从最后一个开始，沿对角线复制它们。

::: algorithm alg:jor-exp-block (Jordan 分块的指数)
1. 设 $c_0 = e^{\lambda t}$
2. 对于$j = 1, \dots, k - 1$，设$c_j = c_{j-1} \cdot t / j$
3. 对于每一个$i \leq j'$，将$(i, j')$项设为$c_{j' - i}$，其余项设为$0$。
:::

```go file=examples/A2/jordan/jordan.go region=expblock
c := make([]float64, n) // c[k] = t^k e^(λt) / k!
c[0] = math.Exp(lambda * t)
for k := 1; k < n; k++ {
    c[k] = c[k-1] * t / float64(k)
}
e := make([][]float64, n)
for i := range n {
    e[i] = make([]float64, n)
    for j := i; j < n; j++ {
        e[i][j] = c[j-i]
    }
}
```

`examples/A2/jordan`的测试将结果与级数@eq:dyn-exp的部分和进行比较。@fig:jor-exp-entries绘制了$\lambda = -1$的项。每一项起初上升，因为因子$t^j$增大，随后下降至$0$，因为$e^{-t}$占优。

::: figure fig:jor-exp-entries {fig=a2-jor-exp-entries width=0.8}
$t^j e^{-t} / j!$的值为$e^{t J_4(-1)}$，对应$j = 0, 1, 2, 3$。$j$的项在$t = j$处取得最大值。四个量均趋近于$0$。
:::

::: example ex:jor-degenerate-node (退化节点)
对于$x' = J_2(\lambda) x$，即$x_1' = \lambda x_1 + x_2$和$x_2' = \lambda x_2$，该定理给出
$$ x(t) = e^{\lambda t} \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix} x(0), \qquad x_1(t) = e^{\lambda t} (x_1(0) + t\, x_2(0)), \quad x_2(t) = e^{\lambda t} x_2(0). $$
对于$\lambda < 0$，每个解都趋向于$0$，且每个不在$x_1$轴上的解都与该轴相切，切于该一条特征向量线。这是@fig:jor-degenerate-node的退化节点。一个具有重特征值$\lambda < 0$的对角化矩阵具有$e^{tA} = e^{\lambda t} I$，其解沿直线趋近。
:::

::: figure fig:jor-degenerate-node {fig=a2-jor-degenerate-node width=0.6}
$x' = J_2(-1)x$的解。存在一条特征向量线，即$x_1$轴。该轴上每条解都会旋转，并趋近于$0$，与该轴相切。
:::

$J^m$和$e^{tJ}$中的条目给出了每个矩阵的稳定性检验。A1仅对可对角化的矩阵证明了这一点（@prop:stability）。

::: corollary cor:jor-stability (每个矩阵的稳定性) {lean="none: the proof needs the exponential of a Jordan block and the Jordan form of A, and it is long"}
设$A$为实数或复数$n \times n$矩阵。

1. 系统$x' = Ax$稳定当且仅当$A$的每个特征值的实部为负。
2. 当$A$的每个特征值都满足$|\lambda| < 1$时，迭代$u_{k+1} = Au_k$稳定，而且也只有这时稳定。此时$A^m \to 0$。
:::

::: proof
把$A = S J S^{-1}$写在$\mathbb{C}$（@cor:jor-complex）上面。然后$e^{tA} \to 0$当且仅当$e^{tJ} \to 0$，且$A^m \to 0$当且仅当$J^m \to 0$。

第一部分：每个特征值都有 $\operatorname{Re} \lambda < 0$。矩阵 $e^{tJ}$的元素是 $0$或 $t^j e^{\lambda t} / j!$，其中 $|t^j e^{\lambda t}| = t^j e^{t \operatorname{Re} \lambda} \to 0$是 $t \to \infty$。因此 $e^{tA} \to 0$，且每个解 $e^{tA} x_0$趋于 $0$（@thm:linear-ode）。反之，设 $A v = \lambda v$满足 $v \neq 0$和 $\operatorname{Re} \lambda \geq 0$。则 $e^{\lambda t} v$是一个解，其具有 $|e^{\lambda t}| \geq 1$，因此它不趋于 $0$。若 $A$为实数而 $v$不是实数，则 $e^{\lambda t} v$的实部与虚部均为实数解，它们并不都趋于 $0$。

第二部分：令每个$|\lambda| < 1$。$J^m$的每一项是$0$或$\binom{m}{j} \lambda^{m-j}$，带有$j < n$，且$\binom{m}{j} |\lambda|^{m-j} \leq m^j |\lambda|^{m-j} \to 0$，因为比值小于$1$的几何级数胜过每个$m$的幂。所以$A^m \to 0$。反之，若$Av = \lambda v$带有$|\lambda| \geq 1$，则$u_m = \lambda^m v$不趋于$0$。
:::

约当标准型改变解的速度，而不改变极限。解衰减如 $t^{k-1} e^{t \operatorname{Re} \lambda}$，其中 $k$是最大块的尺寸，较大的块会使解在衰减前持续增长一段时间（@fig:jor-exp-entries）。对于一个特征值具有 $\operatorname{Re} \lambda = 0$时，尺寸为 $1$的块给出有界解，尺寸为 $2$或更大的块则使解增长如 $t^{k-1}$。

::: proposition prop:jor-det-exp (指数矩阵的行列式) {lean="none: Mathlib has the matrix exponential, but not the formula that its determinant is the exponential of the trace"}
对每个复$n \times n$矩阵$A$，都有$\det e^A = e^{\operatorname{tr} A}$。特别地，$e^A$可逆。
:::

::: proof
写出$A = S J S^{-1}$。然后$e^A = S e^J S^{-1}$，所以$\det e^A = \det e^J$。由@thm:jor-exp-block与$t = 1$，$e^J$是上三角矩阵，其对角线元素为$e^{\lambda_1}, \dots, e^{\lambda_n}$，其中$\lambda_i$是$A$的特征值及其重数。因此$\det e^J = e^{\lambda_1 + \dots + \lambda_n} = e^{\operatorname{tr} J} = e^{\operatorname{tr} A}$，因为相似矩阵具有相同的迹。
:::

## 实若尔特标准形

一个具有非实特征值的实矩阵，无法在@def:jor-form的意义下拥有实若尔当标准形，因为其形式包含非实数项。A1 对$2 \times 2$矩阵中的旋转-缩放块$C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix}$（@prop:eig-real-form）解决了这个问题。同样的思路适用于每个块。

::: definition def:jor-real-form (实若尔特块，实若尔特标准形) {lean="none: this library has only the real Jordan block, not the real Jordan form"}
设$a, b$为实数，且$b \neq 0$。令$C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix}$，并令$k \geq 1$。**实 Jordan 分块**$C_k(a, b)$是一个$2k \times 2k$矩阵：它的分块对角线有$k$个$C$，每个分块位置$(i, i+1)$处为$I_2$，其余位置为$0$。**实 Jordan 形**是一个分块对角矩阵，其分块为特征值$\lambda$是实数的 Jordan 分块$J_k(\lambda)$，以及实 Jordan 分块$C_k(a, b)$。
:::

::: theorem thm:jor-real (实若尔特标准形) {lean="none: Mathlib has no real Jordan form"}
每一个实平方矩阵$A$都可通过一个实可逆矩阵与一个实若尔当标准形相似。每一对复若尔当标准形中的块$J_k(a - bi)$和$J_k(a + bi)$在$A$中合并为一个块$C_k(a, b)$。
:::

::: proof
因为$A$是实矩阵，所以：$A - \lambda I$的一个链$v_1, \dots, v_k$经共轭后，成为$A - \bar\lambda I$的一个链$\bar{v}_1, \dots, \bar{v}_k$，并且$G_\lambda$经共轭后成为$G_{\bar\lambda}$。因此我们可以取一个 Jordan 基，使得$\bar \lambda$的链是$\lambda$的链的共轭，而实特征值对应的链由实向量组成。对满足$\lambda = a - bi$的一对，记$v_j = x_j + i y_j$。方程$A v_j = \lambda v_j + v_{j-1}$可分成实部和虚部：
$$ A x_j = a x_j + b y_j + x_{j-1}, \qquad A y_j = -b x_j + a y_j + y_{j-1}. $$
所以在向量$x_1, y_1, \dots, x_k, y_k$中，矩阵$A$的为$C_k(a, b)$。这些$2k$向量张成的复空间与两个链相同的复空间，因为$x_j = (v_j + \bar{v}_j)/2$和$y_j = (v_j - \bar{v}_j)/(2i)$。因此新列表仍是$\mathbb{C}^n$的一个基，且其向量是实的。一个在$\mathbb{C}$上线性无关的实向量列表，在$\mathbb{R}$上也线性无关，因此是$\mathbb{R}^n$的一个基。
:::

对于一个块 $C_k(a, b)$，方程 $x' = Ax$ 的解结合了螺旋线 @prop:dyn-rotation 与因子 $t^j$。@fig:jor-real-blocks 展示了情况 $k = 2$。

::: figure fig:jor-real-blocks {fig=a2-jor-real-blocks panels=2 width=1.0}
左：实乔丹块的模式，对角线上有两个旋转变换-缩放块$C_2(a, b)$，其上方是$C$和$I_2$。右：方程$x' = C_2(-0.3, 2)\,x$在初始条件$x(0) = e_3$下的解的前两个坐标。因子$t e^{-0.3 t}$使螺旋先增长，然后收缩至$0$。
:::

::: check chk:jor-functions
计算 $J_2(\lambda)^{10}$ 和 $e^{t J_2(0)}$。$x' = J_2(0) x$ 是否稳定？其解是否有界？
:::
