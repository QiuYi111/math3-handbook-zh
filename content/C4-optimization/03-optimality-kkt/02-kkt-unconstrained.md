---
title: 无约束问题
---

当$m = p = 0$成立时，可行集是全部的$\mathbb{R}^n$。N2 第七章给出了这种情况的检验方法。本节将其重新表述为必要且充分条件，这是全章后续内容所采用的形式。

## 一阶与二阶条件

费马法则（@thm:fermat-rn）指出：若可微函数$f$在$x^*$处取得局部极小值，则梯度为零。此时该点是临界点。二阶导数能提供更多信息。

::: proposition prop:kkt-second-order-unconstrained (无约束的二阶条件) {lean="none: Mathlib has no second order conditions for minimizers of functions of several variables"}
设$f \colon \mathbb{R}^n \to \mathbb{R}$属于$C^2$类。

1. 如果$x^*$是一个局部极小值点，则$\nabla f(x^*) = 0$和$\nabla^2 f(x^*)$是半正定的。
2. 若$\nabla f(x^*) = 0$和$\nabla^2 f(x^*)$为正定矩阵，则$x^*$是严格局部极小点。
:::

::: proof
1. 由费马法则，梯度为零。任取$d \in \mathbb{R}^n$，令$\varphi(t) = f(x^* + t d)$。则$\varphi$在$0$处有局部极小值，且$\varphi'(0) = \langle \nabla f(x^*), d \rangle = 0$、$\varphi''(0) = d^{\mathsf T} \nabla^2 f(x^*) d$。由泰勒公式，$\varphi(t) = \varphi(0) + \frac12 \varphi''(0) t^2 + o(t^2)$。若$\varphi''(0) < 0$，则当$t \ne 0$很小时，$\varphi(t) < \varphi(0)$，这不可能。所以对每个$d$，都有$d^{\mathsf T} \nabla^2 f(x^*) d \ge 0$。
2. 这是@thm:second-derivative-test-rn的第一部分。
:::

海森矩阵是对称的，因此由谱定理（@thm:spectral-real），它有由特征向量$q_1, \dots, q_n$组成的正交基，特征值$\lambda_1 \le \dots \le \lambda_n$为实数。在此基下，$d^{\mathsf T} \nabla^2 f(x^*) d = \sum_k \lambda_k c_k^2$，其中$d = \sum_k c_k q_k$。所以海森矩阵半正定当且仅当$\lambda_1 \ge 0$，正定当且仅当$\lambda_1 > 0$。若$\lambda_1 < 0 < \lambda_n$，则$f$沿$q_1$从$x^*$出发递减，沿$q_n$递增，且$x^*$是鞍点。

这两个条件之间还有空隙：海森矩阵半正定但奇异的情况。此时判别法不再给出结论。在$x = 0$处，函数$x^4$、$-x^4$和$x^3$都满足$f' = 0$和$f'' = 0$。第一个有严格极小值，第二个有严格极大值，第三个两者都没有。必须借助高阶导数或直接论证来判断。

::: example ex:kkt-quadratic (二次函数)
设$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$，其中$A$对称。则$\nabla f(x) = Ax - b$且$\nabla^2 f = A$。若$A$正定，唯一的临界点$x^* = A^{-1} b$就是全局极小点，因为$f$严格凸。若$A$有负特征值$\lambda$，对应的特征向量为$q$，则$f(tq) = \frac12 \lambda t^2 - t \, b^{\mathsf T} q \to -\infty$，因此$p^* = -\infty$。若$A$半正定且奇异，则极小点存在当且仅当$b$属于$A$的列空间。
:::

## 罗森布罗克函数

函数
$$ f(x, y) = (1 - x)^2 + 100 (y - x^2)^2 $$ {#eq:kkt-rosenbrock}
H. Rosenbrock 的函数 [@rosenbrock1960] 是第6至8章各方法的标准测试问题。它的梯度是
$$ \nabla f(x, y) = \big( -2(1 - x) - 400 x (y - x^2) , \ 200 (y - x^2) \big) . $$
第二个坐标仅在抛物线$y = x^2$上为零，此时第一个坐标为$-2(1 - x)$。因此$(1, 1)$是唯一的临界点。它是全局最小值点，因为$f \ge 0 = f(1, 1)$。该点处的海森矩阵的行是$(802, -400)$和$(-400, 200)$，其特征值约为$1001.6$和$0.3994$。两者均为正，符合@prop:kkt-second-order-unconstrained的第二部分要求，但它们的比值约为$2508$。

特征值之比就是第2章的条件数$\kappa$。在$(1, 1)$附近，等高线是椭圆，长约为宽的$50$倍；远离$(1, 1)$时，等高线沿抛物线弯曲，如@fig:kkt-rosenbrock所示。梯度横穿山谷，而不是沿山谷方向。因此，本节的条件用代数就能直接找出极小点，但只沿$-\nabla f$移动的方法会沿山谷缓慢前进。第6章量化了这种缓慢程度。

::: figure fig:kkt-rosenbrock {fig=c4-kkt-rosenbrock width=0.75}
罗森布罗克函数@eq:kkt-rosenbrock在取值$0.5$、$2$、$8$、$32$和$128$时的等高线，其中抛物线$y = x^2$以虚线表示。等高线呈长条状，并围绕抛物线弯曲，最优解$(1, 1)$位于弯曲山谷的底部。
:::

::: check chk:kkt-unconstrained
求$f(x, y) = x^3 - 3x + y^2$的临界点，并通过海森矩阵的特征值判断每个临界点的类型。该局部极小值是否为全局极小值？
:::
