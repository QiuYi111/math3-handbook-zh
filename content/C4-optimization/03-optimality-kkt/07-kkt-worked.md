---
title: 例题
---

本节用 KKT 条件求解四个问题。每次都先猜测活跃集，把条件化为方程，再由乘子的符号确认或否定猜测。每个问题中$f$都是凸的，所以由@thm:kkt-sufficient，KKT 点是全局极小点。该定理的证明只在包含可行集的凸开集上用到$f$，所以$f$可以是只在该集合上有定义的对数。

## 多面体的最近点

求三角形$x \ge 0$、$y \ge 0$、$x + y \le 1$中距$z = (3, -1)$最近的点。在$g_1 = -x \le 0$、$g_2 = -y \le 0$、$g_3 = x + y - 1 \le 0$的约束下最小化$f(x, y) = \frac12 (x - 3)^2 + \frac12 (y + 1)^2$。点$z$本身违反$g_2$和$g_3$。试取活跃集$\{2, 3\}$：则$y = 0$且$x = 1$，驻点条件为
$$ (1 - 3, \ 0 + 1) + \lambda_2 (0, -1) + \lambda_3 (1, 1) = 0 , $$
所以$\lambda_3 = 2$且$\lambda_2 = 3$。两者都是正的，因此$(1, 0)$是最近的点。其他猜测都不成立。若取$\{1, 2\}$，点$(0, 0)$需要$\lambda_1 = -3$；若猜$\{3\}$，点$(2.5, -1.5)$不可行。

对于带线性约束的凸二次目标函数，每次猜测都会得到一个线性方程组。下一个算法依次尝试所有猜测。

::: algorithm alg:kkt-active-set-qp (用枚举法求解活跃集的方法) {lean="none: the routine solves linear systems in floating point, and Mathlib has no specification for its output"}
1. 对每个不等式子集$W$，按子集大小从小到大排列：
2. | 解 $Qx + c + \sum_{i \in W} \lambda_i a_i + E^{\mathsf T} \nu = 0$、$a_i^{\mathsf T} x = b_i$ 得 $i \in W$、$Ex = d$
3. | 若方程组是奇异的：继续检查下一个 $W$
4. | 若 $a_i^{\mathsf T} x \le b_i$ 对所有 $i$ 成立，且 $\lambda_i \ge 0$ 对 $i \in W$ 成立：返回 $x, \lambda, \nu$
5. 返回“不存在 KKT 点”
:::

这里的问题是“在约束条件$a_i^{\mathsf T} x \le b_i$和$Ex = d$下最小化$\frac12 x^{\mathsf T} Q x + c^{\mathsf T} x$”，其中$Q$是半正定的，且对$i \notin W$有$\lambda_i = 0$成立。返回的点满足@eq:kkt-conditions，因此是一个极小值点。函数`ActiveSet`执行循环，而`solveKKT`用带主元选择的高斯消元法求解第 2 步。有$m$个不等式时共有$2^m$个子集，因此该方法只适用于小规模问题。第 5 章的单纯形方法则从一个活跃集移动到相邻的活跃集。测试`TestActiveSetCorner`找出$(1, 0)$以及乘子$(0, 3, 2)$。

现在设$Q$为正定矩阵，设$E$的行向量线性无关，且问题可行。对于线性约束$\mathcal{F}(x) = T_S(x)$，由于$x + td \in S$在$d \in \mathcal{F}(x)$处成立，且$t \ge 0$很小。因此，@thm:kkt-licq证明中的步骤1至3得到最优解处的乘子。将平稳性方程投影到$E$各行的正交补空间上，并应用@lem:cvxs-caratheodory-cone。由此得到乘子集合$W$中具有正$\lambda_i$的部分，使得$a_i$、$i \in W$以及$E$的行向量线性无关。对于这种$W$，步骤2的方程组是非奇异的，因此该方法会返回一个点。当$Q$为奇异时，该方法可能失效：在$\mathbb{R}^2$中的“最小化$x_1$，满足$-x_1 \le 0$”的例子中，两个方程组均为奇异的。

```go file=examples/C4/kkt/kkt.go region=active-set
x, lam, nu, ok := solveKKT(p, W) // the linear system with the rows of W as equations
if !ok {
    return true // a singular system: try the next set
}
for i := range p.A {
    if dot(p.A[i], x) > p.B[i]+tol {
        return true // x breaks an inequality that W left out
    }
}
for _, v := range lam {
    if v < -tol {
        return true // a negative multiplier: x is not a minimizer
    }
}
found = &Solution{X: x, Lambda: lam, Nu: nu, Active: append([]int(nil), W...)}
return false
```

一个声称给出解的程序也应给出证明。在任何候选点处，@eq:kkt-conditions的四个残差都很容易计算。

::: algorithm alg:kkt-check (KKT 余量) {lean="none: the routine compares floating point residuals with a tolerance, and Mathlib has no specification for its output"}
1. $r_{\mathrm{st}} \leftarrow \lVert \nabla f(x) + \sum_i \lambda_i \nabla g_i(x) + \sum_j \nu_j \nabla h_j(x) \rVert_\infty$
2. $r_{\mathrm{fe}} \leftarrow \max ( \max_i g_i(x), \ \max_j \lvert h_j(x) \rvert, \ 0 )$
3. $r_{\mathrm{si}} \leftarrow \max ( \max_i (-\lambda_i), 0 )$, $\ r_{\mathrm{sl}} \leftarrow \max_i \lvert \lambda_i g_i(x) \rvert$
4. 接受$x$如果四个残差均不超过容差
:::

```go file=examples/C4/kkt/kkt.go region=kkt-check
grad := append([]float64(nil), p.GradF(x)...) // the gradient of the Lagrange function in x
for i, g := range p.G {
    gi := g(x)
    addScaled(grad, lambda[i], p.GradG[i](x))
    r.Feasibility = math.Max(r.Feasibility, gi)                 // g_i(x) ≤ 0
    r.Sign = math.Max(r.Sign, -lambda[i])                       // λ_i ≥ 0
    r.Slackness = math.Max(r.Slackness, math.Abs(lambda[i]*gi)) // λ_i g_i(x) = 0
}
for j, h := range p.H {
    addScaled(grad, nu[j], p.GradH[j](x))
    r.Feasibility = math.Max(r.Feasibility, math.Abs(h(x))) // h_j(x) = 0
}
for _, v := range grad {
    r.Stationarity = math.Max(r.Stationarity, math.Abs(v))
}
```

测验`TestCheckDisc`在单位圆盘上最小化$x + y$。在$-(1, 1)/\sqrt2$处，当$\lambda = 1/\sqrt2$时，所有残差均低于$10^{-15}$。在极大值点$(1, 1)/\sqrt2$处，需要满足$\lambda = -1/\sqrt2$的平稳性条件，而符号残差$0.707$拒绝了该点。

## 马科维茨的投资组合

回到@eq:kkt-markowitz，先不考虑符号约束$w \ge 0$。设$\Sigma$为正定矩阵，设$\mathbf 1 = (1, \dots, 1)$，且$\mu$不是$\mathbf 1$的倍数。令
$$ A = \mathbf 1^{\mathsf T} \Sigma^{-1} \mathbf 1 , \quad B = \mathbf 1^{\mathsf T} \Sigma^{-1} \mu , \quad C = \mu^{\mathsf T} \Sigma^{-1} \mu , \quad D = AC - B^2 . $$

::: proposition prop:kkt-markowitz (风险最小的投资组合) {lean="none: Mathlib has no result on this portfolio problem, and the proof needs long matrix algebra"}
对每个$r$，问题“在约束$\mu^{\mathsf T} w = r$和$\mathbf 1^{\mathsf T} w = 1$下最小化$w^{\mathsf T} \Sigma w$”有且仅有一个极小值点
$$ w = \Sigma^{-1} (\alpha \mu + \beta \mathbf 1) , \qquad \alpha = \frac{Ar - B}{D} , \quad \beta = \frac{C - Br}{D} , $$
其方差为$\sigma^2(r) = (A r^2 - 2Br + C)/D$。在所有$r$中，最小方差为$1/A$，出现在$r = B/A$。
:::

::: proof
该问题是凸规划，因此由@thm:kkt-sufficient，KKT 点就是极小值点。平稳性条件为$2 \Sigma w + \nu_1 \mu + \nu_2 \mathbf 1 = 0$，所以由$\alpha = -\nu_1/2$与$\beta = -\nu_2/2$得$w = \Sigma^{-1}(\alpha \mu + \beta \mathbf 1)$。两个约束变为$C \alpha + B \beta = r$和$B \alpha + A \beta = 1$。对内积$u^{\mathsf T} \Sigma^{-1} v$应用柯西-施瓦茨不等式，得$B^2 < AC$，因此$D > 0$，该方程组有上述解。目标函数严格凸，所以这个 KKT 点是唯一的极小值点。它的方差为$w^{\mathsf T} \Sigma w = w^{\mathsf T}(\alpha \mu + \beta \mathbf 1) = \alpha r + \beta$，这正是该公式。它对$r$的导数在$r = B/A$处为零，此时值为$(C - B^2/A)/D = 1/A$。
:::

该公式可写作$\sigma^2 - \frac{A}{D} (r - \frac{B}{A})^2 = \frac1A$。在风险$\sigma$与收益$r$的平面上，最小风险投资组合位于一条双曲线上。我们只关心它的上半支，即 *有效前沿*：在$r = B/A$以下，同一风险下存在收益更高的投资组合。

取三种资产，其平均收益率为$\mu = (0.06, 0.10, 0.14)$，风险为$0.2$、$0.3$和$0.4$，协方差矩阵的行分别为$(0.04, 0.006, 0)$、$(0.006, 0.09, 0.018)$和$(0, 0.018, 0.16)$。则有$A \approx 37.50$、$B \approx 3.012$、$C \approx 0.2775$和$D \approx 1.332$。最小风险投资组合的权重为$r \approx 0.0803$；其收益为$\sigma \approx 0.163$，风险为$w \approx (0.633, 0.226, 0.141)$。它的风险小于任何一种资产的风险，因为这些资产相互部分抵消。当$r = 0.10$时，有$w \approx (0.336, 0.328, 0.336)$和$\sigma \approx 0.194$。

权重是$r$的仿射函数。$w_3$在$r < 0.0661$时为负，$w_1$在$r > 0.1223$时为负。加上符号约束$w \ge 0$后，该公式仍给出$0.0661 \le r \le 0.1223$的极小值点：它是一个 KKT 点，且所有$\lambda_i = 0$均为零。当$0.06 < r < 0.0661$时和当$0.1223 < r < 0.14$时，各有一个符号约束取等号，极小值点只使用两种资产。在$r = 0.06$和$r = 0.14$处，只持一种资产。收益$r < 0.06$和$r > 0.14$不可行。函数`Portfolio`用`ActiveSet`求解这两个版本，@fig:kkt-markowitz展示了这两条前沿。

::: figure fig:kkt-markowitz {fig=c4-kkt-markowitz width=0.8}
三种资产的最小风险投资组合，画在风险$\sigma$与收益$r$的平面上。细曲线是允许做空时的双曲线。粗曲线是$w \ge 0$下的前沿，从资产 1 在$(0.2, 0.06)$处到资产 3 在$(0.4, 0.14)$处。在虚线$r = 0.0661$与$r = 0.1223$之间，它沿着双曲线走。
:::

## 注水法

发射机通过$n$个信道发送信号，噪声水平为$\alpha_i > 0$，总功率为$P > 0$。信道$i$中的功率$p_i$给出速率$\log(1 + p_i/\alpha_i)$。为找到最优分配，在约束$p_i \ge 0$和$\sum_i p_i = P$下最小化$-\sum_i \log(\alpha_i + p_i)$。它与总速率的负值只差一个常数。

::: proposition prop:kkt-water-filling (注水法) {lean="none: Mathlib has no result on this allocation problem, and the proof needs a long argument with the multiplier"}
恰有一个数$\nu$满足$\sum_i \max(\nu - \alpha_i, 0) = P$，且唯一的极小值点为
$$ p_i = \max(\nu - \alpha_i, 0) \qquad (i = 1, \dots, n) . $$ {#eq:kkt-water-filling}
:::

::: proof
函数$\varphi(\nu) = \sum_i \max(\nu - \alpha_i, 0)$连续且单调不减，对$\nu \le \min \alpha_i$有$0$，此后严格递增，极限为$+\infty$。所以$\varphi(\nu) = P$有唯一解。记等式约束的乘子为$\eta = 1/\nu$，记$-p_i \le 0$的乘子为$\lambda_i$。平稳性条件为$-1/(\alpha_i + p_i) - \lambda_i + \eta = 0$。由@eq:kkt-water-filling取$p$。若$p_i > 0$，令$\lambda_i = 0$，由于$\alpha_i + p_i = \nu$，平稳性条件成立。若$p_i = 0$，则$\alpha_i \ge \nu$，且$\lambda_i = 1/\nu - 1/\alpha_i \ge 0$。所以$p$是 KKT 点，也是极小值点。目标函数严格凸，所以它是唯一的极小值点。
:::

这幅图给了该方法它的名字，即**注水**。把信道$i$画成一个容器，底部高度为$\alpha_i$，同时向所有容器倒入总量$P$的水。水会稳定在高度$\nu$，第$i$个底部上方的水深为$p_i$，如图@fig:kkt-water-filling所示。底部高于该水位的较吵信道得不到水。对于底部$1, 2, 4$和总功率$P = 3$，水位为$\nu = 3$，功率为$(2, 1, 0)$。第三个信道关闭，其$\lambda_3 = \frac13 - \frac14 = \frac1{12}$。

::: figure fig:kkt-water-filling {fig=c4-kkt-water-filling width=0.7}
底部为$\alpha = (1, 2, 4)$、总功率为$3$时的注水。着色的水稳定在水位$\nu = 3$，前两个底部上方水深分别为$2$和$1$。第三个底部高于水位，得不到功率。
:::

::: algorithm alg:kkt-water-filling (二分法求注水解) {lean="none: the routine uses bisection on floating point numbers with a tolerance, and Mathlib has no specification for its output"}
1. $\ell \leftarrow \min_i \alpha_i$, $u \leftarrow \max_i \alpha_i + P$
2. 当$u - \ell >$大于容差时：
3. | $m \leftarrow (\ell + u)/2$; 如果 $\sum_i \max(m - \alpha_i, 0) < P$: $\ell \leftarrow m$，否则 $u \leftarrow m$
4. $\nu \leftarrow (\ell + u)/2$；返回 $\nu$ 和 $p_i = \max(\nu - \alpha_i, 0)$
:::

在$\ell$处，水量为$0 < P$；在$u$处，水量至少为$P$。所以水位始终在$[\ell, u]$中。每一步把区间减半，所以二分法大约需要$\log_2((\max \alpha_i - \min \alpha_i + P)/\text{tolerance})$步。测试`TestWaterFill`把上面的例子检验到精度$10^{-12}$。至于@prop:cvxs-simplex-projection，对$\alpha_i$排序可在$O(n \log n)$次运算内得到精确水位。

```go file=examples/C4/kkt/kkt.go region=water-filling
filled := func(level float64) float64 { // the water above the floors at this level
    s := 0.0
    for _, a := range alpha {
        s += math.Max(level-a, 0)
    }
    return s
}
for hi-lo > tol {
    mid := (lo + hi) / 2
    if filled(mid) < total {
        lo = mid // too little water: raise the level
    } else {
        hi = mid
    }
}
nu = (lo + hi) / 2
```

## 椭球体内最大的盒子

求内接于椭球$x^2/a^2 + y^2/b^2 + z^2/c^2 \le 1$且棱平行于坐标轴的最大长方体。顶点为$(\pm x, \pm y, \pm z)$的长方体体积为$8xyz$，只要一个顶点在椭球内，整个长方体就在椭球内。该乘积不是凹函数，但它的对数是凹函数。所以在开象限上最小化$-\log x - \log y - \log z$，满足约束$g = x^2/a^2 + y^2/b^2 + z^2/c^2 - 1 \le 0$。这是一个凸规划。

约束必须是紧的，因为一个有松弛角的盒子可以继续增长。平稳性给出$-1/x + 2\lambda x/a^2 = 0$，所以$x^2/a^2 = 1/(2\lambda)$，同样地，$y$和$z$也成立。约束给出$3/(2\lambda) = 1$，所以$\lambda = \frac32$和
$$ x = \frac{a}{\sqrt3} , \quad y = \frac{b}{\sqrt3} , \quad z = \frac{c}{\sqrt3} , \qquad \text{volume } \frac{8abc}{3\sqrt3} . $$
该长方体占椭球体积的$2/(\sqrt3 \pi) \approx 0.37$，椭球体积为$\frac43 \pi abc$。这个比例与$a$、$b$和$c$无关，因为沿坐标轴缩放可将问题化为球的情形。

::: check chk:kkt-worked
求三角形$x \ge 0$、$y \ge 0$、$x + y \le 1$中离$(-1, 3)$最近的点及其乘子。然后求底部为$1, 2, 4$、总功率为$6$时的水位和功率。
:::
