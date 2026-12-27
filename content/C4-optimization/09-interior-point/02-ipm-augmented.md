---
title: 增广拉格朗日
---

罚函数法通过使$\rho$变大，把约束误差$h(x_\rho) \approx \nu^* / \rho$变为零。如果我们知道$\nu^*$，就可以改为平移罚项，此时一个固定的$\rho$就够了。

::: definition def:ipm-augmented-lagrangian (增广拉格朗日)
对于在约束条件$h(x) = 0$下最小化$f(x)$的问题，其带有惩罚项$\rho > 0$的**增广拉格朗日函数**是
$$ L_\rho(x, \nu) = f(x) + \langle \nu, h(x) \rangle + \frac{\rho}{2} \lVert h(x) \rVert^2 . $$ {#eq:ipm-augmented}
:::

::: lean def:ipm-augmented-lagrangian
:::

它是拉格朗日函数@eq:kkt-lagrange-function加上二次罚项。它关于$x$的梯度为$\nabla f(x) + J(x)^{\mathsf T} (\nu + \rho h(x))$。所以，如果$x_+$最小化$L_\rho(\cdot, \nu)$，那么$x_+$在乘子$\nu + \rho h(x_+)$下满足拉格朗日条件，只有约束$h(x_+) = 0$可能不成立。这提示了乘子的更新方法。

::: algorithm alg:ipm-multipliers (乘子法) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
输入：$f$和$h$及其导数，起点$x_0$，初始乘子$\nu_0$，罚参数$\rho > 0$，以及迭代轮数$N$。
1. 设定$x = x_0$和$\nu = \nu_0$
2. 对$k = 0, 1, \dots, N - 1$：
3. | 从$x$出发，用阻尼牛顿法最小化$L_\rho(\cdot, \nu)$，并把$x$设为极小点
4. | 令$\nu = \nu + \rho \, h(x)$
5. 返回 $x$ 和 $\nu$
:::

`examples/C4/interior/`中的函数`Multipliers`的循环体为

```go file=examples/C4/interior/penalty.go region=multipliers
tr := minimize(Augmented(f, h, nu, rho), x) // minimize L_ρ(·, ν)
x = tr.X
next := make([]float64, len(h))
for i := range h {
    next[i] = nu[i] + rho*h[i].F(x) // the multiplier update
}
nu = next
```

在@sec:ipm-penalty的例子中，$L_\rho(\cdot, \nu)$的极小点是$x = y = (\rho - \nu)/(2 + 2\rho)$，因此$h = -(\nu + 1)/(1 + \rho)$，更新给出
$$ \nu_{k+1} + 1 = \frac{\nu_k + 1}{1 + \rho} . $$
乘子的误差每轮缩小一个固定因子$1 + \rho$。取$\rho = 1$和$\nu_0 = 0$时得到$\nu_k = -1 + 2^{-k}$；取$\rho = 10$时误差为$11^{-k}$（`TestMultipliers`）。@fig:ipm-multipliers展示了这两种情况。取$\rho = 10$时，罚函数法停在约束误差$h = -1/11$；而取相同$\rho$的乘子法在八轮后达到$10^{-8}$。

::: figure fig:ipm-multipliers {fig=c4-ipm-multipliers width=0.8}
在约束$x + y = 1$下，乘子法从$\nu_0 = 0$出发求解$x^2 + y^2$时的误差$\nu_k + 1$，以对数尺度画出。取$\rho = 1$时，误差每轮减半；取$\rho = 10$时，误差缩小以$11$为底的倍数。
:::

## 对偶上升法

这个更新可以用第4章来理解。设
$$ d_\rho(\nu) = \inf_x L_\rho(x, \nu) $$
为问题“最小化$f(x) + \frac\rho2 \lVert h(x) \rVert^2$，约束为$h(x) = 0$”的对偶函数，该问题的解与原问题相同。由弱对偶性（@thm:ldual-weak），对每个$\nu$，都有$d_\rho(\nu) \le p^*$。

::: proposition prop:ipm-multipliers-dual-ascent (更新是一次对偶上升步骤。)
如果$x_\nu$最小化$L_\rho(\cdot, \nu)$，那么对于每一个$\nu'$
$$ d_\rho(\nu') \le d_\rho(\nu) + \langle h(x_\nu), \nu' - \nu \rangle . $$
所以$h(x_\nu)$是凹函数$d_\rho$在$\nu$处的超梯度，更新$\nu_+ = \nu + \rho \, h(x_\nu)$是沿该方向长度为$\rho$的一步。
:::

::: proof
由于$L_\rho$关于$\nu$是仿射的，因此得到$d_\rho(\nu') \le L_\rho(x_\nu, \nu') = L_\rho(x_\nu, \nu) + \langle h(x_\nu), \nu' - \nu \rangle = d_\rho(\nu) + \langle h(x_\nu), \nu' - \nu \rangle$。
:::

::: lean prop:ipm-multipliers-dual-ascent
:::

在例子中，$d_\rho$是一个凹二次函数，其导数为$h(x_\nu) = -(\nu + 1)/(1 + \rho)$，所以它的二阶导数是$-1/(1 + \rho)$。沿梯度以步长$\rho$更新后，误差剩下因子$1 - \rho/(1 + \rho) = 1/(1 + \rho)$。较大的$\rho$使$d_\rho$更平坦，上升更快，但子问题的条件数按@prop:ipm-penalty-conditioning变差。适中的$\rho$既能快速收敛，子问题条件也好。这就是该方法在实践中成功的原因。

对于不等式$g_i(x) \le 0$，乘子$\lambda_i$必须保持非负，更新变为$\lambda_i \leftarrow \max(0, \lambda_i + \rho \, g_i(x))$[@nocedal2006，第17.4节]。乘子法还导出了@sec:prox-admm的交替方向乘子法（ADMM），它按变量块最小化$L_\rho$。

::: check chk:ipm-augmented
对于问题“最小化$x^2$，约束为$x = 1$”，求$L_\rho(\cdot, \nu)$的极小点，并证明乘子法给出$\nu_{k+1} + 2 = (\nu_k + 2)/(1 + \rho/2)$。从$\nu_0 = 0$出发，$\rho = 2$需要多少轮才能使误差低于$10^{-6}$？
:::
