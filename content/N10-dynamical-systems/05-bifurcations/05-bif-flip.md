---
title: 翻转分岔
---

在乘数$-1$处，不动点不会消失：$f(x) - x$在此处的导数为$-2$，因此根据隐函数定理，当$\mu$移动时，该不动点持续存在。发生变化的是二阶迭代。该不动点是$f^2$的不动点，其乘数为$\lambda^2$，经过$1$，并有一对$f^2$的不动点从中分支出来。它们不是$f$的不动点，因而构成周期为$2$的循环。本节证明了这在三个导数的条件下成立，并将其应用于逻辑斯蒂映射。

::: definition def:bif-flip (分岔翻转)
设$f(x, \mu)$是一个映射族，它有依赖$\mu$连续变化的固定点$p(\mu)$。如果$f_{\mu_0}$在$p(\mu_0)$处的乘数为$-1$，并且下列条件成立，则称该映射族在$\mu_0$处发生**翻转分岔**：在$\mu_0$的一侧存在周期为$2$的周期轨道，当$\mu \to \mu_0$时它缩向$p(\mu_0)$；而在另一侧，$p(\mu_0)$附近不存在这样的周期轨道。这种分岔也称为**倍周期分岔**。
:::

## 定理

将固定点移至$0$，使得$f(0, \mu) = 0$对所有$\mu$成立，并令$\lambda(\mu) = f_x(0, \mu)$。决定分岔的系数是
$$ c = \frac14 f_{xx}(0, 0)^2 + \frac16 f_{xxx}(0, 0) . $$ {#eq:bif-flip-coefficient}
如果$f(x, 0) = -x + ax^2 + bx^3 + O(x^4)$，那么$c = a^2 + b$是标准型@eq:bif-flip-normal的系数。复合后，
$$ f(f(x, 0), 0) = x - 2(a^2 + b) x^3 + O(x^4) = x - 2c x^3 + O(x^4) , $$ {#eq:bif-flip-second}
因为$f(y) = -y + ay^2 + by^3 + \cdots$与$y = -x + ax^2 + bx^3 + \cdots$得到$x - ax^2 - bx^3$来自$-y$，所以$ax^2 - 2a^2 x^3$来自$ay^2$，且$-bx^3$来自$by^3$。

::: theorem thm:bif-flip (分岔翻转)
设$f(x, \mu)$是$\mathbb{R}$上的一个$C^4$映射族，且对所有$\mu$，$f(0, \mu) = 0$成立。假设$\lambda(\mu) = f_x(0, \mu)$满足$\lambda(0) = -1$和$\lambda'(0) \ne 0$，且$c \ne 0$在@eq:bif-flip-coefficient中成立。则存在$\varepsilon > 0$和$\mu_0 > 0$，使得当$0 < |\mu| < \mu_0$时，点$0$是$f_\mu$在$(-\varepsilon, \varepsilon)$中的唯一不动点，并且：

1. 若$\lambda'(0)\mu/c < 0$，则$f_\mu$在$(-\varepsilon, \varepsilon)$中恰好有一个周期为$2$的环。其点$x_1 < 0 < x_2$满足$x_i^2 = -\lambda'(0)\mu/c \, (1 + o(1))$，其乘子为
$$ (f_\mu^2)'(x_i) = 1 - 4c x_i^2 (1 + o(1)) = 1 + 4\lambda'(0)\mu \, (1 + o(1)) , $$ {#eq:bif-flip-multiplier}
所以，若$c > 0$则吸引周期，若$c < 0$则排斥周期；
2. 若$\lambda'(0)\mu/c > 0$，则$f_\mu$在$(-\varepsilon, \varepsilon)$中不存在周期为$2$的环。
:::

::: proof
由于$f_x(0, 0) = -1$，当$(x, \mu)$接近$(0, 0)$时，有$f(x, \mu) - x = x \int_0^1 (f_x(sx, \mu) - 1) \, ds$，且积分接近$-2$。因此，$0$是$0$附近唯一的不动点。令$f^2(x, \mu) = f(f(x, \mu), \mu)$，它是一个满足$f^2(0, \mu) = 0$的$C^4$函数，并令
$$ G(x, \mu) = \frac{f^2(x, \mu) - x}{x} = \int_0^1 \big( f^2_x(sx, \mu) - 1 \big) \, ds , $$
这就是 $C^3$。对于接近 $0$ 的 $x \ne 0$，当 $G(x, \mu) = 0$ 在 $x$ 为 $f_\mu^2$ 的不动点且 $f_\mu$ 不固定该点时，即为一个周期为 $2$ 的循环点。根据链式法则 $f^2_x(0, \mu) = \lambda(\mu)^2$，因此
$$ G(0, \mu) = \lambda(\mu)^2 - 1 , \qquad G_\mu(0, 0) = 2\lambda(0)\lambda'(0) = -2\lambda'(0) \ne 0 . $$
由@eq:bif-flip-second，$G(x, 0) = -2cx^2 + O(x^3)$，所以$G_x(0, 0) = 0$和$G_{xx}(0, 0) = -4c$。

由@thm:bder-implicit-function，$G$在$(0, 0)$附近的零点构成一条$C^3$曲线$\mu = m(x)$，且$m(0) = 0$。如同@thm:bif-hopf证明中一样，$m'(0) = 0$且$m''(0) = -G_{xx}/G_\mu = -2c/\lambda'(0)$，因此
$$ m(x) = kx^2 + O(x^3) , \qquad k = -\frac{c}{\lambda'(0)} . $$
在$(-\delta, 0)$和$(0, \delta)$上，函数$m$严格单调，其符号为$k$。对于符号为$\mu$的其他情况，$G(\cdot, \mu)$在$0$附近（即2）无零点$x \ne 0$。对于符号为$k$且较小的$\mu$，存在恰好一个零点$x_1 \in (-\delta, 0)$和恰好一个$x_2 \in (0, \delta)$，且满足$x_i^2 = (\mu/k)(1 + o(1))$。周期为$2$的近似于$0$的环包含两个不同的点，这两个点都是$G$的零点，且$f_\mu$将每个点映射到$0$的另一侧，因为$f(x, \mu) = -x(1 + o(1))$。因此，$\{ x_1, x_2 \}$是唯一的环。这证明了命题1，仅缺少乘子部分。

在$G$的零点处，$f^2_x = 1 + G + xG_x = 1 + xG_x$。对$G(x, m(x)) = 0$求导得$G_x = -G_\mu \, m'(x) = -(-2\lambda'(0) + o(1))(2kx + O(x^2)) = -4cx(1 + o(1))$。所以$f^2_x(x_i, \mu) = 1 - 4cx_i^2(1 + o(1))$，且两个点的乘子相同（@prop:orb-cycle-derivative）。代入$x_i^2 = -\lambda'(0)\mu/c \, (1 + o(1))$得到@eq:bif-flip-multiplier的第二种形式。
:::

固定点$0$的乘数为$\lambda(\mu) = -1 + \lambda'(0)\mu + o(\mu)$，所以当$\lambda'(0)\mu < 0$时它排斥，当$\lambda'(0)\mu > 0$时它吸引。如果$c > 0$，则周期轨道存在于$0$排斥的一侧，并且它吸引：这是超临界翻转，吸引的固定点把稳定性交给了一个周期为原来两倍的吸引周期轨道。如果$c < 0$，则一个排斥的周期轨道围绕着吸引的固定点并缩向它：这是亚临界翻转。

## 逻辑斯蒂映射

::: proposition prop:bif-logistic-flip (逻辑斯蒂映射的第一次翻转)
逻辑斯蒂族$f_\mu(x) = \mu x(1 - x)$在$\mu = 3$处发生超临界倍周期分岔，于固定点$p_3 = \frac23$。当$\mu$略大于$3$时，新周期为$2$的周期轨道吸引，其点与固定点$p_\mu = 1 - 1/\mu$的距离为$\frac13\sqrt{\mu - 3} \, (1 + o(1))$，其乘子为$1 - 4(\mu - 3)(1 + o(1))$。
:::

::: proof
令$x = p_\mu + y$，$\nu = \mu - 3$。由于$\mu p_\mu(1 - p_\mu) = p_\mu$和$\mu(1 - 2p_\mu) = 2 - \mu$，
$$ g(y, \nu) = f_\mu(p_\mu + y) - p_\mu = (2 - \mu) y - \mu y^2 = -(1 + \nu) y - (3 + \nu) y^2 . $$
所以$g(0, \nu) = 0$，$\lambda(\nu) = -1 - \nu$且$\lambda'(0) = -1$，并且$g_{yy}(0, 0) = -6$和$g_{yyy} = 0$成立。因此$c = \frac14 \cdot 36 = 9 > 0$，且@thm:bif-flip适用。由于$\lambda'(0)\nu/c = -\nu/9$，周期轨道在$\nu > 0$时存在，且$y_i^2 = \frac{\nu}{9}(1 + o(1))$，其乘子为$1 + 4\lambda'(0)\nu(1 + o(1)) = 1 - 4\nu(1 + o(1))$。
:::

对于逻辑斯蒂映射，一切都可以显式写出。在@ex:orb-logistic-two-cycle中，周期轨道是
$$ q_{1,2} = \frac{(\mu + 1) \mp \sqrt{(\mu + 1)(\mu - 3)}}{2\mu} , $$
其上的点到中点$(\mu + 1)/(2\mu)$的距离为$\sqrt{(\mu + 1)(\mu - 3)}/(2\mu)$。中点与$p_\mu$相距$\nu/(2\mu)$，所以到$p_\mu$的距离为$\frac13 \sqrt\nu \, (1 + O(\sqrt\nu))$。该周期轨道的乘子为$4 + 2\mu - \mu^2 = 1 - 4\nu - \nu^2$。该定理正确地给出了前几项。精确的乘子在$\mu = 1 + \sqrt6$处达到$-1$，此时该轨道自身也发生翻转。第七章继续追踪从那里开始的翻转级联。@fig:bif-flip给出了第一次翻转发生时二次迭代的图像。

::: figure fig:bif-flip {fig=n10-bif-flip panels=3 width=1.0}
逻辑斯蒂映射的二次迭代$f_\mu^2$（浅色高亮）和对角线，位于不动点$p_\mu$附近。（a）$\mu = 2.9$：图像在$p_\mu = 0.6552$处与对角线相交一次，斜率为$(2 - \mu)^2 = 0.81$。（b）$\mu = 3$：图像在$p_3 = \frac23$处与对角线相切，斜率为$1$，但由于三次项，它在那里穿过对角线。（c）$\mu = 3.2$：在$p_\mu = 0.6875$处的斜率为$1.44$，而$0.5130$和$0.7995$处两个新的交点构成吸引的周期为$2$的轨道。
:::

同样的定理也适用于通过庞加莱映射所得到的流的周期轨道。当$\mathbb{R}^3$中的周期轨道的一个乘子经过$-1$时，会出现一个新的周期轨道。它要绕行两次才闭合，周期约为原来的两倍。在平面上这种情况不可能发生，因为平面周期轨道的庞加莱映射是递增的，所以它的乘子是正的。

## 沿着一条分支

为找出给定族的分岔，需数值追踪不动点分支，并观察乘子。写$F(x, \mu) = f(x, \mu) - x$表示$\mathbb{R}^n$的映射，或写$F = V$表示向量场。该分支是$\mathbb{R}^{n+1}$中的一条曲线，在它上面$F = 0$成立。沿$\mu$方向走一步，用牛顿法解$x$，这在折点处会失败，因为分支在$\mu$中折返，而且$D_x F$奇异。伪弧长连续法改为沿曲线走。在分支上的点$u = (x, \mu)$处，若$DF(u)$的秩为$n$，则单位切向量$t$张成$DF(u)$的核。由$DF(u)$的各行和行$t$构成的$(n + 1) \times (n + 1)$矩阵可逆，在折点处也一样。下一个点由牛顿法在$F(v) = 0$、$t \cdot (v - u - st) = 0$上求得，沿曲线走一步$s$。在折点处，$t$的$\mu$分量变号。对于映射，当实乘子$\det(D_x f + I) = \prod_i (\lambda_i + 1)$穿过$\lambda_i$时，$-1$变号；一对复共轭乘子贡献$|\lambda + 1|^2 > 0$。

::: algorithm alg:bif-continuation (伪弧长延拓)
1. 输入：$F \colon \mathbb{R}^{n+1} \to \mathbb{R}^n$，分支附近的点$(x_0, \mu_0)$，步长$s > 0$，步数，以及映射$F = f - x$$f$是否成立
2. 固定$\mu$，用牛顿法修正$(x_0, \mu_0)$，再由$DF(u) \, t = 0$、$e_{n+1} \cdot t = 1$求出单位切向量$t$。
3. 重复：预测$p = u + st$；用牛顿法在$F(v) = 0$、$t \cdot (v - p) = 0$上把$p$修正为$v$；由$DF(v) \, w = 0$、$t \cdot w = 1$求出新的切向量$w$，并将其归一化
4. 如果$t$和$w$的$\mu$分量符号相反，则$u$与$v$之间存在一个折点。对于映射，如果$\det(D_x F + 2I)$在$u$和$v$处符号相反，则二者之间存在一个翻转点；用逐步二分法，以步长$s$定位每一个
5. 移至$(v, w)$，最后返回所找到的点以及折点和翻转点
:::

```go file=examples/N10/continuation/continuation.go region=continuation
step := func(u, t []float64, s float64) ([]float64, []float64, error) {
    p := make([]float64, n+1)
    for k := range p {
        p[k] = u[k] + s*t[k]
    }
    v, err := correct(F, p, t)
    if err != nil {
        return nil, nil, err
    }
    w, err := tangent(F, v, t)
    return v, w, err
}
for i := 0; i < steps; i++ {
    v, w, err := step(u, t, ds)
    if err != nil {
        return pts, evs, err
    }
    // a fold: the mu-component of the tangent changes sign
    if t[n]*w[n] < 0 {
        e, err := locate(step, u, t, ds, func(_, w []float64) float64 { return w[n] })
        if err == nil {
            evs = append(evs, Event{"fold", e})
        }
    }
    // a flip: det(D_x f + I) changes sign
    if isMap && flipTest(F, u)*flipTest(F, v) < 0 {
        e, err := locate(step, u, t, ds, func(v, _ []float64) float64 { return flipTest(F, v) })
        if err == nil {
            evs = append(evs, Event{"flip", e})
        }
    }
    u, t = v, w
    pts = append(pts, Point{X: append([]float64{}, u[:n]...), Mu: u[n]})
}
```

条件$t \cdot w = 1$保持前进方向。程序在四个族上做了测试。对于$x' = \mu - x^2$，它在$\mu = 0$处找到折点。对于$x' = \mu + x - x^3$，它在$\mu = \pm 2/(3\sqrt3) = \pm 0.3849$处找到折点，分支在那里两次折返：这就是@eq:foe-hysteresis的滞回现象。对于逻辑映射，它在$\mu = 3$、$x = \frac23$处找到翻转点。对于Hénon映射$(x, y) \mapsto (1 - ax^2 + y, \, bx)$，取$b = 0.3$，它在$a = \frac34 (1 - b)^2 = 0.3675$（@exr:bif-henon-flip）处找到翻转点。

::: check chk:bif-flip
1. 在$f(x, \mu) = -(1 + \mu)x + x^2$时计算@eq:bif-flip-coefficient中的$c$，判断周期为$2$的轨道位于$\mu = 0$的哪一侧，以及它是否吸引。
2. 为什么定义在$\mathbb{R}$上的递增映射的不动点不可能发生翻转分岔？
3. 在$\mu = 3.2$处，逻辑映射有周期轨道$\{ 0.5130, 0.7995 \}$。由@ex:orb-logistic-two-cycle计算它的乘子，并与$1 - 4(\mu - 3)$比较。
:::
