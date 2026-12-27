---
title: 逃离鞍点
---

在@eq:ncvx-saddle上，从随机起点出发的梯度下降法到达了极小值点。本节陈述一般定理，给出一种在有界步数内逃离鞍点的方法，并说明鞍点会吸引牛顿法。

## 随机起始可避免严格鞍点

兰兰、米歇尔·西姆乔维茨、米歇尔·I·乔丹和本于2016年证明了这一点[@lee2016]。

::: theorem thm:ncvx-saddle-measure-zero (梯度下降法可以避免严格鞍点。) {lean="none: Mathlib has no stable manifold theorem"}
设$f \colon \mathbb{R}^n \to \mathbb{R}$属于$C^2$类，其梯度为L-利普希茨连续，且$0 < t < 1/L$。设$x^*$是$f$的一个严格鞍点。以步长$t$做梯度下降时，收敛到$x^*$的起点$x_0$组成的集合勒贝格测度为零。若$f$的临界点都是孤立的，则从按概率密度抽样的起点出发时，迭代点以概率$0$收敛到一个严格鞍点。
:::

证明的计划分为三个步骤，其中一步包含映射 $g(x) = x - t \nabla f(x)$。

1. 映射$g$是$\mathbb{R}^n$到其像上的微分同胚。它是单射：若$g(x) = g(y)$，则由$\lVert x - y \rVert = t \lVert \nabla f(x) - \nabla f(y) \rVert \le tL \lVert x - y \rVert$及$tL < 1$可得$x = y$。其导数$I - t \nabla^2 f(x)$的特征值为$1 - t \lambda_i \ge 1 - tL > 0$，因而可逆。故$g^{-1}$在其像上属于$C^1$类；零测集在$g$下的原像仍是零测集。
2. 导数$Dg(x^*) = I - t \nabla^2 f(x^*)$有特征值$1 - t \lambda_{\min} > 1$。映射的中心-稳定流形定理给出$x^*$附近的一个球$B$，以及一个维数小于$n$的嵌入圆盘$W$，其中包含所有正向轨道保持在$B$内的点。当$Dg(x^*)$的特征值都不等于$1$时，点$x^*$是$g$的双曲不动点。于是N10证明其局部稳定集是稳定子空间（@thm:stm-unstable-manifold）上一个映射的图像。
3. 若 $x_k \to x^*$，则对所有 $k \ge K$ 有 $x_k \in B$，因此有 $x_K = g^K(x_0) \in W$。这样的 $x_0$ 的集合包含在可数个测度为零的集合的并集 $\bigcup_{K \ge 0} g^{-K}(W)$ 中。孤立临界点是可数的，而可数个零测集的并集仍是零测集。

该定理并未说明迭代是否收敛，也未说明需要多长时间。2017年，C. Jin、R. Ge、P. Netrapalli、S. M. Kakade 和 M. I. Jordan 在$\mathbb{R}^d$上构造了一个光滑函数，其中有$d$个鞍点连成一条链。在该函数上，从球内随机起点出发的梯度下降法要经过它们需要关于$d$指数的时间，而扰动梯度下降法只需关于$d$多项式的时间 [@du2017]。路径在离开每个鞍点时，会靠近下一个鞍点的稳定流形。

## 扰动梯度下降法

在ε-静态点处施加一个小的随机扰动，会使迭代点离开稳定流形，且移动距离不小，此后的逃逸只需有界时间。若扰动后$f$没有下降，则该点接近二阶静态点。

::: algorithm alg:ncvx-perturbed (扰动梯度下降法) {lean="none: the routine draws random perturbations, so its output is random and has no exact value to prove"}
输入：$f$及其梯度、起点$x_0$、步长$t$、容差$\varepsilon$、半径$r$、下降量$f_{\mathrm{drop}}$和等待时间$T$。
1. 设$x = x_0$，并注明未作任何扰动。
2. 对于$k = 0, 1, 2, \dots$：
3. | 如果自上次扰动以来已经过$T$步，在点$\tilde x$和$f(x) > f(\tilde x) - f_{\mathrm{drop}}$处，则返回$\tilde x$
4. | 若$\lVert \nabla f(x) \rVert \le \varepsilon$且自上次扰动以来已超过$T$步：
5. | | 集合 $\tilde x = x$，从单位球中均匀抽取 $u$，并令 $x = \tilde x + r u$
6. | 否则设置 $x = x - t \nabla f(x)$
:::

函数`Run`的类型为`PGD`，它执行第3至第6行的一遍运算。它通过拒绝法从立方体$[-1, 1]^n$中抽取$u$：

```go file=examples/C4/nonconvex/nonconvex.go region=perturbed
if k-last == p.Wait && f(x) > fbase-p.Drop {
    return base, k, kicks // the perturbation did not help: base is nearly second-order stationary
}
g := grad(x)
if Norm(g) <= p.Eps && k-last > p.Wait {
    base, fbase, last = append([]float64(nil), x...), f(x), k
    kicks++
    u := make([]float64, n)
    for { // a uniform point of the unit ball, by rejection from the cube
        for i := range u {
            u[i] = r.Uniform()
        }
        if Norm(u) <= 1 {
            break
        }
    }
    for i := range x {
        x[i] += p.Radius * u[i]
    }
    continue
}
for i := range x {
    x[i] -= p.Step * g[i]
}
```

在@eq:ncvx-saddle上，取$t = \frac18$、$\varepsilon = 10^{-3}$、$r = 10^{-2}$、$f_{\mathrm{drop}} = 10^{-4}$和$T = 200$，随机种子为$3$（`TestPerturbed`）。从$(0, 0)$出发，普通梯度下降法停留在鞍点；从$(1, 0)$出发，它沿稳定流形走向鞍点。扰动梯度下降法在鞍点处踢一下，离开鞍点，并到达极小值点。在那里它再踢一次，$f$在$f_{\mathrm{drop}}$步内下降的幅度不足$200$，于是算法返回$(0, 1.00000)$，共用了$401$和$453$步，各有$2$次扰动。

C. Jin、R. Ge、P. Netrapalli、S. M. Kakade 和 M. I. Jordan 的分析把参数表示为$L$、$\rho$、$\varepsilon$、维度$n$和失败概率$\delta$的函数 [@jin2017]。踢点以小概率落在稳定流形附近的一个薄层上；若在薄层之外，负曲率会在$T$步内使$f$下降$f_{\mathrm{drop}}$。由于$f$总共最多能下降$f(x_0) - f_{\inf}$，所以踢击次数很少。

::: theorem thm:ncvx-perturbed (扰动梯度下降法) {lean="none: the claim is about a random method, and Mathlib has no results on its runs"}
设$f$是L-光滑且有下界的函数，其Hessian为$\rho$-Lipschitz。对每个$\varepsilon \le L^2/\rho$和$\delta \in (0, 1)$，都可选择第4行的阈值、$r$、$f_{\mathrm{drop}}$和$T$，常数与[@jin2017]相同，使得下列性质成立。取步长$t = 1/L$时，@alg:ncvx-perturbed以至少$1 - \delta$的概率返回一个ε-二阶静态点，所用的步数不超过
$$ O \Big( \frac{L \big( f(x_0) - f_{\inf} \big)}{\varepsilon^2} \log^4 \Big( \frac{n L \big( f(x_0) - f_{\inf} \big)}{\varepsilon^2 \delta} \Big) \Big) $$ {#eq:ncvx-perturbed}
步骤。
:::

除对数外，这就是@thm:ncvx-gd-stationary中的计数；该结果只保证了很小的梯度，而维度只通过对数出现。

## 牛顿法会趋向鞍点

牛顿法求解$\nabla f(x) = 0$，鞍点和极小值点一样都能满足它。

::: proposition prop:ncvx-newton-saddle (牛顿法收敛到鞍点) {lean="none: the proof needs a long analysis of the Newton iterates for this function"}
在@eq:ncvx-saddle上，从满足$\lvert y_0 \rvert < 1/\sqrt5$的每个起点出发，牛顿法$x^+ = x - \nabla^2 f(x)^{-1} \nabla f(x)$（@def:qnwt-newton-step）都收敛到鞍点$(0, 0)$。
:::

::: proof
利用海森矩阵$\operatorname{diag}(1, 3y^2 - 1)$，步长得到$x^+ = 0$和
$$ y^+ = y - \frac{y^3 - y}{3y^2 - 1} = \frac{2y^3}{3y^2 - 1} . $$
对于$\lvert y \rvert < 1/\sqrt5$我们有$1 - 3y^2 > \frac25$，所以$\lvert y^+ \rvert < 5 \lvert y \rvert^3 < \lvert y \rvert$。因此$\lvert y_k \rvert$递减并始终低于$1/\sqrt5$，而$\lvert y_{k+1} \rvert < 5 \lvert y_k \rvert^3$将其驱动至$0$。
:::

鞍点的吸引域是一个具有正面积的条带，且在鞍点附近收敛是三次的。由于Hessian不定，牛顿方向指向$y$轴的上方。

这就是对@sec:qnwt-modified进行修改的原因。将特征值取绝对值修改后，Hessian 变为$\operatorname{diag}(1, \lvert 3y^2 - 1 \rvert)$；对于$\lvert y \rvert < 1/\sqrt3$，新的步长是$y^+ = y + (y - y^3)/(1 - 3y^2)$，它使迭代点远离$0$，并大约将一个很小的$\lvert y \rvert$加倍。信赖域方法（@def:qnwt-trust-region）在模型存在负曲率方向时采用该方向，因此即使从稳定流形上也能逃离。

::: check chk:ncvx-escape
对@eq:ncvx-saddle取$t = \frac18$，求$Dg$在鞍点处和极小值点$(0, 1)$处的值，以及每种情况下的特征值。然后从$(1, 0.1)$出发做两步牛顿法，并将结果与正文中的修正牛顿法从同一点出发做两步的结果进行比较。
:::
