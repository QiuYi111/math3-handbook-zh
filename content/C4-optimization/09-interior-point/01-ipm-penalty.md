---
title: 二次惩罚法
---

考虑只含等式约束的问题@eq:kkt-problem：在约束$h(x) = 0$下最小化$f(x)$，其中$h = (h_1, \dots, h_p)$把$\mathbb{R}^n$映射到$\mathbb{R}^p$。罚函数法去掉约束，改为对违反约束收费。

::: definition def:ipm-quadratic-penalty (二次惩罚函数)
对于$\rho > 0$，该问题的二次罚函数为
$$ P_\rho(x) = f(x) + \frac{\rho}{2} \lVert h(x) \rVert^2 . $$ {#eq:ipm-penalty}
**二次罚函数法**在$\rho$递增的取值序列上最小化$P_\rho$，每次都从上一次的最小点出发。不等式约束$g_i(x) \le 0$加上一项$\frac{\rho}{2} \max(0, g_i(x))^2$。
:::

::: lean def:ipm-quadratic-penalty
:::

::: algorithm alg:ipm-penalty (二次惩罚法) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
输入：$f$和$h$及其导数，起始点$x_0$，初始罚参数$\rho_0 > 0$，增长因子$\kappa > 1$，循环次数$N$。
1. 设定$x = x_0$和$\rho = \rho_0$
2. 对于$k = 0, 1, \dots, N - 1$：
3. | 从$x$出发，用阻尼牛顿法（@alg:qnwt-damped-newton）最小化$P_\rho$，并把最小值点赋给$x$
4. | 赋$\nu = \rho \, h(x)$，作为乘子的估计
5. | 赋$\rho = \kappa \rho$
6. 返回 $x$ 和 $\nu$
:::

取$f(x, y) = x^2 + y^2$和$h(x, y) = x + y - 1$。解为$(\frac12, \frac12)$；在该点，拉格朗日条件$2x + \nu = 0$给出乘子$\nu^* = -1$。由对称性，$P_\rho$的最小值点满足$x = y$，而$2x + \rho (2x - 1) = 0$给出$x_\rho = y_\rho = \rho / (2 + 2\rho)$。当$\rho = 1$、$10$、$100$、$1000$时，这分别是$0.25$、$0.4545$、$0.4950$、$0.4995$，且每次最小化只需一步牛顿法，因为$P_\rho$是二次函数（`TestPenaltyExample`）。估计值$\rho \, h(x_\rho) = -\rho / (1 + \rho)$趋于$\nu^* = -1$。@fig:ipm-penalty画出了等值线。

::: figure fig:ipm-penalty {fig=c4-ipm-penalty width=1}
在约束$x + y = 1$下，惩罚函数$x^2 + y^2$的等值线$P_\rho = \min P_\rho + d$，分别取$d = 0.02$、$0.08$、$0.2$，对应$\rho = 1$、$10$、$100$。黑点是极小值点$x_\rho = y_\rho = \rho/(2 + 2\rho)$，空心点是灰色线上的解$(\frac12, \frac12)$。海森矩阵垂直于该方向的线方向的特征值为$2 + 2\rho$，沿该方向的顺线方向的特征值为$2$，因此$\rho$变大时椭圆越来越扁。
:::

## 收敛

::: theorem thm:ipm-penalty-convergence (罚函数法的收敛性) {lean="none: Mathlib has no convergence results for penalty methods, and the proof of all three parts is long"}
设$f$和$h$连续，设$x^*$是$f$在集合$\{ h = 0 \}$上的全局最小值点。设$0 < \rho_0 < \rho_1 < \dots$满足$\rho_k \to \infty$，设$x_k$是$P_{\rho_k}$的全局最小值点。
1. $P_{\rho_k}(x_k)$和$f(x_k)$随$k$增大而增大，最多为$f(x^*)$，而$\lVert h(x_k) \rVert$减小。
2. $(x_k)$的每一个极限点都是$f$在$\{ h = 0 \}$上的全局最小值点。
:::

证明分三步，@exr:ipm-penalty-convergence-proof要求补充细节。

1. 在$P_{\rho_k}$和$P_{\rho_{k+1}}$中比较$x_k$和$x_{k+1}$，并把两个不等式相加。除上界外，这就得到第1部分。
2. 由于$h(x^*) = 0$，我们有$f(x_k) + \frac{\rho_k}{2} \lVert h(x_k) \rVert^2 \le P_{\rho_k}(x^*) = f(x^*)$。
3. 沿子列$x_k \to \bar x$，第2步给出$\lVert h(x_k) \rVert^2 \le 2 (f(x^*) - f(x_k)) / \rho_k \to 0$，所以$h(\bar x) = 0$，且$f(\bar x) \le f(x^*)$。

实际上，$x_k$是一个驻点，而不是全局最小值点。@alg:ipm-penalty第4步的估计则给出乘子。

::: proposition prop:ipm-penalty-multiplier (罚项估计了乘子) {lean="none: the limit of the multipliers needs a long argument with the rank of the Jacobian matrix"}
设$f$和$h$属于$C^1$类，$h$的雅可比矩阵记为$J(x)$。设$\rho_k \to \infty$，$\nabla P_{\rho_k}(x_k) = 0$，$x_k \to \bar x$，其中$J(\bar x)$的秩为$p$。则$\nu_k = \rho_k h(x_k)$收敛到向量$\nu^*$，且
$$ h(\bar x) = 0 , \qquad \nabla f(\bar x) + J(\bar x)^{\mathsf T} \nu^* = 0 . $$
:::

::: proof
对@eq:ipm-penalty求梯度得到$\nabla f(x_k) + J(x_k)^{\mathsf T} \nu_k = 0$。矩阵$J(\bar x) J(\bar x)^{\mathsf T}$可逆，由连续性，对大的$k$，矩阵$J(x_k) J(x_k)^{\mathsf T}$也可逆。左乘$J(x_k)$并求解：
$$ \nu_k = - \big( J(x_k) J(x_k)^{\mathsf T} \big)^{-1} J(x_k) \nabla f(x_k) \to - \big( J(\bar x) J(\bar x)^{\mathsf T} \big)^{-1} J(\bar x) \nabla f(\bar x) = \nu^* . $$
梯度方程的极限是 $\nabla f(\bar x) + J(\bar x)^{\mathsf T} \nu^* = 0$。由于 $(\nu_k)$有界，因此 $h(x_k) = \nu_k / \rho_k \to 0$。
:::

所以$\bar x$以乘子$\nu^*$满足条件@eq:kkt-conditions，且$h(x_k)$约为$\nu^* / \rho_k$。要让约束满足到容差$\varepsilon$，该方法的$\rho$需要达到$\lVert \nu^* \rVert / \varepsilon$的量级。大的$\rho$是有代价的。

::: proposition prop:ipm-penalty-conditioning (大的惩罚会导致不良的条件数。) {lean="none: the eigenvalue bounds need spectral theory of symmetric matrices in a form that is long to use"}
设$H$为一个对称$n \times n$矩阵，设$J$为一个秩为$p < n$的$p \times n$矩阵，其最小奇异值为$s_p > 0$，且设$\rho > 0$。设$\lambda_1 \ge \dots \ge \lambda_n$为$H + \rho J^{\mathsf T} J$的特征值。则$\lambda_p \ge \rho s_p^2 - \lVert H \rVert$，且$\lambda_{p+1}, \dots, \lambda_n$位于$[-\lVert H \rVert, \lVert H \rVert]$内。
:::

::: proof
设$R(v)$为$H + \rho J^{\mathsf T} J$的瑞利商。在$J$的行空间上，其维数为$p$，有$\lVert Jv \rVert \ge s_p \lVert v \rVert$，因此$R(v) \ge -\lVert H \rVert + \rho s_p^2$。在$J$的零空间上，其维数为$n - p$，有$R(v) = v^{\mathsf T} H v / \lVert v \rVert^2 \le \lVert H \rVert$。柯朗–菲舍尔定理（@thm:man-courant-fischer）将这两个界转化为$\lambda_p \ge \rho s_p^2 - \lVert H \rVert$和$\lambda_{p+1} \le \lVert H \rVert$。最后$\lambda_n \ge -\lVert H \rVert$，因为$\rho J^{\mathsf T} J$是半正定的。
:::

$P_\rho$的海森矩阵是$\nabla^2 f + \sum_j \rho h_j \nabla^2 h_j + \rho J^{\mathsf T} J$。它的前两项构成拉格朗日函数在$\nu = \rho h$处的海森矩阵，该项由@prop:ipm-penalty-multiplier控制。因此，$p$个特征值按$\rho$的量级增长，其余特征值有界，条件数至少按$\rho$的量级增长。在示例中，特征值为$2 + 2\rho$和$2$。牛顿法是仿射不变的（@prop:qnwt-affine-invariance），因此不会因条件数大而变慢，但每个牛顿线性方程组会损失约$\log_{10} \rho$位十进制数字。梯度下降法的速度会因因子$\rho$而变慢。

## 精确罚函数

一个非光滑罚函数避免了大的$\rho$。

::: definition def:ipm-exact-penalty (惩罚函数$\ell_1$)
@eq:kkt-problem的$\ell_1$罚函数是
$$ f(x) + \rho \Big( \sum_{j=1}^p \lvert h_j(x) \rvert + \sum_{i=1}^m \max(0, g_i(x)) \Big) . $$
这是一个**精确罚函数**：由@prop:ipm-exact-penalty，一个有限的$\rho$使该问题的解成为它的极小点。
:::

::: lean def:ipm-exact-penalty
:::

::: proposition prop:ipm-exact-penalty (有限的罚参数是精确的)
设$f$是凸的，设$h(x) = Ax - b$，且设$x^*$最小化拉格朗日函数$f + \langle \nu^*, h \rangle$且$h(x^*) = 0$。若$\rho \ge \lVert \nu^* \rVert_\infty$，则$x^*$最小化$f + \rho \lVert h \rVert_1$。若$\rho > \lVert \nu^* \rVert_\infty$，则$f + \rho \lVert h \rVert_1$的每个极小点都可行，因此它解决该问题。
:::

::: proof
对每个$x$，$f(x) + \langle \nu^*, h(x) \rangle \ge f(x^*)$，且$\lvert \langle \nu^*, h(x) \rangle \rvert \le \lVert \nu^* \rVert_\infty \lVert h(x) \rVert_1$。所以
$$ f(x) + \rho \lVert h(x) \rVert_1 \ge f(x^*) + (\rho - \lVert \nu^* \rVert_\infty) \lVert h(x) \rVert_1 \ge f(x^*) . $$
若$\rho > \lVert \nu^* \rVert_\infty$且$h(x) \ne 0$，则中间项大于$f(x^*)$，所以$x$不是极小点。
:::

::: lean prop:ipm-exact-penalty
:::

在例子中$\nu^* = -1$。当$\rho < 1$时，$x^2 + y^2 + \rho \lvert x + y - 1 \rvert$的极小点是$(\frac\rho2, \frac\rho2)$；当$\rho \ge 1$时，极小点是解$(\frac12, \frac12)$。代价是在解处有一个折角，牛顿法在此不适用。下一节保留光滑罚项，并加入证明中的乘子项。

::: check chk:ipm-penalty
最小化$x^2$，约束为$x = 1$。求$\nu^*$。分别求$x^2 + \rho \lvert x - 1 \rvert$在$\rho = 1$时和在$\rho = 3$时的极小点，并与@prop:ipm-exact-penalty比较。
:::
