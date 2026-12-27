---
title: 鞍结点定理
---

N4的鞍结分岔是平衡点出现与消失的典型方式：两个平衡点相互靠近，相遇后消失。对于映射而言，这一现象称为**折叠分岔**：函数$f_\mu$的图像与对角线相切，接触之后又脱离（@fig:bif-fold-map）。本节将证明映射的判据，计算两个不动点的乘子，并说明该判据在高维情况下的应用。

## 映射的检验

::: theorem thm:bif-saddle-node (映射的鞍结点定理)
设$f(x, \mu)$是区间的$C^2$映射族，其中
$$ f(0, 0) = 0 , \qquad f_x(0, 0) = 1 , \qquad f_{xx}(0, 0) \ne 0 , \qquad f_\mu(0, 0) \ne 0 . $$ {#eq:bif-fold-test}
则存在$\varepsilon, \delta > 0$以及$(-\delta, \delta)$上的$C^2$函数$\rho$，满足
$$ \rho(0) = 0 , \qquad \rho'(0) = 0 , \qquad \rho''(0) = -\frac{f_{xx}(0, 0)}{f_\mu(0, 0)} , $$ {#eq:bif-fold-curve}
使得对于$|x| < \delta$和$|\mu| < \varepsilon$，点$x$是$f_\mu$的不动点当且仅当$\mu = \rho(x)$。在$\mu = 0$的一侧，映射$f_\mu$在$0$附近有两个不动点，而在另一侧则没有不动点。不动点$x$的乘数是
$$ f_x(x, \rho(x)) = 1 + f_{xx}(0, 0) \, x + o(x) , $$ {#eq:bif-fold-multipliers}
对于较小的$x \ne 0$，两个不动点中有一个吸引，另一个排斥。
:::

::: proof
$f_\mu$的不动点是$G(x, \mu) = f(x, \mu) - x$的零点。这里有$G(0, 0) = 0$、$G_x(0, 0) = 0$、$G_{xx}(0, 0) = f_{xx}(0, 0) \ne 0$和$G_\mu(0, 0) = f_\mu(0, 0) \ne 0$。这些正是@prop:foe-saddle-node的条件，针对方程$y' = f(r, y)$，其中$f(r, y) = G(y, r)$、$r = \mu$、$y = x$。其证明用@thm:bder-implicit-function解出$G = 0$中的$\mu = \rho(x)$；由$G$是$C^2$的可知其成立，然后对$G(x, \rho(x)) = 0$求两次导数得到@eq:bif-fold-curve。由于$\rho''(0) \ne 0$，函数$\rho$在$0$处有严格极值。若为极小值，则对较小的$\mu > 0$，$\rho(x) = \mu$在$0$附近有两个解，而对$\mu < 0$无解；若为极大值，则情况相反。

对于乘子，$f_x$是$C^1$的，故$f_x(x, \mu) = 1 + f_{xx}(0, 0)x + f_{x\mu}(0, 0)\mu + o(|x| + |\mu|)$。在曲线$\mu = \rho(x) = O(x^2)$上，可得@eq:bif-fold-multipliers。对于较小的$x \ne 0$，乘数在$0$的一侧位于$(0, 1)$内，在另一侧超过$1$。由@thm:orb-attracting和@prop:orb-repelling，第一个不动点吸引，第二个排斥。
:::

流版本就是@prop:foe-saddle-node本身，只需用$f_x(0, 0) = 0$代替$f_x(0, 0) = 1$：于是仍有$\rho''(0) = -f_{xx}/f_\mu$，两个平衡点的特征值为$f_{xx}(0, 0) \, x + o(x)$，符号相反。在模型$x' = \mu - x^2$中，@fig:bif-opening的(a)情形下，该曲线恰好是$\rho(x) = x^2$。

::: example ex:bif-exp-fold ($x \mapsto \mu e^x$的折叠)
设 $f(x, \mu) = \mu e^x$ 对于 $\mu > 0$。一个不动点满足 $\mu e^x = x$，即 $\mu = x e^{-x}$。因此，不动点的曲线是函数 $\rho(x) = x e^{-x}$ 的图像，覆盖整条直线，而不仅限于折叠点附近。其导数 $(1 - x)e^{-x}$ 在 $x = 1$ 处为零，其中 $\mu = 1/e$。在 $(1, 1/e)$ 处有 $f = 1$、$f_x = \mu e^x = 1$、$f_{xx} = 1$ 和 $f_\mu = e^x = e$。所以，在将点移动到 $(1, 1/e)$ 后，@eq:bif-fold-test 成立，且 @eq:bif-fold-curve 预测 $\rho''(1) = -1/e$。事实上，$\rho''(x) = (x - 2)e^{-x}$ 在 $x = 1$ 处给出 $-1/e$。

当$0 < \mu < 1/e$时，有两个不动点$x_- < 1 < x_+$；当$\mu > 1/e$时，无不动点。在不动点处，乘数为$\mu e^x = x$，因此这里@eq:bif-fold-multipliers精确成立：因为$0 < x_- < 1$，$x_-$吸引，而$x_+$排斥。当$\mu = 0.3$时，不动点为$x_- = 0.4894$和$x_+ = 1.7813$。当$\mu > 1/e$时，图像位于对角线上方，每条轨道都递增趋于$\infty$（@fig:bif-fold-map）。
:::

::: figure fig:bif-fold-map {fig=n10-bif-fold-map width=0.62}
$x \mapsto \mu e^x$与对角线的图像：$\mu = 0.3$时（两个不动点，吸引点为实线，排斥点为空心），$\mu = 1/e$时（在$x = 1$处相切），$\mu = 0.39$时（无不动点）。$\mu = 0.39$时，$0$的轨道的蛛网图缓慢穿过$x = 1$附近的间隙，在$[0.5, 1.5]$中经过$11$步。
:::

对于$\mu$，略微越过折叠后，轨道仍缓慢穿过图像与对角线之间的狭窄间隙。$(1, 1/e)$附近取$x = 1 + u$和$\mu = 1/e + \nu$。则$f(x) - x = e\nu + \frac12 u^2 + O(|\nu u| + |u|^3)$，所以每步将$u$移动约$e\nu + \frac12 u^2$。流$u' = e\nu + \frac12 u^2$穿过整条线所需的时间为
$$ \int_{-\infty}^{\infty} \frac{du}{e\nu + \frac12 u^2} = \pi \sqrt{\frac{2}{e\nu}} , $$
它随$\nu \to 0$按$\nu^{-1/2}$增长。对于$\mu = 0.39$，$0$的轨道在$[0.5, 1.5]$中停留$11$步，而流需要时间$11.1$才能穿过$[-\frac12, \frac12]$。同样的平方根也出现在@prop:bif-snic-period的周期中。

## 高维情形

设 $f(x, \mu)$ 是 $\mathbb{R}^n$ 的一族映射，具有 $f_0$ 的一个固定点 $0$，该点处 $D_x f_0(0)$ 有一个简单的特征值 $1$，且无其他特征值位于单位圆上。此时折叠发生在特征向量方向上，其他方向仅表现为吸引或排斥。为使这一结论精确，需将参数作为变量加入。映射 $F(x, \mu) = (f(x, \mu), \mu)$ 的 $\mathbb{R}^{n + 1}$ 有一个固定点 $(0, 0)$，其在该点的导数具有特征值 $1$，其中一次沿特征向量方向，另一次沿 $\mu$ 方向。根据中心流形定理（@thm:stm-center-manifold，附注指出该定理对映射成立），存在一个通过 $(0, 0)$ 的局部不变曲面，其维数为 $2$，且该曲面在这些方向上与之相切。在该曲面上，$\mu$ 沿轨道保持不变，因此构成一族曲线，每条对应一个 $\mu$，而 $F$ 在这些曲面上限制为一维族 $x_c \mapsto g(x_c, \mu)$。所有接近 $0$ 的固定点均位于中心流形上，因为所有接近 $0$ 的有界轨道均满足 [@kuznetsov2004, 第5.1节]。因此，@thm:bif-saddle-node 作用于 $g$ 可描述 $f_\mu$ 在 $0$ 附近的所有固定点。$g$ 的导数由 $f$ 的导数通过 @eq:stm-center-equation 的幂级数方法，应用于映射的不变性方程得到。

::: example ex:bif-henon-fold (Hénon映射的折叠)
对于Hénon映射$(x, y) \mapsto (1 - ax^2 + y, \, bx)$，其中$0 < b < 1$，不动点满足$y = bx$和$ax^2 + (1 - b)x - 1 = 0$。当$a \ne 0$时，若$(1 - b)^2 + 4a \ge 0$，则根为实数，因此当$a > a_0 = -(1 - b)^2/4$时有两个不动点，其中$a \ne 0$，而当$a < a_0$时无不动点。在$a = a_0$处，重根为$x_0 = 2/(1 - b)$，雅可比矩阵
$$ \begin{pmatrix} -2ax & 1 \\ b & 0 \end{pmatrix} $$
的特征多项式为$\lambda^2 + 2ax\lambda - b$。在$(x_0, a_0)$处，它为$\lambda^2 - (1 - b)\lambda - b = (\lambda - 1)(\lambda + b)$。因此乘子为$1$和$-b$，折叠沿$1$的特征向量发生，而$-b$方向收缩。当$b = 0.3$时，折叠在$a_0 = -0.1225$处。
:::

::: check chk:bif-saddle-node
1. 证明$x \mapsto x + \mu - x^2$在$(0, 0)$处满足@eq:bif-fold-test，并精确求出$\rho$。
2. 对于$x \mapsto \mu e^x$与$\mu = 0.2$，哪个不动点吸引？它的乘子是多少？
3. @thm:bif-saddle-node为何在$x \mapsto \mu x(1 - x)$于$(0, 1)$处失效？
:::
