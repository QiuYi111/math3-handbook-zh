---
title: 线搜索
---

步骤$1/L$的@sec:gdes-convex需要常数$L$，这个常数很少为人所知，它描述了最不利的情况。线搜索从射线$x_k - t \nabla f(x_k)$上的值$f$中选择步长$t_k$。本节讨论二次函数上的精确线搜索以及满足Armijo条件的回退法，如N2中的@alg:gradient-descent所述。

## 精确线搜索

设$A$为对称正定矩阵，且$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$成立。在点$x$处，梯度为$g = Ax - b \ne 0$，函数沿射线的方向在$t$上呈抛物线形状：
$$ f(x - t g) = f(x) - t \, g^{\mathsf T} g + \frac{t^2}{2} \, g^{\mathsf T} A g . $$
它的最小值出现在
$$ t = \frac{g^{\mathsf T} g}{g^{\mathsf T} A g} . $$ {#eq:gdes-exact-step}
这是带有精确线搜索的梯度下降法。该包中的函数`Exact`计算步长：

```go file=examples/C4/gradient/gradient.go region=exact
t := gg / convex.Dot(g, mulVec(q.A, g)) // the minimum of the parabola t ↦ f(x − t g)
```

::: proposition prop:gdes-exact-line-search (精确线搜索的速率) {lean="none: the proof needs the Kantorovich inequality, which Mathlib does not have"}
设$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$中$A$为对称正定矩阵，$\mu$和$L$分别为$A$的最小和最大特征值，且$\kappa = L/\mu$。步长为@eq:gdes-exact-step的梯度下降法满足
$$ f(x_{k+1}) - f^* \le \Big( \frac{\kappa - 1}{\kappa + 1} \Big)^2 \big( f(x_k) - f^* \big) . $$
:::

::: proof
最小化器是 $x^* = A^{-1} b$。由 @prop:itm-quadratic、$f(x) - f^* = \frac12 \lVert x - x^* \rVert_A^2$ 和 $\nabla f(x) = -r(x)$ 及残差 $r(x) = b - Ax$ 可得。因此，步骤 $x_{k+1} = x_k + t_k r_k$ 与 $t_k = r_k^{\mathsf T} r_k / r_k^{\mathsf T} A r_k$ 构成在 C1（@def:itm-steepest-descent）中的最陡下降步。由 @thm:itm-descent-rate 知，误差 $e_k = x^* - x_k$ 满足 $\lVert e_{k+1} \rVert_A \le \frac{\kappa - 1}{\kappa + 1} \lVert e_k \rVert_A$。将其平方并乘以 $\frac12$。
:::

该界限无法进一步改进：在从 $(\kappa, 1)$ 到 @eq:gdes-valley 的山谷中，每一步都将 $f$ 乘以命题中的因子（@exr:gdes-exact-worst）。对于 $\kappa = 10$，所有步骤均为 $2/11$，$f$ 每步减少 $\frac{81}{121}$，经过 $28$ 步后，其值低于 $10^{-3}$（`TestExactZigzag`）。这就是 @fig:gdes-opening 的锯齿状变化。

该步长是最佳固定步长 $2/(\mu + L)$ 与 @prop:gdes-optimal-step 的比值，从 $(10, 1)$ 开始，两者给出相同的迭代结果。精确线搜索既不需要 $\mu$ 也不需要 $L$，但对于非二次函数，沿射线方向的最小值没有公式表达，必须仔细搜索，这需要大量计算 $f$ 的值。实际方法接受任何能使 $f$ 足够降低的步长。

## Armijo条件

::: definition def:gdes-armijo (Armijo条件)
设$d$为$f$在$x$（@def:gdes-descent-direction）处的下降方向（$c \in (0, 1)$）。当步长$t > 0$满足**阿耳米约条件**时，
$$ f(x + t d) \le f(x) + c \, t \, \langle \nabla f(x), d \rangle . $$ {#eq:gdes-armijo}
对于方向$d = -g$与$g = \nabla f(x)$，条件是$f(x - t g) \le f(x) - c \, t \lVert g \rVert^2$。
:::

::: lean def:gdes-armijo
:::

这个条件也称为充分下降条件。取$\varphi(t) = f(x + t d)$，它要求$\varphi$的图像位于过点$(0, \varphi(0))$、斜率为$c \varphi'(0)$的直线下方，该直线比切线平缓。由于$\varphi(t) = \varphi(0) + t \varphi'(0) + o(t)$和$\varphi'(0) < c \varphi'(0)$，这对所有足够小的$t > 0$都成立。@fig:gdes-armijo展示了这一情形。

**线搜索**是一种规则，它根据沿射线方向上$f$（有时还有$\nabla f$）的取值来选取步长$t_k$。最简单的规则是先试一个步长，然后不断缩短它，直到 Armijo 条件成立。

::: algorithm alg:gdes-backtracking (回溯线搜索) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
输入：$f$及其梯度，一个满足$g = \nabla f(x) \ne 0$的点$x$，一个试探步长$t_0 > 0$，一个因子$\beta \in (0, 1)$和一个常数$c \in (0, 1)$。
1. 设 $t = t_0$
2. 当$f(x - t g) > f(x) - c \, t \lVert g \rVert^2$时：
3. | 令$t = \beta t$
4. 返回 $t$ 和新点 $x - t g$
:::

带回溯的梯度下降在每个迭代点运行该算法，且都从同一个$t_0$出发。在$\beta = \frac12$下，这是 N2 的@alg:gradient-descent，这提示$c = 10^{-4}$。该软件包中的函数`Backtracking`遵循此算法：

```go file=examples/C4/gradient/gradient.go region=backtracking
t := t0
for {
    for i := range x {
        y[i] = x[i] - t*g[i]
    }
    if p.F(y) <= fx-c*t*gg { // the Armijo condition
        break
    }
    t *= beta // the step was too long: shrink it
}
```

::: figure fig:gdes-armijo {fig=c4-gdes-armijo width=0.8}
在谷底$\frac12 (x^2 + 10 y^2)$处满足Armijo条件$(10, 1)$，其中$g = (10, 10)$。曲线为$\varphi(t) = f(x - t g) = 55 - 200 t + 550 t^2$。细实线是切线$55 - 200 t$，虚线是针对$c = \frac12$的Armijo线$55 - 100 t$。被接受的步长构成区间$[0, \frac{2}{11}]$。从$t_0 = 1$开始反向搜索，以$\beta = \frac12$为步长，拒绝$1$、$\frac12$和$\frac14$，并接受$\frac18$。
:::

## 步骤并不太短

单靠Armijo条件会导致步长过小。回溯法可以避免这种情况，因为它只有在失败后才缩小步长，而失败说明该步长已经过大。

::: proposition prop:gdes-armijo-step-bound (回溯法寻找一个足够长的步长)
设$f$为L-光滑，$g = \nabla f(x) \ne 0$且$c \in (0, 1)$。

1. 对任意满足$0 < t \le 2(1 - c)/L$的步长$t$，当方向为$d = -g$时都满足 Armijo 条件。
2. @alg:gdes-backtracking经过有限次缩短后停止，返回的步长$t$满足
$$ t \ge \min \Big( t_0 , \frac{2 \beta (1 - c)}{L} \Big) . $$
对于$c = \frac12$的界限是$t \ge \min(t_0, \beta/L)$。
:::

::: proof
1. 由@prop:gdes-one-step，得$f(x - t g) \le f(x) - t (1 - Lt/2) \lVert g \rVert^2$。若$t \le 2(1 - c)/L$，则$Lt/2 \le 1 - c$，因此$1 - Lt/2 \ge c$，Armijo条件成立。
2. 该算法尝试步骤 $t_0, \beta t_0, \beta^2 t_0, \dots$。由于 $\beta^j t_0 \to 0$，某些试值最多为 $2(1 - c)/L$，且由第1部分可知，循环在该试值或更早时停止。若它接受 $t_0$，则该上界成立。否则它接受 $t = \beta^j t_0$ 及 $j \ge 1$，并且此前的试值 $t/\beta$ 失败。由第1部分可知，$t/\beta > 2(1 - c)/L$，因此 $t > 2 \beta (1 - c)/L$。
:::

::: lean prop:gdes-armijo-step-bound
:::

可接受的步长可以大于$2/L$，因为沿实际射线方向的曲率可能远小于$L$。在$\kappa = 10$的山谷中，从$(10, 1)$出发，取$t_0 = 1$和$\beta = c = \frac12$，步长重复模式$0.125, 0.5, 0.0625$，每一步都不小于$\beta/L = 0.05$（`TestBacktracking`）。函数值在$k = 18$步时降到$10^{-3}$以下，而固定步长$1/L$则需要$52$步。

::: theorem thm:gdes-backtracking (有回溯的速率) {lean="none: Mathlib has no convergence rates for gradient methods with line search"}
设$f$是 L-光滑的，在每个迭代点用@alg:gdes-backtracking运行梯度下降，取$c = \frac12$，初始试探步长$t_0$和因子$\beta$。设$t_{\min} = \min(t_0, \beta/L)$和$g_k = \nabla f(x_k)$。

1. 每一步都满足$t_k \ge t_{\min}$和$f(x_{k+1}) \le f(x_k) - \frac{t_{\min}}{2} \lVert g_k \rVert^2$。
2. 如果$f$以$f_{\inf}$为下界，则
$$ \min_{0 \le j < k} \lVert g_j \rVert^2 \le \frac{2 \big( f(x_0) - f_{\inf} \big)}{t_{\min} \, k} . $$
3. 如果$f$是$\mu$-强凸的，则
$$ f(x_k) - f^* \le (1 - \mu t_{\min})^k \big( f(x_0) - f^* \big) . $$
4. 如果$f$是凸函数且存在最小值点$x^*$，则
$$ f(x_k) - f^* \le \frac{\lVert x_0 - x^* \rVert^2}{2 t_{\min} \, k} . $$
:::

::: proof
1. $t_k$的界限是@prop:gdes-armijo-step-bound的第2部分，其中$c = \frac12$。Armijo条件给出$f(x_{k+1}) \le f(x_k) - \frac{t_k}{2} \lVert g_k \rVert^2$和$t_k \ge t_{\min}$。
2. 将第1部分对$j = 0, \dots, k - 1$求和。该和为望远镜和：
$$ \frac{t_{\min}}{2} \sum_{j = 0}^{k - 1} \lVert g_j \rVert^2 \le f(x_0) - f(x_k) \le f(x_0) - f_{\inf} . $$
$k$项的最小者至多等于它们的平均值。
3. 由@eq:cvxf-pl得$\lVert g_k \rVert^2 \ge 2 \mu \big( f(x_k) - f^* \big)$。将此结果代入第1部分，并减去$f^*$：
$$ f(x_{k+1}) - f^* \le (1 - \mu t_{\min}) \big( f(x_k) - f^* \big) . $$
这里$0 < \mu t_{\min} \le \mu \beta / L < 1$，因为$\mu \le L$。对$k$归纳可得结论。
4. 证明沿用@thm:gdes-convex-rate的证明，注意其中有变化的步骤。它是@exr:gdes-backtracking-proof。
:::

当$t_0 \ge \beta/L$时，界限为@thm:gdes-nonconvex-rate、@thm:gdes-strong-rate和@thm:gdes-convex-rate中的界限，其中$L$换为$L/\beta$。对$\beta = \frac12$，最多损失一个因子$2$，且无需知道任何常数。每一步的试验次数至多为$1 + \log_{1/\beta} (t_0/t_{\min})$。对一般的$c$，收敛速率仅在常数上变化；@exr:gdes-armijo-rule沿用Armijo的分析[@armijo1966]。

本和Vandenberghe在函数上测试了回溯法
$$ f(x, y) = e^{x + 3y - 0.1} + e^{x - 3y - 0.1} + e^{-x - 0.1} , $$
其中$f^* = 2 \sqrt2 \, e^{-0.1}$[@boyd2004，第9.3节]。它在每个有界集上都是强凸且L-光滑的，因此第3部分的分析可在包含迭代点和试探点的球上应用，使用相应的常数。由$(-1, 1)$取$t_0 = 1$和$\beta = c = \frac12$，在$k = 0$处间隙$f(x_k) - f^*$为$6.6$，在$k = 10$处为$7.9 \cdot 10^{-5}$，在$k = 30$处为$9.7 \cdot 10^{-14}$：正如第3部分所示，这是线性速率，收敛因子约为$0.36$。

## 其他步骤

J. Barzilai和J. Borwein在1988年提出一种由前两次迭代得到的步长[@barzilai1988]。取$s = x_k - x_{k-1}$和$y = g_k - g_{k-1}$，该步长为
$$ t_k = \frac{s^{\mathsf T} s}{s^{\mathsf T} y} . $$
在二次函数$1/t_k$上，该步长是$A$的Rayleigh商，即沿最后一步的曲率。它并不使每一步的$f$都下降，本章的收敛速率也不适用于它，但在许多问题中它要快得多。不进行回溯的方法在Armijo条件上再加一个检验，要求斜率$\varphi'(t)$已充分上升；这两个检验就是Wolfe条件[@nocedal2006]。

::: check chk:gdes-line-search
设$f(x) = x^2$在$\mathbb{R}$上，取$x_0 = 1$、$t_0 = 1$和$\beta = c = \frac12$。@alg:gdes-backtracking拒绝哪些试步，接受哪些试步？给出$x_1$，并与@prop:gdes-armijo-step-bound的界限比较该步。
:::
