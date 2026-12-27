---
title: 辛矩阵
---

映射$T_K$（@eq:apm-standard）的导数是
$$ DT_K(\theta, r) = \begin{pmatrix} 1 + K\cos\theta & 1 \\ K\cos\theta & 1 \end{pmatrix} , \qquad \det DT_K = 1 , \qquad \operatorname{tr} DT_K = 2 + K\cos\theta . $$ {#eq:apm-jacobian}
行列式是固定的，但迹随点变化。在不动点处，迹决定附近轨道如何运动。

::: proposition prop:apm-standard-fixed (标准映射的不动点)
设$0 < K < 2\pi$。在环面$\mathbb{S} \times \mathbb{S}$上，映射$T_K$恰有两个不动点：$(0, 0)$和$(\pi, 0)$。$DT_K$在这两处的迹分别是$2 + K$和$2 - K$。
:::

::: proof
不动点需要$r + K\sin\theta \equiv r$和$\theta + r + K\sin\theta \equiv \theta$模$2\pi$成立。第二条与第一条合起来得$r \equiv 0$，于是$K\sin\theta$是$2\pi$的倍数。由于$|K\sin\theta| < 2\pi$，这意味着$\sin\theta = 0$。由@eq:apm-jacobian取$\cos 0 = 1$和$\cos\pi = -1$即得这些迹。
:::

@fig:apm-trace展示了三个行列式为$1$的线性映射的轨道，它们就是这里的这些导数。

::: figure fig:apm-trace {fig=n10-apm-trace panels=3 width=1.0}
$M = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$、$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ 和 $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ 的轨道：$T_K$ 在 $(\pi, 0)$ 处对 $K = 1$ 的导数，对 $K = 0$ 在任意点的导数，以及在 $(0, 0)$ 处对 $K = 1$ 的导数。（a）轨道在椭圆 $x^2 - xy + y^2 = c$ 上跳动，每六步转一圈。（b）轨道沿直线 $y = c$ 移动。（c）轨道沿双曲线 $x^2 - xy - y^2 = c$ 运动，沿一个特征向量前进，沿另一个特征向量后退。
:::

::: definition def:apm-symplectic-matrix (辛矩阵)
一个实矩阵$2m \times 2m$$M$称为**辛矩阵**，如果$M^{\mathsf T} J M = J$，即对所有$\mathbf{u}$和$\mathbf{w}$都有$\omega(M\mathbf{u}, M\mathbf{w}) = \omega(\mathbf{u}, \mathbf{w})$。
:::

辛矩阵构成A2的[辛群]{.idx}：若$M$和$N$保持$\omega$，则$MN$和$M^{-1}$也保持该形式。由@thm:form-symplectic-basis，每个非退化交错形式都有一个基，使其矩阵为$J$，所以该条件不依赖于$\omega$的选择（至多相差一个基变换）。@lem:apm-flow-omega说哈密顿流的导数是辛的。

在平面中，这个条件就是行列式。对$2 \times 2$矩阵$M$，矩阵$M^{\mathsf T} J M$是反对称的，其第$1$行第$2$列的元素为$\omega(M\mathbf{e}_1, M\mathbf{e}_2) = \det M$。所以$M^{\mathsf T} J M = (\det M) J$，而$M$是辛矩阵当且仅当$\det M = 1$。平面上的映射保持面积，当且仅当它在每一点的导数都是辛的。在维数$2m \ge 4$时，这个条件比$\det M = 1$更强：它说的是@eq:apm-omega中$m$个带符号面积之和保持不变。

::: theorem thm:apm-eigenvalues (辛矩阵的特征值)
设$M$为一个辛$2m \times 2m$矩阵。

1. 由$\det M = \pm 1$和$M^{-1} = J^{-1} M^{\mathsf T} J$，所以$M^{-1}$与$M^{\mathsf T}$相似。
2. 如果$\lambda$是$M$的特征值，那么$1/\lambda$、$\bar\lambda$和$1/\bar\lambda$也是其特征值，且具有相同的重数。
3. 当$m = 1$时，特征值是$\lambda^2 - t\lambda + 1$的根，其中$t = \operatorname{tr} M$，它们的乘积为$1$。
:::

::: proof
当$m = 1$时：$2 \times 2$矩阵的特征多项式是$\lambda^2 - t\lambda + \det M$，且$\det M = 1$。特征值$\lambda_1, \lambda_2$满足$\lambda_1 \lambda_2 = 1$；由于系数为实数，它们要么是实数，要么是一对共轭复数。当$m \ge 2$时，见@exr:apm-eigenvalues-proof。
:::

事实上对每个$m$，$\det M$都等于$1$[@arnold1989]；我们不需要这个事实。

::: definition def:apm-elliptic (椭圆、抛物线和双曲型不动点)
设$\mathbf{p}$是保面积映射$f$的不动点，并设$t = \operatorname{tr} Df(\mathbf{p})$。若$|t| < 2$，则点$\mathbf{p}$是**椭圆型不动点**；若$|t| = 2$，则是抛物型不动点；若$|t| > 2$，则是双曲型不动点。周期为$n$的周期点具有$f^n$的不动点的类型。
:::

这些名称来源于线性映射$M = Df(\mathbf{p})$的不变曲线，如@fig:apm-trace所示。

::: proposition prop:apm-trace (迹决定类型)
设$M$为一个实$2 \times 2$矩阵，具有$\det M = 1$和$t = \operatorname{tr} M$。二次型$Q(\mathbf{x}) = \omega(\mathbf{x}, M\mathbf{x})$满足$Q(M\mathbf{x}) = Q(\mathbf{x})$，其判别式为$t^2 - 4$。

1. 若$|t| < 2$，特征值为$e^{\pm i\beta}$，其中$\cos\beta = t/2$且$0 < \beta < \pi$。$Q$是定号的，轨道位于椭圆$Q = c$上。
2. 若$|t| = 2$，唯一的特征值是$t/2 = \pm 1$，且$Q$在相差符号的意义下是线性形式的平方，或者$0$。
3. 若$|t| > 2$，特征值是实数$\lambda$和$1/\lambda$，其中$|\lambda| > 1$。$Q$是不定的，轨道位于双曲线$Q = c$上。
:::

::: proof
对于$2 \times 2$矩阵，$\omega(M\mathbf{u}, M\mathbf{w}) = \det M \, \omega(\mathbf{u}, \mathbf{w}) = \omega(\mathbf{u}, \mathbf{w})$。所以$Q(M\mathbf{x}) = \omega(M\mathbf{x}, M(M\mathbf{x})) = \omega(\mathbf{x}, M\mathbf{x}) = Q(\mathbf{x})$。令$M = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$，则$Q(x, y) = c x^2 + (d - a) xy - b y^2$，其判别式为$(d - a)^2 + 4bc = (a + d)^2 - 4(ad - bc) = t^2 - 4$。判别式为负的二次型是定号的，判别式为正的二次型是两个独立线性形式的乘积，判别式为$0$的是$\pm$平方或$0$。特征值来自@thm:apm-eigenvalues的第3部分。
:::

对于三个矩阵@fig:apm-trace，$Q$是$-(x^2 - xy + y^2)$、$-y^2$和$x^2 - xy - y^2$。第一个矩阵有$t = 1$和$\beta = \pi/3$，因此需要六步才能完成一次转动。第三个矩阵的特征值是$(3 \pm \sqrt5)/2$。保面积映射的双曲不动点在@def:hgr-hyperbolic-fixed-point的意义下总是鞍点，绝不会是汇点或源点。当$t < -2$时，特征值为负，靠近该点的轨道会左右翻转。

::: pitfall pit:apm-linear-type
类型是对导数的一个论断。依据@thm:hgr-hartman-grobman，双曲点对于$f$来说仍是鞍点。椭圆点对于$Df(\mathbf{p})$来说是中心，但高阶项可能使$f$的轨道逐渐偏离。@sec:apm-recurrence会再回到这一点。
:::

::: check chk:apm-symplectic
1. $\begin{pmatrix} 3 & 2 \\ 4 & 3 \end{pmatrix}$是辛的吗？它的类型是什么？
2. 证明：辛$2 \times 2$矩阵若满足$t = 0$，则满足$M^4 = I$。
3. 证明$J$本身是辛矩阵，并求它在$m = 1$时的特征值。
:::
